# SD-09: Redis

> **Track:** System Design · **Module:** 09 of 18  
> **Navigation:** ← [SD-08: Microservice Networking](sd-08-microservice-networking.md) | [SD-10: RabbitMQ As Service Bus](sd-10-rabbitmq.md) →

---

## 1. WHY Redis Exists

**The fundamental bottleneck:**  
Disk-based databases (PostgreSQL, MySQL) are fast, but they require I/O. A typical PostgreSQL query under load takes 1–50ms. At 10,000 requests/second, your DB becomes the bottleneck instantly.

**What Redis provides:**  
An **in-memory data store** that operates entirely in RAM. RAM access is ~100,000× faster than disk. Redis can serve 100,000+ operations/second on a single core with <1ms latency.

**Mental model:**  
Your PostgreSQL database is the filing cabinet — comprehensive, persistent, authoritative. Redis is a **whiteboard next to your desk** — you write frequently-needed information on it so you don't have to walk to the filing cabinet every time. When the whiteboard fills up or gets erased (restart), the filing cabinet is still there.

**Problems Redis solves:**
| Problem | Redis Solution |
|---|---|
| High-frequency reads destroying DB | Cache DB results in Redis, read from Redis |
| Session storage across stateless servers | Store sessions in Redis, any server can read them |
| Rate limiting shared state | Atomic INCR/DECR counters in Redis |
| Message queue / pub-sub | Redis Streams / Pub-Sub |
| Leaderboards, rankings | Redis Sorted Sets (O(log N) operations) |
| Distributed locks | SETNX + TTL / Redlock algorithm |
| Real-time analytics | HyperLogLog for cardinality, time series data |

---

## 2. HOW REDIS ACTUALLY WORKS

### Architecture: Single-Threaded Event Loop

```
Redis Server
│
├── Single-threaded event loop (like Node.js)
│   - Processes one command at a time
│   - No blocking I/O (async networking via epoll/kqueue)
│   - Commands execute atomically (no race conditions on one instance)
│
├── In-memory storage
│   - All data lives in RAM
│   - Optional persistence (RDB snapshots / AOF logs)
│
└── Networking
    - Binary protocol (RESP — Redis Serialization Protocol)
    - Default port: 6379
    - Pipelining: send multiple commands without waiting for each response
```

**Why single-threaded is fast:**  
No lock contention. No context switching. Cache-friendly. The bottleneck is network I/O, not CPU. Redis 6+ introduced I/O threads for network, keeping command execution single-threaded.

### Data Persistence Options

```
None (no persistence):
  - Fastest. Data is lost on restart. Use for pure caches, ephemeral data.

RDB (Redis Database Snapshot):
  - Full snapshot of data at intervals (e.g., "save 900 1" = save if 1 key changed in 900s)
  - Compact, good for backups and restores
  - You can lose up to [interval] of data on crash
  SAVE 900 1     # save if 1+ keys changed in 900 seconds
  SAVE 300 10    # save if 10+ keys changed in 300 seconds

AOF (Append-Only File):
  - Logs every write command. Replay on restart.
  - Three fsync policies:
    always  → fsync on every write (safest, slowest)
    everysec → fsync every 1 second (default, lose at most 1 second of data)
    no      → OS decides when to fsync (fastest, most data risk)
  - AOF files are larger than RDB snapshots

RDB + AOF (recommended for production):
  - Use AOF for durability, RDB for faster restarts
  - Redis uses RDB for startup (fast), AOF for point-in-time recovery
```

---

## 3. DATA STRUCTURES — DEEP DIVE

Redis is not just a key-value store. It has 8+ data structures, each with specific O(n) complexity.

### 3.1 String

The simplest type. Binary-safe. Can hold text, integers, serialized JSON, even images.

```bash
SET user:42:name "Alice"
GET user:42:name          # → "Alice"

SET counter 0
INCR counter              # → 1 (atomic, thread-safe)
INCRBY counter 5          # → 6
DECR counter              # → 5

# TTL (crucial for cache)
SET token:abc123 "user42" EX 3600  # expires in 3600 seconds
TTL token:abc123                    # → 3599 (seconds remaining)
PERSIST token:abc123                # remove TTL

# Strings for JSON caching
SET user:42 '{"id":42,"name":"Alice","email":"alice@example.com"}'
GET user:42
```

**Operations:** O(1) for GET/SET/INCR

---

### 3.2 Hash

Like a nested object. One Redis key → multiple fields and values.

```bash
HSET user:42 name "Alice" email "alice@example.com" age "30"
HGET user:42 name         # → "Alice"
HGETALL user:42           # → {name: Alice, email:..., age: 30}
HMGET user:42 name email  # → ["Alice", "alice@example.com"]
HINCRBY user:42 loginCount 1  # increment one field atomically
HDEL user:42 age
HEXISTS user:42 email     # → 1 (exists)
```

**Why use Hash vs serialized JSON string?**
- Hash: update one field without fetching/deserializing the whole object
- JSON string: atomic operations on the whole object, simpler

**Operations:** O(1) for HGET/HSET, O(N) for HGETALL

---

### 3.3 List

Ordered sequence. Efficient push/pop at both ends (linked list). Use as queues, stacks, or activity feeds.

```bash
# Queue (FIFO): push right, pop left
RPUSH job-queue "job:1" "job:2" "job:3"
LPOP job-queue           # → "job:1" (dequeue)
LLEN job-queue           # → 2

# Stack (LIFO): push right, pop right
RPUSH undo-stack "action:1"
RPOP undo-stack

# Block until an element is available (consumer waits)
BLPOP job-queue 30       # block up to 30 seconds waiting for a job

# Range (activity feed)
LRANGE activity:user:42 0 9   # last 10 activities (0=newest)
LTRIM activity:user:42 0 99   # keep only last 100 items
```

**Operations:** O(1) push/pop from head/tail, O(N) for range access, O(N) for index access

---

### 3.4 Set

Unordered collection of unique strings. Membership testing, unique counting, set operations.

```bash
SADD user:42:tags "premium" "beta" "newsletter"
SMEMBERS user:42:tags    # → {premium, beta, newsletter}
SISMEMBER user:42:tags "premium"  # → 1 (yes)
SCARD user:42:tags       # → 3 (count)
SREM user:42:tags "beta"

# Set operations
SUNION user:42:tags user:43:tags    # union of both tag sets
SINTER user:42:tags user:43:tags    # intersection (common tags)
SDIFF user:42:tags user:43:tags     # in 42 but not 43

# Unique online users tracking
SADD online:users "user:42" "user:99"
SRANDMEMBER online:users   # random member
```

**Operations:** O(1) SADD/SISMEMBER/SREM, O(N) SMEMBERS, O(N+M) for set operations

---

### 3.5 Sorted Set (ZSet)

Like a Set, but every member has a **score** (float). Members are always ordered by score. The most powerful Redis data structure.

```bash
# Leaderboard
ZADD leaderboard 9850 "player:alice"
ZADD leaderboard 7200 "player:bob"
ZADD leaderboard 11000 "player:carol"

# Top 3 players (descending score)
ZREVRANGE leaderboard 0 2 WITHSCORES
# → [player:carol, 11000, player:alice, 9850, player:bob, 7200]

# Alice's rank (0-indexed, 0 = lowest)
ZRANK leaderboard "player:alice"   # → 1 (rank from bottom)
ZREVRANK leaderboard "player:alice" # → 1 (rank from top)

# Score range query: players with score 8000–10000
ZRANGEBYSCORE leaderboard 8000 10000 WITHSCORES

# Expiring sorted set: sliding window rate limiting!
ZADD api:user:42 1714000000 "req:1"
ZADD api:user:42 1714000001 "req:2"
# Remove old entries (outside window)
ZREMRANGEBYSCORE api:user:42 -inf (now - 60)
# Count entries in window
ZCARD api:user:42
```

**Operations:** O(log N) for ZADD/ZRANK, O(log N + M) for range queries

---

### 3.6 HyperLogLog

Probabilistic data structure for counting unique elements. Uses only ~12KB regardless of cardinality.

```bash
PFADD page:views:2024-04-05 "user:1" "user:2" "user:3" "user:1"  # user:1 counted once
PFCOUNT page:views:2024-04-05   # → 3 (approximately, 0.81% error)

# Merge multiple days
PFMERGE page:views:week page:views:2024-04-01 ... page:views:2024-04-07
PFCOUNT page:views:week  # unique users this week
```

**Use case:** Count unique daily active users without storing 100M user IDs.

---

### 3.7 Pub/Sub

Publish-Subscribe messaging. Publishers send messages to channels; subscribers receive them.

```bash
# Terminal 1: Subscribe
SUBSCRIBE channel:news

# Terminal 2: Publish
PUBLISH channel:news "Breaking: Redis 8 released!"

# Terminal 1 receives:
# 1) "message"
# 2) "channel:news"
# 3) "Breaking: Redis 8 released!"
```

```javascript
// Node.js Pub/Sub
const { createClient } = require('redis');

// Subscriber needs a DEDICATED client (can't run other commands while subscribed)
const subscriber = createClient();
const publisher = createClient();

await Promise.all([subscriber.connect(), publisher.connect()]);

// Subscribe
await subscriber.subscribe('order:events', (message) => {
  const event = JSON.parse(message);
  console.log('Received event:', event);
});

// Publish (from another service)
await publisher.publish('order:events', JSON.stringify({
  type: 'order.created',
  orderId: '101',
  userId: '42'
}));
```

**Limitations of Redis Pub/Sub:**
- **Fire and forget** — no persistence, no acknowledgment, messages are lost if subscriber is offline
- **No message history** — if a subscriber reconnects, it misses messages sent while offline
- For durable messaging: use **Redis Streams** (see §3.8) or RabbitMQ (SD-10)

---

### 3.8 Streams

Redis Streams (added in 5.0) are an append-only log with consumer groups. Think: Redis's own Kafka-lite.

```bash
# Producer: append to stream
XADD orders * type "purchase" userId "42" amount "99.99"
# Returns auto-generated ID like "1714000000000-0"

# Consumer: read from stream (blocking, like BLPOP but for streams)
XREAD COUNT 10 BLOCK 0 STREAMS orders $

# Consumer Groups: multiple consumers share stream processing
XGROUP CREATE orders notification-group $ MKSTREAM

# Consumer in group: read unprocessed messages
XREADGROUP GROUP notification-group consumer1 COUNT 5 BLOCK 30000 STREAMS orders >

# Acknowledge: confirm message was processed
XACK orders notification-group 1714000000000-0

# Check pending (unacknowledged) messages
XPENDING orders notification-group - + 10
```

**Streams vs Pub/Sub:**
| | Pub/Sub | Streams |
|---|---|---|
| Persistence | No (fire-and-forget) | Yes (append-only log) |
| Consumer groups | No | Yes (multiple competing consumers) |
| Message replay | No | Yes (read from any offset) |
| Acknowledgment | No | Yes (XACK) |
| Use for | Real-time broadcast | Durable event log, task queues |

---

## 4. CACHING PATTERNS

### 4.1 Cache-Aside (Lazy Loading) — Most Common

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}`;
  
  // 1. Check cache first
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);
  
  // 2. Cache miss: fetch from DB
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  
  // 3. Store in cache with TTL
  await redis.setEx(cacheKey, 3600, JSON.stringify(user)); // 1 hour TTL
  
  return user;
}
```

**Characteristics:**
- Cache only what's requested — no cold-start bloat
- Cache miss on first access — the DB still takes the hit initially
- Stale data if DB updates don't invalidate cache

---

### 4.2 Write-Through

Write to DB and cache simultaneously.

```javascript
async function updateUser(userId, data) {
  // Write to DB
  await db.query('UPDATE users SET name=$1 WHERE id=$2', [data.name, userId]);
  
  // Immediately update cache
  const cacheKey = `user:${userId}`;
  await redis.setEx(cacheKey, 3600, JSON.stringify({ id: userId, ...data }));
}
```

**Characteristics:**
- Cache always consistent with DB
- Write latency increases slightly (two writes)
- Race condition possible between cache and DB writes — use transactions/Lua for atomicity

---

### 4.3 Write-Behind (Write-Back)

Write to cache immediately; DB write is async (deferred).

```
App → Redis (instant) → [async queue] → PostgreSQL (delayed)
```

**Characteristics:**
- Fastest writes
- Risk: if Redis crashes before DB write completes, data is lost
- Use only for non-critical, high-volume writes (analytics, clickstreams)

---

### 4.4 Cache Eviction Policies

When Redis runs out of memory, it needs to evict keys. Configure with `maxmemory-policy`:

```
noeviction       (default) — return error when full, don't evict
allkeys-lru      — evict least-recently-used key from all keys ✅ most common
volatile-lru     — evict LRU key only among keys with a TTL set
allkeys-lfu      — evict least-frequently-used (better for non-uniform access patterns)
volatile-ttl     — evict key with shortest TTL first
allkeys-random   — evict random key
```

**Rule of thumb:** `allkeys-lru` for general caches. `volatile-lru` if you mix cached and permanent data in the same Redis instance (use TTL to mark cache keys).

---

### 4.5 Cache Stampede (Thundering Herd)

**Problem:** A popular cached value expires. 1,000 concurrent requests all get a cache miss simultaneously, all fire DB queries simultaneously → DB dies.

**Solution: Probabilistic Early Expiration (PER):**

```javascript
// Regenerate cache slightly before expiry, probabilistically
// Based on: https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf

async function getWithStampedeProtection(key, fetchFn, ttl) {
  const raw = await redis.get(`${key}:value`);
  const expiry = await redis.get(`${key}:expiry`);
  
  if (raw && expiry) {
    const timeLeft = parseFloat(expiry) - Date.now() / 1000;
    const delta = 1.0; // how far in advance to recompute (seconds)
    const shouldRecompute = (-delta * Math.log(Math.random())) > timeLeft;
    
    if (!shouldRecompute) return JSON.parse(raw);
    // Fall through to recompute
  }
  
  const data = await fetchFn();
  const newExpiry = Date.now() / 1000 + ttl;
  
  await Promise.all([
    redis.setEx(`${key}:value`, ttl + 10, JSON.stringify(data)),
    redis.setEx(`${key}:expiry`, ttl + 10, String(newExpiry))
  ]);
  
  return data;
}
```

**Simpler alternative: Mutex (distributed lock):**

```javascript
async function getWithMutex(key, fetchFn, ttl) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const lockKey = `${key}:lock`;
  const lockAcquired = await redis.set(lockKey, '1', { NX: true, EX: 10 });

  if (!lockAcquired) {
    // Another thread is fetching — wait briefly and retry
    await new Promise(r => setTimeout(r, 50));
    return getWithMutex(key, fetchFn, ttl); // retry
  }

  try {
    const data = await fetchFn();
    await redis.setEx(key, ttl, JSON.stringify(data));
    return data;
  } finally {
    await redis.del(lockKey);
  }
}
```

---

## 5. DISTRIBUTED LOCKING WITH REDIS

**Use case:** Only one worker should process a job at a time. Only one node should perform a scheduled cleanup.

### Simple Lock (Single Redis Instance)

```javascript
const { createClient } = require('redis');
const { v4: uuidv4 } = require('uuid');

const redis = createClient();
await redis.connect();

async function withLock(lockKey, ttlSeconds, fn) {
  const lockValue = uuidv4(); // unique value to prove ownership
  
  // Acquire: SET if Not eXists + Expiry (atomic)
  const acquired = await redis.set(lockKey, lockValue, {
    NX: true,        // Only set if key doesn't exist
    EX: ttlSeconds   // Expire automatically (even if we crash)
  });
  
  if (!acquired) {
    throw new Error(`Could not acquire lock: ${lockKey}`);
  }
  
  try {
    return await fn();
  } finally {
    // Release: only delete if WE own the lock (Lua for atomicity)
    const releaseLua = `
      if redis.call("GET", KEYS[1]) == ARGV[1] then
        return redis.call("DEL", KEYS[1])
      else
        return 0
      end
    `;
    await redis.eval(releaseLua, { keys: [lockKey], arguments: [lockValue] });
  }
}

// Usage
await withLock('job:42:lock', 30, async () => {
  console.log('Processing job 42 exclusively...');
  await processJob(42);
});
```

**Why unique lock value?** Without it, if your lock expires while you're still working (taking too long), another worker acquires it. When you finish, you'd delete the OTHER worker's lock. The unique value ensures you only release YOUR lock.

**Why Lua for release?** Prevent a race: GET (returns your value) → lock expires → other worker sets new lock → DEL (you delete theirs). Lua executes atomically.

### Redlock (Multi-Node Distributed Lock)

For high availability, use the **Redlock algorithm** across 5 independent Redis nodes:

```javascript
const Redlock = require('redlock');
const { createClient } = require('redis');

const clients = [
  createClient({ url: 'redis://redis-1:6379' }),
  createClient({ url: 'redis://redis-2:6379' }),
  createClient({ url: 'redis://redis-3:6379' }),
];
await Promise.all(clients.map(c => c.connect()));

const redlock = new Redlock(clients, {
  retryCount: 3,
  retryDelay: 200,
  retryJitter: 200,
});

const lock = await redlock.acquire(['locks:job:42'], 30000); // 30s TTL
try {
  await processJob(42);
} finally {
  await lock.release();
}
```

**Redlock logic:** Lock is acquired if you can SET NX on a majority (3/5) of nodes within clock-drift window. Single-node failure doesn't break locking.

---

## 6. SESSION STORAGE PATTERN

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;
const { createClient } = require('redis');

const redisClient = createClient({ url: process.env.REDIS_URL });
await redisClient.connect();

app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production', // HTTPS only in prod
    httpOnly: true,    // can't be accessed by JavaScript (XSS protection)
    maxAge: 24 * 60 * 60 * 1000, // 1 day
    sameSite: 'strict'
  }
}));

// Session is stored in Redis as: sess:<session_id> → JSON blob
// TTL matches cookie maxAge
// Any server in the fleet reads the same session from Redis
```

---

## 7. REDIS HIGH AVAILABILITY

### Sentinel (Classic HA)

```
                ┌────────────────────┐
                │  Redis Sentinel 1  │
                │  Redis Sentinel 2  │ ← quorum: 2/3 must agree for failover
                │  Redis Sentinel 3  │
                └─────────┬──────────┘
                           │ monitors
          ┌────────────────┼────────────────┐
          │                │                │
     Primary          Replica 1         Replica 2
     (read+write)     (read-only)       (read-only)

On primary failure:
  Sentinels elect a new primary from replicas
  Update DNS / notify clients
  Former primary becomes a replica when it recovers
```

**Clients must connect through Sentinel** — they ask Sentinel for the current primary address rather than connecting directly.

### Cluster Mode

For data larger than one node's RAM or higher throughput than one node:

```
Cluster: 6 nodes (3 primary + 3 replica)

Primary A: slots 0–5460        Replica A (AZ-b)
Primary B: slots 5461–10922    Replica B (AZ-c)
Primary C: slots 10923–16383   Replica C (AZ-a)

Total capacity: 3 × node_size RAM
```

**Hash slots:** Redis Cluster uses 16,384 hash slots. Each key is hashed to a slot. Each primary owns a range of slots. Cluster can rebalance slots when nodes are added/removed.

```
key → CRC16(key) % 16384 → hash slot → find which node owns it → redirect if needed
```

**Cluster client (ioredis):**
```javascript
const Redis = require('ioredis');

const cluster = new Redis.Cluster([
  { host: 'redis-1', port: 6379 },
  { host: 'redis-2', port: 6379 },
  { host: 'redis-3', port: 6379 }
], {
  redisOptions: { password: process.env.REDIS_PASSWORD }
});

// ioredis handles routing automatically — you just use it normally
await cluster.set('user:42', JSON.stringify({ name: 'Alice' }));
const val = await cluster.get('user:42');
```

**Multi-key operations in cluster:** Keys must be on the same node. Use **hash tags** to force keys to the same slot:
```
{user:42}:profile  ← hash tag {user:42} → both keys hash to same slot
{user:42}:settings
```

---

## 8. 🔑 KEY NOTES / MEMORY ANCHORS

- **Redis is single-threaded** — commands execute one at a time, atomically. No race conditions on a single instance. This is why INCR is safe without a mutex.
- **TTL on every cache key** — without TTL, your cache fills forever and you get OOM. Always set `EX` or `EXPIRE`.
- **Sorted Sets for leaderboards** — O(log N) add, O(log N + M) range. The go-to structure for rankings.
- **Pub/Sub is fire-and-forget** — no persistence, no acks. Use Streams or a real message broker for reliability.
- **SETNX + EX is atomic** — use `SET key value NX EX seconds` (one command). Don't use SETNX then EXPIRE (non-atomic, crash between them leaves a permanent lock).
- **allkeys-lru eviction** for caches — evicts the key you accessed least recently when full.
- **Cache-aside is the most common caching pattern** — check cache, miss → get from DB, write to cache.
- **Cache stampede** = many threads get cache miss simultaneously → hammer the DB. Use probabilistic early expiry or a mutex.
- **Hash tags `{key}` force cluster placement** — for multi-key operations in Redis Cluster, hash tags ensure keys land on the same node.
- **Data structures and their complexity** — String: O(1), Hash: O(1) per field, List: O(1) push/pop ends, Set: O(1) membership, ZSet: O(log N), HyperLogLog: O(1) with 12KB constant space.

---

## 9. WHAT'S CHALLENGING

1. **Cache invalidation** — "There are only two hard things in computer science: cache invalidation and naming things." When the DB updates, you must invalidate or update the cache. Inconsistency between DB and cache is a class of bugs that's hard to reproduce and diagnose.

2. **Hot keys** — if 1,000 requests/second all read `user:1` (a celebrity account), that one key becomes a hotspot on one Redis node in cluster mode. Solutions: read replicas, local in-process caching (LRU cache in your Node.js process first, Redis second).

3. **Memory sizing** — Redis only holds what fits in RAM. You must size your Redis instance for your working set, set maxmemory, and choose an eviction policy. Running out of maxmemory causes unexpected evictions.

4. **Cluster MULTI/EXEC transactions across multiple keys** — cross-slot transactions are not supported in Cluster mode. Use hash tags to co-locate keys, or use Lua scripts.

5. **Pub/Sub at scale** — adding 10,000 subscribers to one channel means every PUBLISH fans out to 10,000 subscribers, potentially overwhelming the Redis server. Use a dedicated Redis instance for high-fan-out pub/sub.

6. **Expiring keys race conditions** — if two processes both check if a key exists and both get "no", both will write it. Always use atomic operations: `SET NX` for locks, Lua scripts for check-then-set.

7. **Replication lag** — Redis replication is asynchronous. On primary failure + failover, replicas might be slightly behind. A few milliseconds of data can be lost. For critical data, consider using `WAIT` command or synchronous writes.

---

## 10. USE CASES (Real Companies)

| Company | How They Use Redis |
|---|---|
| **Twitter/X** | Timeline caching. Each user's home timeline (up to 800 tweets) is stored in a Redis Sorted Set (score = tweet ID). On read, Redis serves it instantly. Used for accounts with <1M followers (whale accounts get computed on read). |
| **GitHub** | Caches Git packfiles, API rate limiting counters, job queues with Resque (Ruby library on top of Redis Lists). |
| **Snapchat** | Stores ephemeral messages in Redis (they're supposed to disappear — Redis TTL is perfect). |
| **Stack Overflow** | L1 cache: in-memory, L2 cache: Redis. Question pages, user reputation scores, tag stats all cached in Redis. |
| **Airbnb** | Session storage, search result caching, rate limiting. Uses Redis Cluster with Sentinel for HA. |
| **Discord** | Stores presence data (online/offline status) for 8M+ concurrent users in Redis. Uses Pub/Sub for real-time presence updates. |

---

## 11. BEST PRACTICES

1. **Always set a TTL on cache keys** — `SETEX` or `SET ... EX`. Without TTL, cache grows forever → OOM.

2. **Use namespaced keys** — `user:42:profile`, `session:abc123`, `rate:ip:1.2.3.4`. Prevents collisions and makes `SCAN` patterns useful.

3. **Prefer `SCAN` over `KEYS *` in production** — `KEYS *` blocks Redis while it scans all keys. `SCAN` iterates in batches without blocking.

4. **Set `maxmemory` and `maxmemory-policy`** — never let Redis grow unbounded. Set to 75–80% of available RAM.

5. **Use connection pooling** — create a single Redis client and reuse it. Creating a new connection per request is extremely wasteful.

6. **Serialize consistently** — pick JSON and stick with it. Mixing serialization formats for the same data type is a maintenance nightmare.

7. **Use Lua for multi-step atomic operations** — read-modify-write patterns must be in Lua to avoid race conditions.

8. **Monitor with `MONITOR` and `SLOWLOG`** — `SLOWLOG GET` shows commands that took >10ms. Use this to find O(N) commands on large datasets.

9. **Separate Redis instances by use case** — session store and cache in the same instance means heavy cache eviction can evict sessions (users get logged out). Use separate instances or at least separate databases (`SELECT 1`, `SELECT 2`).

10. **Use Redis Streams instead of Lists for durable queues** — Lists with LPOP/RPUSH don't support consumer groups or message acknowledgment. Streams do.

---

## 12. HANDS-ON EXERCISES

### Exercise 1 — Cache-Aside with TTL + Cache Invalidation

```javascript
// cache-aside.js
// Requires: redis running on localhost:6379
// npm install redis

const { createClient } = require('redis');

const redis = createClient();
await redis.connect();

// Mock DB
const db = {
  async findUser(id) {
    console.log(`  [DB HIT] Querying DB for user ${id}...`);
    await new Promise(r => setTimeout(r, 50)); // simulate DB latency
    return { id, name: `User_${id}`, email: `user${id}@example.com` };
  }
};

async function getUser(id) {
  const key = `user:${id}`;
  
  // Check cache
  const cached = await redis.get(key);
  if (cached) {
    console.log(`  [CACHE HIT] user:${id}`);
    return JSON.parse(cached);
  }
  
  console.log(`  [CACHE MISS] user:${id}`);
  const user = await db.findUser(id);
  await redis.setEx(key, 30, JSON.stringify(user)); // 30s TTL
  return user;
}

async function invalidateUser(id) {
  await redis.del(`user:${id}`);
  console.log(`  [CACHE INVALIDATED] user:${id}`);
}

// Demo
console.log('--- First access (cache miss) ---');
await getUser(42);

console.log('\n--- Second access (cache hit) ---');
await getUser(42);

console.log('\n--- Invalidate then access again ---');
await invalidateUser(42);
await getUser(42);

await redis.quit();
```

---

### Exercise 2 — Leaderboard with Sorted Set

```javascript
// leaderboard.js
const { createClient } = require('redis');
const redis = createClient();
await redis.connect();

const LEADERBOARD = 'game:leaderboard';

// Add/update scores
async function updateScore(player, score) {
  await redis.zAdd(LEADERBOARD, { score, value: player });
  console.log(`Updated: ${player} → ${score}`);
}

// Get top N
async function getTopN(n) {
  const results = await redis.zRangeWithScores(LEADERBOARD, 0, n - 1, { REV: true });
  return results.map((r, i) => ({ rank: i + 1, player: r.value, score: r.score }));
}

// Get a player's rank
async function getPlayerRank(player) {
  const rank = await redis.zRevRank(LEADERBOARD, player);
  const score = await redis.zScore(LEADERBOARD, player);
  return { rank: rank + 1, score };
}

await redis.del(LEADERBOARD); // clean start

await updateScore('alice', 9850);
await updateScore('bob', 7200);
await updateScore('carol', 11000);
await updateScore('dave', 8400);
await updateScore('eve', 9000);

console.log('\nTop 3:');
const top3 = await getTopN(3);
top3.forEach(({ rank, player, score }) => console.log(`  #${rank} ${player}: ${score}`));

console.log('\nAlice\'s position:');
const aliceRank = await getPlayerRank('alice');
console.log(`  Rank: #${aliceRank.rank}, Score: ${aliceRank.score}`);

// Alice beats carol
await updateScore('alice', 12000);
console.log('\nAfter Alice\'s new score of 12000:');
const updated = await getTopN(3);
updated.forEach(({ rank, player, score }) => console.log(`  #${rank} ${player}: ${score}`));

await redis.quit();
```

---

### Exercise 3 — Distributed Lock

```javascript
// distributed-lock.js
const { createClient } = require('redis');
const { v4: uuidv4 } = require('uuid');

const redis = createClient();
await redis.connect();

async function withLock(lockKey, ttlSecs, fn) {
  const lockId = uuidv4();
  
  // Atomic SET NX EX
  const acquired = await redis.set(lockKey, lockId, { NX: true, EX: ttlSecs });
  if (!acquired) throw new Error(`Lock ${lockKey} is held by another process`);
  
  console.log(`  Lock acquired: ${lockKey}`);
  try {
    return await fn();
  } finally {
    // Only release if we still own it
    const script = `
      if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
      else return 0 end
    `;
    const released = await redis.eval(script, { keys: [lockKey], arguments: [lockId] });
    console.log(`  Lock released: ${lockKey} (result: ${released})`);
  }
}

// Simulate two workers competing for the same lock
async function worker(id) {
  console.log(`Worker ${id}: trying to acquire lock`);
  try {
    await withLock('job:cleanup', 5, async () => {
      console.log(`  Worker ${id}: doing exclusive work...`);
      await new Promise(r => setTimeout(r, 1000));
      console.log(`  Worker ${id}: done!`);
    });
  } catch (err) {
    console.log(`Worker ${id}: could not acquire lock — ${err.message}`);
  }
}

// Run two workers simultaneously
await Promise.all([worker(1), worker(2)]);

await redis.quit();
```

---

### Exercise 4 — Pub/Sub Live Event System

```javascript
// pubsub.js
// Run: node pubsub.js
const { createClient } = require('redis');

async function main() {
  const publisher = createClient();
  const subscriber = createClient();

  await Promise.all([publisher.connect(), subscriber.connect()]);

  // Subscriber: listen for order events
  await subscriber.subscribe('orders', (message) => {
    const event = JSON.parse(message);
    console.log(`[Subscriber] Received ${event.type}: order ${event.orderId} for user ${event.userId}`);
  });

  console.log('[Subscriber] Listening on "orders" channel...\n');

  // Publisher: simulate order events
  const events = [
    { type: 'order.created',  orderId: '101', userId: '42' },
    { type: 'order.paid',     orderId: '101', userId: '42' },
    { type: 'order.shipped',  orderId: '101', userId: '42' },
    { type: 'order.delivered',orderId: '101', userId: '42' },
  ];

  for (const event of events) {
    await new Promise(r => setTimeout(r, 500));
    console.log(`[Publisher] Publishing: ${event.type}`);
    await publisher.publish('orders', JSON.stringify(event));
  }

  await new Promise(r => setTimeout(r, 200));
  await subscriber.unsubscribe('orders');
  await Promise.all([publisher.quit(), subscriber.quit()]);
}

main();
```

---

## 13. PROS & CONS

| Pros | Cons |
|---|---|
| Sub-millisecond latency (<1ms) | Data stored in RAM — more expensive than disk |
| Rich data structures (ZSet, Stream, HLL) | Data loss risk on crash without AOF (dependent on persistence config) |
| Atomic operations on single instance | Cluster multi-key operations restricted (hash tags needed) |
| Extremely high throughput (100k+ ops/sec) | Not for large datasets that exceed RAM |
| Versatile: cache, queue, session, lock | Pub/Sub is not durable — not a replacement for Kafka/RabbitMQ |
| Simple protocol and client libraries | Memory sizing and eviction policy require careful planning |

---

## 14. INTERVIEW CHEAT SHEET

**Q: What is Redis and when would you use it?**  
A: An in-memory data store with sub-millisecond latency, supporting strings, hashes, lists, sets, sorted sets, and more. Use for: caching (reduce DB load), session storage (shared state across stateless servers), rate limiting (atomic counters), leaderboards (sorted sets), distributed locks (SETNX), message queues (Streams), and real-time pub/sub.

**Q: What data structure would you use for a leaderboard?**  
A: Sorted Set (ZSet). `ZADD` to add with score, `ZREVRANGE` to get top N, `ZREVRANK` to get a player's position. O(log N) for writes, O(log N + M) for range reads.

**Q: What is a cache stampede and how do you prevent it?**  
A: When a popular cached value expires, many concurrent requests get a cache miss simultaneously and all hammer the DB. Prevention: (1) Use a mutex/distributed lock so only one request fetches from DB while others wait. (2) Probabilistic Early Expiration — start refreshing the cache before it expires, reducing the chance of a simultaneous miss.

**Q: How do you implement a distributed lock in Redis?**  
A: `SET key unique_value NX EX seconds` — atomic conditional SET with expiry. For release, use a Lua script that checks the value matches before deleting, to prevent releasing a lock you don't own. For multi-node HA, use the Redlock algorithm across 5 independent Redis instances.

**Q: Explain the difference between Redis Pub/Sub and Streams.**  
A: Pub/Sub is fire-and-forget with no persistence — messages are lost if the subscriber is offline. Streams are an append-only log with consumer groups, acknowledgment, and replay from any offset. Use Pub/Sub for live real-time broadcast; use Streams for durable event processing.

**Q: How does Redis Cluster handle data distribution?**  
A: It uses 16,384 hash slots. Each key is hashed with CRC16 % 16384 to determine its slot. Slots are distributed across primary nodes (each owning a contiguous range). Multi-key operations require keys to be in the same slot — use hash tags `{key}` to force placement.

---

## 15. REFERENCES

### Official Documentation
- [Redis Commands](https://redis.io/commands/) — every command with complexity
- [Redis Data Types](https://redis.io/docs/data-types/)
- [Redis Persistence](https://redis.io/docs/management/persistence/)
- [Redis Cluster Tutorial](https://redis.io/docs/management/scaling/)
- [Distributed Locks with Redis (Redlock)](https://redis.io/docs/manual/patterns/distributed-locks/)

### Books
- 📘 **Redis in Action** — Josiah Carlson — the definitive Redis patterns book
- 📗 **Designing Data-Intensive Applications** — Kleppmann — Chapter 5 on replication, Chapter 11 on stream processing
- 📙 **System Design Interview Vol. 1** — Alex Xu — Chapter 6: Key-Value Store, uses Redis as the reference

### Real Projects
| Project | Purpose |
|---|---|
| [ioredis](https://github.com/redis/ioredis) | Best Node.js Redis client — cluster support, Lua, pipelines |
| [Redlock-node](https://github.com/mike-marcacci/node-redlock) | Redlock distributed locking for Node.js |
| [BullMQ](https://github.com/taskforcesh/bullmq) | Production job queue built on Redis Streams |
| [connect-redis](https://github.com/tj/connect-redis) | Express session store backed by Redis |
| [Keydb](https://github.com/Snapchat/KeyDB) | Multi-threaded Redis fork by Snapchat (6× throughput) |

---

*← [SD-08: Microservice Networking](sd-08-microservice-networking.md) | [SD-10: RabbitMQ As Service Bus](sd-10-rabbitmq.md) →*
