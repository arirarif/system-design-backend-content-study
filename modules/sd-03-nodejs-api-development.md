# SD-03: NodeJS API Development

> **Topics:** What is Node.js · ES6 essentials · Async programming (Callback, Promise, Async/Await) · Data flow in web apps · Express.js API · PostgreSQL connection · Enterprise Node.js structure · Streaming microservice  
> **Track:** System Design  
> **Prev:** [SD-02: Mathematics For System Design](sd-02-mathematics-for-system-design.md) | **Next:** [SD-04: Rate Limiting](sd-04-rate-limiting.md)

---

## 1. WHY Node.js? What Problem Does It Solve?

Before Node.js, backend servers were thread-based. Apache, Java Tomcat, Rails — every incoming request got **its own OS thread**. Threads are expensive. They consume ~1MB of stack memory each. At 10,000 concurrent users, that's 10GB just for threads — before doing any actual work.

The bottleneck in web servers is not CPU — it's **waiting**:
- Waiting for a DB query to return
- Waiting for a file to be read from disk
- Waiting for an external API to respond

During all that waiting, a thread-per-request model wastes resources doing nothing.

**Node.js solved this with a different model:**
> One thread. Event loop. Non-blocking I/O. While waiting for the DB, handle other requests.

This is why Node.js can handle **tens of thousands of concurrent connections** with a single process — not because it's faster at CPU work, but because it doesn't waste time blocking.

**Real-world proof:**
- LinkedIn moved from Rails to Node.js → servers went from 30 to 3 (10x reduction)
- PayPal moved from Java to Node.js → 2x requests/sec, 35% faster response time
- Netflix uses Node.js for its UI data layer

---

## 2. HOW NODE.JS ACTUALLY WORKS — THE MENTAL MODEL

### The Event Loop

Node.js runs on a single thread with an **event loop** powered by **libuv** (a C library).

```
┌─────────────────────────────────────────────┐
│              Node.js Process                │
│                                             │
│  ┌──────────┐    ┌───────────────────────┐  │
│  │ V8 Engine│    │   libuv (C library)   │  │
│  │ (JS exec)│    │  - Thread pool (4)    │  │
│  │          │    │  - OS async I/O       │  │
│  └──────────┘    └───────────────────────┘  │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │           Event Loop                  │ │
│  │  timers → I/O → poll → check → close  │ │
│  └────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

### What Happens When a Request Comes In

```
1. Request arrives at Node.js
2. Event loop receives it
3. Node starts processing:
   - Calls DB query (async) → hands off to libuv → DOESN'T WAIT
   - While waiting: handles next request
4. DB response arrives → callback/promise resolves
5. Event loop picks it up and continues processing
```

**Mental model:** Node.js is like a single waiter at a restaurant. Instead of standing next to one table waiting for the kitchen (blocking), the waiter takes orders from all tables, submits them all to the kitchen, and comes back when the food is ready (non-blocking).

### What Node.js Is NOT Good For

- **CPU-heavy tasks** — image processing, video encoding, heavy math
  - These block the event loop and freeze all other requests
  - For CPU work: use worker threads (`worker_threads` module) or offload to a separate service
- **Simple CRUD with no I/O bottleneck** — traditional frameworks work fine
- Very complex, multithreaded algorithms (Java/Go are better)

---

## 3. ES6 ESSENTIALS FOR NODE.JS

Modern Node.js uses ES6+ syntax. These are the features you must know:

### 3.1 `let` and `const`
```javascript
// var: function-scoped, hoisted, mutable — AVOID in modern code
var x = 1;

// let: block-scoped, not hoisted, mutable
let counter = 0;
counter++;

// const: block-scoped, must be initialized, cannot be reassigned
const PORT = 3000;
const config = { host: 'localhost' };  // object can still be mutated
config.host = '0.0.0.0';              // OK — object property mutation
// config = {};                       // ERROR — reassignment
```

### 3.2 Arrow Functions
```javascript
// Old
function add(a, b) { return a + b; }

// Arrow — shorter, and lexically binds `this`
const add = (a, b) => a + b;

// Arrow with body
const greet = (name) => {
  const msg = `Hello, ${name}`;
  return msg;
};

// In callbacks — arrow avoids `this` binding issues
class Server {
  constructor() {
    this.port = 3000;
    setTimeout(() => {
      console.log(this.port);  // ✅ `this` refers to Server instance
    }, 1000);
  }
}
```

### 3.3 Template Literals
```javascript
const name = 'World';
const port = 3000;

// Old
console.log('Hello, ' + name + '! Server on port ' + port);

// New
console.log(`Hello, ${name}! Server on port ${port}`);

// Multi-line
const query = `
  SELECT *
  FROM users
  WHERE id = ${userId}
  LIMIT 10
`;
```

### 3.4 Destructuring
```javascript
// Object destructuring
const user = { id: 1, name: 'Alice', role: 'admin' };
const { name, role } = user;
const { name: userName, role: userRole = 'user' } = user; // rename + default

// Array destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5];

// In function parameters
function createUser({ name, email, role = 'user' }) {
  return { name, email, role };
}
```

### 3.5 Spread and Rest
```javascript
// Spread — expand array/object
const baseConfig = { host: 'localhost', port: 5432 };
const dbConfig = { ...baseConfig, database: 'mydb' };
// → { host: 'localhost', port: 5432, database: 'mydb' }

const nums = [1, 2, 3];
const moreNums = [...nums, 4, 5];

// Rest — collect remaining into array
function logAll(first, ...others) {
  console.log(first, others);
}
logAll('a', 'b', 'c', 'd');  // 'a', ['b', 'c', 'd']
```

### 3.6 Modules (CommonJS vs ESM)
```javascript
// CommonJS (Node.js default — still common)
const express = require('express');
module.exports = { myFunction };

// ESM (modern, use with "type": "module" in package.json)
import express from 'express';
export { myFunction };
export default router;
```

### 3.7 Classes
```javascript
class UserService {
  #db;  // private field (ES2022)

  constructor(db) {
    this.#db = db;
  }

  async findById(id) {
    return this.#db.query('SELECT * FROM users WHERE id = $1', [id]);
  }
}
```

---

## 4. ASYNCHRONOUS PROGRAMMING — THE CORE OF NODE.JS

Understanding async is the most important thing to master in Node.js. All three patterns (callback, promise, async/await) exist and you'll see all three in real codebases.

### 4.1 Callbacks — The Original Pattern

```javascript
const fs = require('fs');

// Read a file — pass a callback that runs when done
fs.readFile('./data.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error reading file:', err);
    return;
  }
  console.log('File contents:', data);
});

console.log('This runs BEFORE the file is read'); // ← non-blocking
```

**The problem — Callback Hell:**
```javascript
// Nesting callbacks creates the "pyramid of doom"
getUser(userId, (err, user) => {
  if (err) return handleError(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handleError(err);
    getProduct(orders[0].productId, (err, product) => {
      if (err) return handleError(err);
      // Now you're 3 levels deep with more to go
      sendEmail(user.email, product.name, (err) => {
        // ...
      });
    });
  });
});
```

### 4.2 Promises — A Better Way

A Promise is an object that represents a future value. It can be:
- **Pending** — operation in progress
- **Fulfilled** → `.then()` runs
- **Rejected** → `.catch()` runs

```javascript
// Creating a Promise
function readFileAsync(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, 'utf8', (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
}

// Consuming a Promise
readFileAsync('./data.txt')
  .then(data => {
    console.log(data);
    return processData(data);  // return another promise
  })
  .then(result => {
    console.log('Processed:', result);
  })
  .catch(err => {
    console.error('Failed:', err);
  })
  .finally(() => {
    console.log('Done (always runs)');
  });
```

**Promise chaining (flat, not nested):**
```javascript
getUser(userId)
  .then(user => getOrders(user.id))
  .then(orders => getProduct(orders[0].productId))
  .then(product => sendEmail(user.email, product.name))  // ← scoping issue
  .catch(err => handleError(err));
```

**Run promises in parallel:**
```javascript
// All run at the same time — wait for ALL to finish
const [user, settings, notifications] = await Promise.all([
  getUser(userId),
  getSettings(userId),
  getNotifications(userId),
]);

// First one to finish wins — good for redundancy
const data = await Promise.race([
  fetchFromPrimary(id),
  fetchFromBackup(id),
]);
```

### 4.3 Async/Await — The Best Pattern

Async/await is **syntactic sugar over promises** — same engine underneath, just looks synchronous.

```javascript
// async function always returns a Promise
async function getUserWithOrders(userId) {
  try {
    const user = await getUser(userId);        // wait for promise
    const orders = await getOrders(user.id);   // wait for next promise
    return { user, orders };
  } catch (err) {
    console.error('Error:', err);
    throw err;  // re-throw so caller can handle
  }
}

// Calling it
const result = await getUserWithOrders(123);
```

**The mistake everyone makes — sequential vs parallel:**
```javascript
// ❌ WRONG — these run one after another (slow!)
const user    = await getUser(id);
const profile = await getProfile(id);
const posts   = await getPosts(id);
// Total time = time(user) + time(profile) + time(posts)

// ✅ CORRECT — run in parallel (fast!)
const [user, profile, posts] = await Promise.all([
  getUser(id),
  getProfile(id),
  getPosts(id),
]);
// Total time = max(time(user), time(profile), time(posts))
```

### 4.4 Error Handling Strategy
```javascript
// The standard pattern for async Express routes
async function getUser(req, res, next) {
  try {
    const user = await userService.findById(req.params.id);
    if (!user) return res.status(404).json({ error: 'User not found' });
    res.json(user);
  } catch (err) {
    next(err);  // pass to Express error handler
  }
}

// Global error handler middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Internal server error' });
});
```

---

## 5. DATA FLOW IN A WEB APPLICATION

Understanding what happens when a request hits your API:

```
HTTP Request
    ↓
[Express Router] — matches the URL path + HTTP method
    ↓
[Middleware chain]
  → CORS check
  → Body parser (JSON → JavaScript object)
  → Auth middleware (validate JWT)
  → Rate limiter
  → Request logger
    ↓
[Route Handler] — your business logic
    ↓
[Service Layer] — orchestrates logic
    ↓
[Repository / Data Layer] — talks to database
    ↓
[Database] — returns data
    ↓
[Response] — serialize + send back
```

**Nature of data at each layer:**
- **HTTP level:** raw bytes as JSON string (text)
- **After body parser:** JavaScript object in memory
- **Service layer:** domain objects / business entities
- **DB layer:** SQL rows → mapped to JavaScript objects
- **Response:** serialized back to JSON string

---

## 6. EXPRESS.JS — API DEVELOPMENT

### 6.1 Basic Server Setup
```javascript
const express = require('express');
const app = express();

// Middleware
app.use(express.json());           // parse JSON body
app.use(express.urlencoded({ extended: true })); // parse form data

// Routes
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

app.get('/users/:id', async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);
    if (!user) return res.status(404).json({ error: 'Not found' });
    res.json(user);
  } catch (err) {
    next(err);
  }
});

app.post('/users', async (req, res, next) => {
  try {
    const { name, email } = req.body;
    // Validate at the boundary — never trust input
    if (!name || !email) {
      return res.status(400).json({ error: 'name and email are required' });
    }
    const user = await userService.create({ name, email });
    res.status(201).json(user);
  } catch (err) {
    next(err);
  }
});

// Error handler (must be last and have 4 params)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal server error' });
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### 6.2 Router — Organizing Routes
```javascript
// routes/users.js
const router = require('express').Router();
const userController = require('../controllers/userController');
const authMiddleware = require('../middleware/auth');

router.get('/',        authMiddleware, userController.list);
router.get('/:id',     authMiddleware, userController.getById);
router.post('/',       userController.create);
router.put('/:id',     authMiddleware, userController.update);
router.delete('/:id',  authMiddleware, userController.remove);

module.exports = router;

// app.js
app.use('/api/users', require('./routes/users'));
app.use('/api/posts', require('./routes/posts'));
```

### 6.3 Middleware — The Power of Express
```javascript
// Custom authentication middleware
const jwt = require('jsonwebtoken');

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing token' });
  }
  const token = authHeader.split(' ')[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    req.user = payload;  // attach user to request
    next();              // continue to next middleware/handler
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' });
  }
}

// Request logger middleware
function requestLogger(req, res, next) {
  const start = Date.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.url} ${res.statusCode} — ${Date.now() - start}ms`);
  });
  next();
}
```

---

## 7. CONNECTING POSTGRESQL FROM NODE.JS

### 7.1 Setup with `pg` (node-postgres)
```bash
npm install pg
```

```javascript
// db/pool.js — connection pool (ALWAYS use a pool, not single connections)
const { Pool } = require('pg');

const pool = new Pool({
  host:     process.env.DB_HOST || 'localhost',
  port:     process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'myapp',
  user:     process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD,
  max:      10,   // max connections in pool
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Test connection on startup
pool.connect((err, client, release) => {
  if (err) {
    console.error('DB connection failed:', err.stack);
    process.exit(1);
  }
  console.log('DB connected');
  release();
});

module.exports = pool;
```

### 7.2 Repository Pattern
```javascript
// repositories/userRepository.js
const pool = require('../db/pool');

const userRepository = {
  async findById(id) {
    const result = await pool.query(
      'SELECT id, name, email, created_at FROM users WHERE id = $1',
      [id]   // ← ALWAYS use parameterized queries to prevent SQL injection
    );
    return result.rows[0] || null;
  },

  async findAll({ limit = 20, offset = 0 } = {}) {
    const result = await pool.query(
      'SELECT id, name, email FROM users ORDER BY created_at DESC LIMIT $1 OFFSET $2',
      [limit, offset]
    );
    return result.rows;
  },

  async create({ name, email, passwordHash }) {
    const result = await pool.query(
      'INSERT INTO users (name, email, password_hash) VALUES ($1, $2, $3) RETURNING id, name, email',
      [name, email, passwordHash]
    );
    return result.rows[0];
  },

  async update(id, { name, email }) {
    const result = await pool.query(
      'UPDATE users SET name = $1, email = $2, updated_at = NOW() WHERE id = $3 RETURNING *',
      [name, email, id]
    );
    return result.rows[0] || null;
  },

  async delete(id) {
    const result = await pool.query(
      'DELETE FROM users WHERE id = $1 RETURNING id',
      [id]
    );
    return result.rowCount > 0;
  },
};

module.exports = userRepository;
```

### 7.3 Transactions
```javascript
async function transferFunds(fromId, toId, amount) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    const debit = await client.query(
      'UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING balance',
      [amount, fromId]
    );
    if (debit.rowCount === 0) throw new Error('Insufficient funds');

    await client.query(
      'UPDATE accounts SET balance = balance + $1 WHERE id = $2',
      [amount, toId]
    );

    await client.query('COMMIT');
    return { success: true };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

---

## 8. ENTERPRISE NODE.JS STRUCTURE

A production Node.js app is organized in layers. This prevents spaghetti code and makes testing easy:

```
project/
├── src/
│   ├── app.js                  ← Express app config (no listen)
│   ├── server.js               ← process.listen + graceful shutdown
│   │
│   ├── config/
│   │   ├── index.js            ← all env vars in one place
│   │   └── database.js         ← DB pool
│   │
│   ├── routes/
│   │   ├── index.js            ← mounts all routers
│   │   ├── users.js
│   │   └── orders.js
│   │
│   ├── controllers/            ← HTTP layer: parse req, call service, return res
│   │   ├── userController.js
│   │   └── orderController.js
│   │
│   ├── services/               ← business logic: orchestration, rules
│   │   ├── userService.js
│   │   └── orderService.js
│   │
│   ├── repositories/           ← data access: all DB queries here
│   │   ├── userRepository.js
│   │   └── orderRepository.js
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── rateLimiter.js
│   │   └── errorHandler.js
│   │
│   └── utils/
│       ├── logger.js
│       └── validators.js
│
├── tests/
├── .env
├── package.json
└── Dockerfile
```

### Why These Layers?

| Layer | Responsibility | Knows about |
|--|--|--|
| Route | Map HTTP method + path to controller | HTTP, Express |
| Controller | Parse request, call service, format response | HTTP, Services |
| Service | Business rules, orchestration | Repositories, other Services |
| Repository | All DB queries | Database, SQL |

**Rule:** A layer only talks to the layer directly below it. Controllers don't talk to repositories. Services don't know about HTTP.

```javascript
// controller — only HTTP concerns
async function createUser(req, res, next) {
  try {
    const { name, email, password } = req.body;
    const user = await userService.register({ name, email, password });
    res.status(201).json(user);
  } catch (err) {
    next(err);
  }
}

// service — only business logic
async function register({ name, email, password }) {
  const existing = await userRepository.findByEmail(email);
  if (existing) throw new Error('Email already registered');

  const passwordHash = await bcrypt.hash(password, 12);
  return userRepository.create({ name, email, passwordHash });
}

// repository — only SQL
async function create({ name, email, passwordHash }) {
  const result = await pool.query(
    'INSERT INTO users (name, email, password_hash) VALUES ($1, $2, $3) RETURNING id, name, email',
    [name, email, passwordHash]
  );
  return result.rows[0];
}
```

---

## 9. STREAMING — SIMPLE MICROSERVICE APPROACH

Node.js streams are perfect for handling large data (files, CSV imports, video) without loading everything into memory.

### 9.1 Why Streams?

```javascript
// ❌ BAD — loads entire file into memory
const data = fs.readFileSync('./large-file.csv');   // could be 2GB

// ✅ GOOD — process chunk by chunk, tiny memory footprint
const stream = fs.createReadStream('./large-file.csv');
```

### 9.2 Readable/Writable/Transform
```javascript
const { Transform } = require('stream');
const fs = require('fs');
const csv = require('csv-parser');  // npm install csv-parser

// Transform stream — modify data as it passes through
const uppercaseTransform = new Transform({
  objectMode: true,
  transform(chunk, encoding, callback) {
    chunk.name = chunk.name.toUpperCase();
    callback(null, chunk);  // push transformed data downstream
  }
});

// Pipeline: read CSV → parse → transform → process
fs.createReadStream('./users.csv')
  .pipe(csv())               // parse CSV rows into objects
  .pipe(uppercaseTransform)  // transform each row
  .on('data', (row) => {
    console.log('Processing:', row);
    // insert into DB, etc.
  })
  .on('end', () => console.log('Done'))
  .on('error', (err) => console.error(err));
```

### 9.3 HTTP Streaming (Server-Sent Events preview)
```javascript
app.get('/stream', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  let count = 0;
  const interval = setInterval(() => {
    res.write(`data: ${JSON.stringify({ count: count++ })}\n\n`);
    if (count > 10) {
      clearInterval(interval);
      res.end();
    }
  }, 1000);

  req.on('close', () => clearInterval(interval));
});
```

---

## 10. KEY NOTES / MEMORY ANCHORS

```
🔑 Node.js: single thread + event loop + non-blocking I/O.
🔑 Not fast at CPU — fast at I/O concurrency (DB, network, file).
🔑 Never block the event loop: no sync file reads, no heavy computation in main thread.
🔑 Async evolution: callback → Promise → async/await (all still exist in prod).
🔑 async/await is syntactic sugar over Promises.
🔑 await in a loop is SEQUENTIAL. Use Promise.all() for parallel I/O.
🔑 ALWAYS use parameterized queries ($1, $2) — never string concatenate SQL.
🔑 ALWAYS use a connection pool — never create new DB connections per request.
🔑 Controller = HTTP. Service = business. Repository = SQL. Never cross layers.
🔑 Streams for large data — don't load 2GB files into memory.
```

---

## 11. WHAT'S CHALLENGING

1. **The event loop mental model** — newcomers think Node.js is multi-threaded. It's not. Understanding callback → Promise → async/await evolution takes time.

2. **async/await mistakes:**
   - Forgetting `await` on async functions (returns Promise instead of value)
   - Using `await` inside a `forEach` (doesn't work as expected — use `for...of` or `Promise.all`)
   
   ```javascript
   // ❌ forEach doesn't await properly
   items.forEach(async (item) => { await process(item); });

   // ✅ for...of works
   for (const item of items) { await process(item); }

   // ✅ or parallel with Promise.all
   await Promise.all(items.map(item => process(item)));
   ```

3. **Error handling** — unhandled Promise rejections will crash Node.js (since v15). You must handle all async errors.

4. **SQL injection** — never ever build queries with string concatenation. Always parameterized queries.

5. **Connection pool exhaustion** — if you create too many connections (or forget to release them in transactions), you'll starve the pool.

---

## 12. USE CASES

| Use Case | Why Node.js fits |
|--|--|
| REST API for mobile/web app | High concurrency, I/O-bound, fast dev |
| Real-time chat server | WebSockets, event-driven, high connection count |
| Streaming service (file/video) | Native streams API, non-blocking |
| API gateway / BFF (Backend for Frontend) | Thin orchestration layer, many downstream calls |
| Microservice event consumer | Process Kafka/RabbitMQ messages asynchronously |
| CLI tools and scripts | npm ecosystem, fast scripting |

**Where NOT to use Node.js:**
- Video transcoding, ML inference, image processing (CPU-bound) → Python, Go, Rust
- Systems requiring strong type safety at scale → Go, Java, TypeScript (mitigates this)

---

## 13. BEST PRACTICES

1. **Always use `async/await`** over callbacks in new code.
2. **Use `Promise.all()`** when making multiple independent async calls.
3. **ALWAYS parameterize SQL** — `$1, $2` — never string-build queries.
4. **Use a connection pool** (`pg.Pool`) — never `new pg.Client()` per request.
5. **Separate layers**: controller → service → repository. Never skip layers.
6. **Use environment variables** for all config (DB passwords, ports, secrets) — never hardcode.
7. **Implement graceful shutdown** — drain connections on SIGTERM before process exit.
8. **Use a process manager** in prod: PM2, systemd, or let Kubernetes manage restarts.
9. **Set request timeouts** — a stuck DB query should not hang the request forever.
10. **Validate all input** at the controller boundary — before it reaches your service.

---

## 14. HANDS-ON EXERCISES

### Exercise 1 — Build a Basic Express CRUD API
```bash
mkdir node-api && cd node-api
npm init -y
npm install express pg dotenv
```

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL || 'postgresql://postgres:pass@localhost:5432/testdb'
});

const app = express();
app.use(express.json());

// GET all users
app.get('/users', async (req, res, next) => {
  try {
    const { rows } = await pool.query('SELECT id, name, email FROM users ORDER BY id');
    res.json(rows);
  } catch (err) { next(err); }
});

// GET user by ID
app.get('/users/:id', async (req, res, next) => {
  try {
    const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
    if (!rows[0]) return res.status(404).json({ error: 'Not found' });
    res.json(rows[0]);
  } catch (err) { next(err); }
});

// POST create user
app.post('/users', async (req, res, next) => {
  try {
    const { name, email } = req.body;
    if (!name || !email) return res.status(400).json({ error: 'name and email required' });
    const { rows } = await pool.query(
      'INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *',
      [name, email]
    );
    res.status(201).json(rows[0]);
  } catch (err) { next(err); }
});

// DELETE user
app.delete('/users/:id', async (req, res, next) => {
  try {
    const result = await pool.query('DELETE FROM users WHERE id = $1 RETURNING id', [req.params.id]);
    if (result.rowCount === 0) return res.status(404).json({ error: 'Not found' });
    res.status(204).send();
  } catch (err) { next(err); }
});

app.use((err, req, res, next) => res.status(500).json({ error: err.message }));

app.listen(3000, () => console.log('API running on http://localhost:3000'));
```

```sql
-- Run in PostgreSQL first
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Test it:**
```bash
# Create user
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}'

# Get all users
curl http://localhost:3000/users

# Get one
curl http://localhost:3000/users/1

# Delete
curl -X DELETE http://localhost:3000/users/1
```

### Exercise 2 — Promise.all vs Sequential (See the Speed Difference)
```javascript
const { promisify } = require('util');
const sleep = promisify(setTimeout);

async function fakeDbQuery(name, ms) {
  await sleep(ms);
  return `${name} result`;
}

async function sequential() {
  console.time('sequential');
  const user    = await fakeDbQuery('user',    100);
  const profile = await fakeDbQuery('profile', 100);
  const posts   = await fakeDbQuery('posts',   100);
  console.timeEnd('sequential');  // ~300ms
  return [user, profile, posts];
}

async function parallel() {
  console.time('parallel');
  const results = await Promise.all([
    fakeDbQuery('user',    100),
    fakeDbQuery('profile', 100),
    fakeDbQuery('posts',   100),
  ]);
  console.timeEnd('parallel');  // ~100ms
  return results;
}

sequential().then(() => parallel());
```

### Exercise 3 — Middleware Chain Visualization
```javascript
const express = require('express');
const app = express();

function middlewareA(req, res, next) {
  console.log('→ Middleware A');
  req.data = ['A'];
  next();
}

function middlewareB(req, res, next) {
  console.log('→ Middleware B');
  req.data.push('B');
  next();
}

function middlewareC(req, res, next) {
  console.log('→ Middleware C');
  req.data.push('C');
  next();
}

app.use(middlewareA);
app.use(middlewareB);
app.use('/specific', middlewareC);

app.get('/', (req, res) => res.json({ chain: req.data }));       // [A, B]
app.get('/specific', (req, res) => res.json({ chain: req.data })); // [A, B, C]

app.listen(3001);
// GET / → { chain: ["A", "B"] }
// GET /specific → { chain: ["A", "B", "C"] }
```

### Exercise 4 — Stream a Large File (No Memory Bloat)
```javascript
const fs = require('fs');
const express = require('express');
const app = express();

// Generate a fake large file first
const writeStream = fs.createWriteStream('./large.txt');
for (let i = 0; i < 100000; i++) writeStream.write(`Line ${i}: some data here\n`);
writeStream.end();

// Serve it via stream — no memory spike
app.get('/download', (req, res) => {
  res.setHeader('Content-Type', 'text/plain');
  const readStream = fs.createReadStream('./large.txt');
  readStream.pipe(res);
  readStream.on('error', (err) => res.status(500).end(err.message));
});

app.listen(3002, () => {
  console.log('Download server on http://localhost:3002/download');
  // Watch memory while downloading — stays flat
});
```

---

## 15. PROS & CONS

### Node.js

| Pros | Cons |
|--|--|
| Excellent at high-concurrency I/O | Not suitable for CPU-heavy tasks |
| Huge npm ecosystem | JavaScript type safety (use TypeScript) |
| Same language front + back | Callback/async complexity for beginners |
| Fast startup, low memory | Single thread = event loop blocking is fatal |
| Great for real-time apps | Less mature than Java/Go for enterprise patterns |

### Express.js

| Pros | Cons |
|--|--|
| Minimal, flexible, unopinionated | No built-in structure (you define your own) |
| Huge middleware ecosystem | Easy to create spaghetti without discipline |
| Battle-tested at scale | No native TypeScript (use ts-node/tsx) |
| Fast to prototype | Manual validation and error handling |

---

## 16. REFERENCES

### Official Docs
- [Node.js Official Docs](https://nodejs.org/en/docs/)
- [Node.js Event Loop — official explanation](https://nodejs.org/en/guides/event-loop-timers-and-nexttick)
- [Express.js Official Docs](https://expressjs.com/)
- [node-postgres (pg) Docs](https://node-postgres.com/)
- [Node.js Streams Guide](https://nodejs.org/en/guides/backpressuring-in-streams)

### Books
- 📘 **"Node.js Design Patterns"** — Mario Casciaro & Luciano Mammino *(3rd edition — best Node.js book)*
- 📗 **"Express in Action"** — Evan Hahn
- 📙 **"You Don't Know JS"** — Kyle Simpson *(deep JS — async, closures, this)*
- 📕 **"Designing Data-Intensive Applications"** — Martin Kleppmann *(how backend data flows)*

### Real Projects
| Project | What to study |
|--|--|
| [Express.js source](https://github.com/expressjs/express) | How middleware is implemented |
| [Fastify](https://github.com/fastify/fastify) | Faster alternative to Express — study the design |
| [Ghost CMS](https://github.com/TryGhost/Ghost) | Real enterprise Node.js structure |
| [Strapi](https://github.com/strapi/strapi) | Plugin architecture, enterprise patterns |
| [Hapi.js](https://github.com/hapijs/hapi) | Alternative to Express with more opinions |
| [LinkedIn Engineering Blog](https://engineering.linkedin.com/blog/2011/11/flow-control-embedded-domain-specific-language-coding) | Why LinkedIn switched to Node.js |

---

## 17. INTERVIEW CHEAT SHEET

```
Q: What is the Node.js event loop?
A: A mechanism that continuously picks up tasks from queues.
   While waiting for I/O (DB, file, network), the loop handles other tasks.
   This is how Node handles high concurrency on a single thread.

Q: When would you NOT use Node.js?
A: CPU-bound tasks — video encoding, ML inference, heavy math.
   These block the event loop and freeze all other requests.

Q: What is the difference between a Promise and async/await?
A: async/await is syntactic sugar over Promises. Same engine.
   async/await makes async code look synchronous — easier to read,
   especially for sequential async operations with error handling.

Q: How do you avoid SQL injection in Node.js?
A: Always use parameterized queries: pool.query('SELECT * FROM users WHERE id = $1', [id])
   Never use string concatenation to build SQL.

Q: What is a connection pool and why does it matter?
A: A pool keeps N DB connections open and reuses them.
   Creating a new connection per request is slow (~50-200ms).
   A pool adds <1ms per query for connection checkout.

Q: What's the difference between Promise.all and sequential await?
A: Sequential await runs one after another. Promise.all runs all
   in parallel and waits for all to finish. Use Promise.all when
   the tasks are independent (most of the time).
```

---

> ✅ **Module SD-03 Complete.**  
> Next: [SD-04: Rate Limiting →](sd-04-rate-limiting.md)
