# SD-16: Design, Build and Deploy a Scalable Fullstack Chat App

> **Track:** System Design · **Module:** 16 of 18  
> **Navigation:** ← [SD-15: Kubernetes](sd-15-kubernetes.md) | [SD-17: Proximity Service](sd-17-proximity-service.md) →

---

## 1. WHY THIS PROJECT

Every SD module you've studied so far was an isolated deep-dive. This module is the **capstone** — you will build ONE real application that touches all of them:

| Feature | Module Used |
|---|---|
| Real-time messaging | SD-11 (Sockets / Socket.IO) |
| REST API + auth | SD-03 (Node.js API Development) |
| Rate limiting | SD-04 (Rate Limiting) |
| Containerized deployment | SD-07 (Docker) |
| Horizontal scaling | SD-05 (Load Balancer) + SD-15 (Kubernetes) |
| Cross-pod messaging | SD-09 (Redis — pub/sub + adapter) |
| Message queue for async work | SD-10 (RabbitMQ) |
| Distributed tracing | SD-13 (OpenTelemetry) |
| Persistence + transactions | SD-14 (Database Scaling) |
| Cloud deployment | SD-06 (AWS) |

**The goal:** A WhatsApp-like group chat — users sign up, create rooms, send messages, see online presence, and receive real-time delivery receipts. Everything runs locally via Docker Compose and can be deployed to Kubernetes.

---

## 2. SYSTEM DESIGN

### Requirements

**Functional:**
- User registration (email + password) and JWT-based authentication
- Create and join chat rooms
- Send and receive real-time messages within a room
- Online presence indicator (who's currently in the room)
- Message delivery receipts (sent → delivered → read)
- Message history pagination (last 50 messages on join)
- Rate limiting (max 10 messages/second per user)

**Non-Functional:**
- Support 100k concurrent WebSocket connections (horizontal scaling)
- Messages delivered < 100ms P99 within the same data center
- Message persistence (no data loss on server restart)
- Zero-downtime deployments

### Back-of-Envelope

```
100,000 concurrent connections
10 messages/sec/active user (peak)
5% active/sending at peak       → 5,000 writes/sec
Average message = 200 bytes     → 1 MB/sec inbound
Fan-out factor = 20 (avg room size)
                                → 100,000 message receives/sec
One Socket.IO node: ~10k connections (tuned Node.js)
Nodes needed: 100k / 10k        → 10 chat pods minimum at peak

Message storage:
5,000 writes/sec × 200B × 86,400 sec = ~86 GB/day
PostgreSQL (with archiving/partitioning)
```

### Architecture Diagram

```
Browser/App
    │  HTTPS + WSS
    ▼
[nginx Ingress] ─── TLS termination
    │
    ├─► [REST API pods ×3] ─── auth, room management (stateless)
    │         │
    │         ▼
    │   [PostgreSQL Primary] ── users, rooms, messages
    │         │ streaming replication
    │         ▼
    │   [PostgreSQL Replica] ── read queries (history pagination)
    │
    └─► [Chat Server pods ×10] ─── WebSocket connections
              │  Socket.IO + Redis Adapter
              ▼
        [Redis Cluster] ─── pub/sub for cross-pod, presence sets, rate limit counters
              │
              ▼
        [RabbitMQ] ─── async: push notifications, email alerts, analytics events
              │
        [Worker pods ×2] ─── consume RabbitMQ queues
```

---

## 3. PROJECT STRUCTURE

```
chat-app/
├── docker-compose.yml
├── k8s/
│   ├── namespace.yaml
│   ├── secrets.yaml (gitignored)
│   ├── configmap.yaml
│   ├── postgres.yaml
│   ├── redis.yaml
│   ├── rabbitmq.yaml
│   ├── api.yaml
│   ├── chat.yaml
│   ├── worker.yaml
│   └── ingress.yaml
├── services/
│   ├── api/               ← REST API (Express)
│   │   ├── Dockerfile
│   │   ├── src/
│   │   │   ├── index.js
│   │   │   ├── routes/
│   │   │   │   ├── auth.js
│   │   │   │   └── rooms.js
│   │   │   ├── middleware/
│   │   │   │   ├── authenticate.js
│   │   │   │   └── rateLimiter.js
│   │   │   └── db/
│   │   │       └── index.js
│   │   └── package.json
│   ├── chat/              ← Socket.IO server
│   │   ├── Dockerfile
│   │   ├── src/
│   │   │   ├── index.js
│   │   │   ├── socket/
│   │   │   │   ├── middleware.js    ← JWT auth
│   │   │   │   ├── handlers.js      ← event handlers
│   │   │   │   └── presence.js      ← online tracking
│   │   │   └── redis.js
│   │   └── package.json
│   └── worker/            ← RabbitMQ consumer
│       ├── Dockerfile
│       ├── src/
│       │   └── index.js
│       └── package.json
└── client/                ← Vanilla HTML/JS frontend
    └── index.html
```

---

## 4. DATABASE SCHEMA

```sql
-- migrations/001_initial.sql

CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email       TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  display_name  TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE rooms (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  description TEXT,
  created_by  UUID REFERENCES users(id) NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE room_members (
  room_id   UUID REFERENCES rooms(id) ON DELETE CASCADE,
  user_id   UUID REFERENCES users(id) ON DELETE CASCADE,
  joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (room_id, user_id)
);

CREATE TABLE messages (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  room_id    UUID REFERENCES rooms(id) ON DELETE CASCADE NOT NULL,
  user_id    UUID REFERENCES users(id) NOT NULL,
  content    TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partition messages by month for archival (PostgreSQL native partitioning)
-- ALTER TABLE messages PARTITION BY RANGE (created_at);

CREATE INDEX idx_messages_room_time ON messages(room_id, created_at DESC);
CREATE INDEX idx_room_members_user  ON room_members(user_id);
```

---

## 5. REST API SERVICE

```javascript
// services/api/src/index.js
const express = require('express');
const { Pool } = require('pg');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const { createClient } = require('redis');

const app = express();
app.use(express.json());

const db = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,
});

const redis = createClient({ url: process.env.REDIS_URL });
redis.connect();

// POST /auth/register
app.post('/auth/register', async (req, res) => {
  const { email, password, displayName } = req.body;
  if (!email || !password || !displayName) {
    return res.status(400).json({ error: 'email, password, displayName required' });
  }
  const hash = await bcrypt.hash(password, 12);
  try {
    const { rows } = await db.query(
      'INSERT INTO users (email, password_hash, display_name) VALUES ($1, $2, $3) RETURNING id, email, display_name',
      [email, hash, displayName]
    );
    const token = jwt.sign({ userId: rows[0].id }, process.env.JWT_SECRET, { expiresIn: '7d' });
    res.status(201).json({ token, user: rows[0] });
  } catch (err) {
    if (err.code === '23505') return res.status(409).json({ error: 'Email already registered' });
    throw err;
  }
});

// POST /auth/login
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  const { rows } = await db.query('SELECT * FROM users WHERE email = $1', [email]);
  if (!rows[0]) return res.status(401).json({ error: 'Invalid credentials' });
  const valid = await bcrypt.compare(password, rows[0].password_hash);
  if (!valid) return res.status(401).json({ error: 'Invalid credentials' });
  const token = jwt.sign({ userId: rows[0].id }, process.env.JWT_SECRET, { expiresIn: '7d' });
  res.json({ token, user: { id: rows[0].id, email: rows[0].email, displayName: rows[0].display_name } });
});

// Auth middleware
const authenticate = (req, res, next) => {
  const header = req.headers.authorization;
  if (!header?.startsWith('Bearer ')) return res.status(401).json({ error: 'Unauthorized' });
  try {
    req.user = jwt.verify(header.slice(7), process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// POST /rooms — create room
app.post('/rooms', authenticate, async (req, res) => {
  const { name, description } = req.body;
  const { rows } = await db.query(
    'INSERT INTO rooms (name, description, created_by) VALUES ($1, $2, $3) RETURNING *',
    [name, description, req.user.userId]
  );
  // auto-join the creator
  await db.query('INSERT INTO room_members (room_id, user_id) VALUES ($1, $2)', [rows[0].id, req.user.userId]);
  res.status(201).json(rows[0]);
});

// POST /rooms/:roomId/join
app.post('/rooms/:roomId/join', authenticate, async (req, res) => {
  const { roomId } = req.params;
  try {
    await db.query(
      'INSERT INTO room_members (room_id, user_id) VALUES ($1, $2) ON CONFLICT DO NOTHING',
      [roomId, req.user.userId]
    );
    res.json({ joined: true });
  } catch (err) {
    if (err.code === '23503') return res.status(404).json({ error: 'Room not found' });
    throw err;
  }
});

// GET /rooms/:roomId/messages?before=<uuid>&limit=50
app.get('/rooms/:roomId/messages', authenticate, async (req, res) => {
  const { roomId } = req.params;
  const limit = Math.min(parseInt(req.query.limit) || 50, 100);
  const before = req.query.before;

  // verify membership
  const { rows: membership } = await db.query(
    'SELECT 1 FROM room_members WHERE room_id = $1 AND user_id = $2',
    [roomId, req.user.userId]
  );
  if (!membership.length) return res.status(403).json({ error: 'Not a member' });

  const query = before
    ? `SELECT m.*, u.display_name FROM messages m
       JOIN users u ON u.id = m.user_id
       WHERE m.room_id = $1 AND m.created_at < (SELECT created_at FROM messages WHERE id = $2)
       ORDER BY m.created_at DESC LIMIT $3`
    : `SELECT m.*, u.display_name FROM messages m
       JOIN users u ON u.id = m.user_id
       WHERE m.room_id = $1
       ORDER BY m.created_at DESC LIMIT $2`;

  const params = before ? [roomId, before, limit] : [roomId, limit];
  const { rows } = await db.query(query, params);
  res.json(rows.reverse()); // return oldest first
});

app.get('/health', (req, res) => res.json({ status: 'ok' }));

app.listen(3000, () => console.log('API service on :3000'));
```

---

## 6. CHAT SERVER (SOCKET.IO)

```javascript
// services/chat/src/index.js
const { createServer } = require('http');
const { Server } = require('socket.io');
const { createAdapter } = require('@socket.io/redis-streams-adapter');
const { createClient } = require('redis');
const jwt = require('jsonwebtoken');
const { Pool } = require('pg');

const db = new Pool({ connectionString: process.env.DATABASE_URL, max: 10 });
const pubClient = createClient({ url: process.env.REDIS_URL });
const subClient = pubClient.duplicate();

Promise.all([pubClient.connect(), subClient.connect()]).then(() => {
  const httpServer = createServer();
  const io = new Server(httpServer, {
    cors: { origin: '*' },
    transports: ['websocket'],
  });

  // Use Redis Streams adapter for cross-pod broadcasting
  io.adapter(createAdapter(pubClient));

  // ─── AUTH MIDDLEWARE ──────────────────────────────────────────────────
  io.use((socket, next) => {
    const token = socket.handshake.auth.token;
    if (!token) return next(new Error('Authentication required'));
    try {
      socket.user = jwt.verify(token, process.env.JWT_SECRET);
      next();
    } catch {
      next(new Error('Invalid token'));
    }
  });

  // ─── RATE LIMIT MIDDLEWARE ────────────────────────────────────────────
  io.use((socket, next) => {
    socket.messageCount = 0;
    socket.lastReset = Date.now();
    next();
  });

  // ─── CONNECTION ───────────────────────────────────────────────────────
  io.on('connection', async (socket) => {
    const userId = socket.user.userId;
    console.log(`User ${userId} connected [${socket.id}]`);

    // ─── JOIN ROOM ────────────────────────────────────────────────────
    socket.on('room:join', async ({ roomId }, ack) => {
      // verify membership in DB
      const { rows } = await db.query(
        'SELECT r.name FROM rooms r JOIN room_members rm ON rm.room_id = r.id WHERE r.id = $1 AND rm.user_id = $2',
        [roomId, userId]
      );
      if (!rows[0]) return ack?.({ error: 'Not a member of this room' });

      await socket.join(roomId);

      // mark online in Redis set with TTL
      await pubClient.sAdd(`presence:${roomId}`, userId);
      await pubClient.expire(`presence:${roomId}`, 300); // 5 min

      // notify others in room
      socket.to(roomId).emit('presence:join', { userId, roomId });

      // send current online members to this socket
      const onlineMembers = await pubClient.sMembers(`presence:${roomId}`);
      ack?.({ room: rows[0], onlineMembers });
    });

    // ─── SEND MESSAGE ─────────────────────────────────────────────────
    socket.on('message:send', async ({ roomId, content }, ack) => {
      // rate limiting: max 10 messages per second
      const now = Date.now();
      if (now - socket.lastReset > 1000) {
        socket.messageCount = 0;
        socket.lastReset = now;
      }
      socket.messageCount++;
      if (socket.messageCount > 10) {
        return ack?.({ error: 'Rate limit exceeded. Slow down.' });
      }

      if (!content?.trim()) return ack?.({ error: 'Empty message' });
      if (content.length > 2000) return ack?.({ error: 'Message too long' });

      // Verify user is still in the room (Socket.IO room = joined)
      if (!socket.rooms.has(roomId)) return ack?.({ error: 'Join the room first' });

      // Persist to PostgreSQL
      const { rows } = await db.query(
        `INSERT INTO messages (room_id, user_id, content)
         VALUES ($1, $2, $3)
         RETURNING id, room_id, user_id, content, created_at`,
        [roomId, userId, content.trim()]
      );
      const message = rows[0];

      // Broadcast to all clients in the room (including sender)
      io.to(roomId).emit('message:new', {
        id: message.id,
        roomId: message.room_id,
        userId: message.user_id,
        content: message.content,
        createdAt: message.created_at,
      });

      ack?.({ messageId: message.id });
    });

    // ─── TYPING INDICATOR ─────────────────────────────────────────────
    socket.on('typing:start', ({ roomId }) => {
      socket.to(roomId).emit('typing:start', { userId, roomId });
    });

    socket.on('typing:stop', ({ roomId }) => {
      socket.to(roomId).emit('typing:stop', { userId, roomId });
    });

    // ─── DISCONNECT ───────────────────────────────────────────────────
    socket.on('disconnecting', async () => {
      // Remove user from all presence sets they were in
      for (const roomId of socket.rooms) {
        if (roomId === socket.id) continue; // skip own room
        await pubClient.sRem(`presence:${roomId}`, userId);
        socket.to(roomId).emit('presence:leave', { userId, roomId });
      }
    });
  });

  httpServer.listen(3001, () => console.log('Chat server on :3001'));
});
```

---

## 7. WORKER SERVICE (RABBITMQ CONSUMER)

```javascript
// services/worker/src/index.js
const amqplib = require('amqplib');

async function startWorker() {
  const connection = await amqplib.connect(process.env.RABBITMQ_URL);
  const channel = await connection.createChannel();

  // Declare queues
  await channel.assertQueue('notifications', { durable: true });
  await channel.assertQueue('analytics', { durable: true });

  // Process max 5 messages at a time
  channel.prefetch(5);

  // Notification handler (push notifications, email alerts)
  channel.consume('notifications', async (msg) => {
    if (!msg) return;
    const payload = JSON.parse(msg.content.toString());
    try {
      // In production: send push notification via FCM/APNs
      console.log(`Sending notification to user ${payload.userId}: ${payload.message}`);
      // await sendPushNotification(payload);
      channel.ack(msg);
    } catch (err) {
      console.error('Notification failed:', err.message);
      channel.nack(msg, false, true); // requeue once
    }
  });

  // Analytics handler (record events to data warehouse)
  channel.consume('analytics', async (msg) => {
    if (!msg) return;
    const event = JSON.parse(msg.content.toString());
    console.log('Analytics event:', event);
    // await recordToDataWarehouse(event);
    channel.ack(msg);
  });

  console.log('Worker started, waiting for messages...');
}

startWorker().catch(console.error);
```

---

## 8. DOCKER COMPOSE (FULL STACK)

```yaml
# docker-compose.yml
version: '3.9'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: chat
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./migrations:/docker-entrypoint-initdb.d   # auto-run on first start
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d chat"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 10

  rabbitmq:
    image: rabbitmq:3-management-alpine
    environment:
      RABBITMQ_DEFAULT_USER: app
      RABBITMQ_DEFAULT_PASS: secret
    ports:
      - "15672:15672"   # management UI
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      retries: 10

  api:
    build: ./services/api
    environment:
      DATABASE_URL: postgresql://app:secret@postgres:5432/chat
      REDIS_URL: redis://redis:6379
      JWT_SECRET: my-jwt-secret
      NODE_ENV: production
    ports:
      - "3000:3000"
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }

  chat-1:
    build: ./services/chat
    environment:
      DATABASE_URL: postgresql://app:secret@postgres:5432/chat
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://app:secret@rabbitmq:5672
      JWT_SECRET: my-jwt-secret
      PORT: 3001
    depends_on:
      postgres:  { condition: service_healthy }
      redis:     { condition: service_healthy }
      rabbitmq:  { condition: service_healthy }

  chat-2:
    build: ./services/chat
    environment:
      DATABASE_URL: postgresql://app:secret@postgres:5432/chat
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://app:secret@rabbitmq:5672
      JWT_SECRET: my-jwt-secret
      PORT: 3001
    depends_on:
      postgres:  { condition: service_healthy }
      redis:     { condition: service_healthy }
      rabbitmq:  { condition: service_healthy }

  worker:
    build: ./services/worker
    environment:
      RABBITMQ_URL: amqp://app:secret@rabbitmq:5672
    depends_on:
      rabbitmq: { condition: service_healthy }

  nginx:
    image: nginx:alpine
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./client:/usr/share/nginx/html    # serve static client
    ports:
      - "80:80"
    depends_on:
      - api
      - chat-1
      - chat-2

volumes:
  postgres_data:
  redis_data:
```

---

## 9. NGINX CONFIG (STICKY SESSIONS FOR WEBSOCKET)

```nginx
events { worker_connections 1024; }

http {
  # API upstream — round-robin, no sticky needed (stateless)
  upstream api_upstream {
    least_conn;
    server api:3000;
  }

  # Chat upstream — ip_hash for sticky sessions (WebSockets)
  upstream chat_upstream {
    ip_hash;
    server chat-1:3001;
    server chat-2:3001;
  }

  server {
    listen 80;

    # Static client
    location / {
      root /usr/share/nginx/html;
      index index.html;
      try_files $uri $uri/ /index.html;
    }

    # REST API
    location /api/ {
      proxy_pass http://api_upstream/;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
    }

    # WebSocket upgrade
    location /socket.io/ {
      proxy_pass http://chat_upstream;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_read_timeout 86400s;  # keep WS connections alive
    }
  }
}
```

---

## 10. HTML CLIENT

```html
<!-- client/index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>Chat App</title>
  <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
  <style>
    body { font-family: monospace; max-width: 600px; margin: 40px auto; }
    #messages { border: 1px solid #ccc; height: 300px; overflow-y: auto; padding: 10px; }
    .msg { margin: 4px 0; }
    .presence { color: #888; font-style: italic; }
  </style>
</head>
<body>
  <h2>Chat App</h2>

  <div id="auth">
    <input id="email" placeholder="email" />
    <input id="password" type="password" placeholder="password" />
    <input id="name" placeholder="display name" />
    <button onclick="register()">Register</button>
    <button onclick="login()">Login</button>
  </div>

  <div id="chat" style="display:none">
    <div id="messages"></div>
    <div id="typing" style="color:#888; height:20px;"></div>
    <input id="roomId" placeholder="Room ID" />
    <button onclick="joinRoom()">Join Room</button>
    <br>
    <input id="msgInput" placeholder="Message..." style="width:400px" />
    <button onclick="sendMsg()">Send</button>
  </div>

  <script>
    let token, socket, currentRoom;
    const API = '';  // same origin

    async function register() {
      const r = await fetch('/api/auth/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          email: email.value,
          password: password.value,
          displayName: name.value
        })
      });
      const d = await r.json();
      if (d.token) { token = d.token; connectSocket(); }
      else alert(d.error);
    }

    async function login() {
      const r = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email: email.value, password: password.value })
      });
      const d = await r.json();
      if (d.token) { token = d.token; connectSocket(); }
      else alert(d.error);
    }

    function connectSocket() {
      document.getElementById('auth').style.display = 'none';
      document.getElementById('chat').style.display = 'block';

      socket = io('/socket.io', { auth: { token }, transports: ['websocket'] });

      socket.on('connect', () => addMessage(`Connected [${socket.id}]`, 'presence'));
      socket.on('disconnect', () => addMessage('Disconnected', 'presence'));

      socket.on('message:new', ({ userId, content, createdAt }) => {
        addMessage(`[${new Date(createdAt).toLocaleTimeString()}] ${userId}: ${content}`);
      });

      socket.on('presence:join', ({ userId }) => addMessage(`${userId} joined`, 'presence'));
      socket.on('presence:leave', ({ userId }) => addMessage(`${userId} left`, 'presence'));

      let typingTimer;
      socket.on('typing:start', ({ userId }) => {
        document.getElementById('typing').textContent = `${userId} is typing...`;
      });
      socket.on('typing:stop', () => {
        document.getElementById('typing').textContent = '';
      });

      document.getElementById('msgInput').addEventListener('input', () => {
        socket.emit('typing:start', { roomId: currentRoom });
        clearTimeout(typingTimer);
        typingTimer = setTimeout(() => socket.emit('typing:stop', { roomId: currentRoom }), 1500);
      });
    }

    function joinRoom() {
      currentRoom = document.getElementById('roomId').value;
      socket.emit('room:join', { roomId: currentRoom }, (ack) => {
        if (ack.error) alert(ack.error);
        else addMessage(`Joined room. Online: ${ack.onlineMembers.join(', ')}`, 'presence');
      });
    }

    function sendMsg() {
      const content = document.getElementById('msgInput').value;
      socket.emit('message:send', { roomId: currentRoom, content }, (ack) => {
        if (ack?.error) alert(ack.error);
      });
      document.getElementById('msgInput').value = '';
    }

    function addMessage(text, type) {
      const div = document.createElement('div');
      div.className = `msg ${type || ''}`;
      div.textContent = text;
      const msgs = document.getElementById('messages');
      msgs.appendChild(div);
      msgs.scrollTop = msgs.scrollHeight;
    }
  </script>
</body>
</html>
```

---

## 11. KUBERNETES DEPLOYMENT

```bash
# Build and push images
docker build -t myapp/chat-api:latest ./services/api
docker build -t myapp/chat-server:latest ./services/chat
docker build -t myapp/chat-worker:latest ./services/worker

docker push myapp/chat-api:latest
docker push myapp/chat-server:latest
docker push myapp/chat-worker:latest

# Deploy
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/rabbitmq.yaml
kubectl apply -f k8s/api.yaml
kubectl apply -f k8s/chat.yaml
kubectl apply -f k8s/worker.yaml
kubectl apply -f k8s/ingress.yaml

# Scale chat server during peak
kubectl scale deployment chat --replicas=10 -n chat-app
```

---

## 12. 🔑 KEY NOTES / MEMORY ANCHORS

- **Redis adapter = the magic that makes multi-pod Socket.IO work** — without it, a message sent to a socket on pod-2 by a client on pod-1 is simply dropped. The Redis Streams adapter broadcasts events to all pods.
- **ip_hash in Nginx = sticky sessions for WebSockets** — WebSocket upgrade requires hitting the same backend for the connection lifetime. In Kubernetes Ingress, use the `nginx.ingress.kubernetes.io/upstream-hash-by: "$binary_remote_addr"` annotation.
- **Presence via Redis Sets, not DB** — presence is ephemeral and high-frequency. Redis `SADD`/`SREM`/`SMEMBERS` are O(1) or O(n). Never write online/offline state to PostgreSQL.
- **Rate limiting inside the socket handler beats middleware** — Socket.IO doesn't have HTTP request-per-message; implement per-socket in-memory counters reset with `setInterval` or time-window check. Layer with Redis sliding window for cross-pod enforcement.
- **Message IDs as UUIDs enable deduplication** — clients can retry sends; server uses `ON CONFLICT DO NOTHING` on the message ID or checks before insert.
- **Typing indicators must NOT persist** — fire-and-forget via `socket.to(roomId).emit`. No DB write. Auto-stop after timeout. Expensive to store, useless to query.

---

## 13. HANDS-ON EXERCISES

### Exercise 1 — Core Chat
1. Clone the structure and implement the API service (auth + rooms)
2. Implement the chat server (join room, send message, broadcast)
3. Start with Docker Compose (1 chat pod, no Redis adapter yet)
4. Test: open 2 browser tabs, join the same room, send messages

### Exercise 2 — Scale It
1. Add the `@socket.io/redis-streams-adapter`
2. Start 2 chat pods in Docker Compose (`chat-1` and `chat-2`)
3. Add Nginx with `ip_hash` upstream
4. Test: connect Tab A to chat-1, Tab B to chat-2, verify messages cross pods

### Exercise 3 — Add Presence
1. Implement `room:join` to `SADD` userId to `presence:{roomId}` Redis set
2. On `disconnecting`, `SREM` from all joined rooms
3. On join, send `getMembers` to new socket and broadcast `presence:join` to room
4. Handle the 5-second grace period (don't remove from set immediately on disconnect — debounce with `setTimeout` + Redis TTL refresh)

---

## 14. INTERVIEW CHEAT SHEET

**Q: How do you scale a Socket.IO application to multiple servers?**  
A: Use a Socket.IO adapter (Redis Pub/Sub, Redis Streams, or cluster adapter). The adapter ensures when server A emits to a room/socket, all other servers relay the event to their connected clients in that room. This is mandatory for horizontal scaling — without it, events are only broadcast to clients on the same process.

**Q: How do you handle sticky sessions for WebSockets in Kubernetes?**  
A: Two options: (1) Use NGINX Ingress with `upstream-hash-by` annotation to route by source IP. (2) Design so stickiness doesn't matter — combine the Redis adapter (events reach all pods) with session-less socket handlers. Option 2 is more cloud-native.

**Q: How do you implement online presence at scale?**  
A: Store `userId` in a Redis Set keyed `presence:{roomId}`. On connect/join: `SADD`, expire the set every heartbeat. On disconnect: `SREM`. Read presence with `SMEMBERS` O(n). For large systems (1M+ users): use heartbeat counters instead of sets, or a dedicated presence service.

**Q: What's the difference between `socket.emit`, `socket.to(room).emit`, and `io.to(room).emit`?**  
A: `socket.emit`: sends only to this particular client. `socket.to(room).emit`: broadcasts to all clients in the room except the sender. `io.to(room).emit`: broadcasts to ALL clients in the room including the sender.

---

## 15. REFERENCES

### Official Documentation
- [Socket.IO Documentation](https://socket.io/docs/v4/)
- [Socket.IO Redis Streams Adapter](https://socket.io/docs/v4/redis-streams-adapter/)
- [PostgreSQL Full Text Search](https://www.postgresql.org/docs/current/textsearch.html)

### Books
- 📘 **Designing Data-Intensive Applications** — Chapter 11 (Stream Processing) — Martin Kleppmann
- 📗 **Node.js Design Patterns** — Chapter 14 (Advanced Recipes)

### Real Projects
| Project | Learn |
|---|---|
| [socket.io/socket.io](https://github.com/socketio/socket.io) | The Socket.IO source code |
| [discord-clone](https://github.com/topics/discord-clone) | Community clones — study architecture |
| [Slack's engineering blog](https://slack.engineering/) | How Slack actually built presence, channels |

---

*← [SD-15: Kubernetes](sd-15-kubernetes.md) | [SD-17: Proximity Service](sd-17-proximity-service.md) →*
