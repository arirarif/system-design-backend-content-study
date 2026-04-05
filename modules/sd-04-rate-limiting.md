# SD-04: Rate Limiting

> **Track:** System Design · **Module:** 04 of 18  
> **Navigation:** ← [SD-03: NodeJS API Development](sd-03-nodejs-api-development.md) | [SD-05: Load Balancer](sd-05-load-balancer.md) →

---

## 1. WHY Rate Limiting Exists

**The problem it solves:**  
Every server has a finite capacity. Without limits, a single misbehaving client (or attacker) can consume all your resources — crashing the service for everyone else.

**Real harms rate limiting prevents:**
- **DDoS amplification** — attacker floods API with millions of requests, exhausting CPU/memory/DB connections
- **Brute-force attacks** — trying 10,000 passwords per second on a login endpoint
- **Web scraping abuse** — competitor hammering your product catalog at machine speed
- **Runaway clients** — a developer's bug that sends a request in a tight loop
- **Cost explosion** — billing APIs (SMS, email, ML inference) where each call costs money

**Mental model:**  
Think of rate limiting as a **bouncer at a club door**. It doesn't care what's inside your request — it only checks: *"How many times have you knocked in the last minute?"* If you're over the limit, you wait outside.

---

## 2. HOW Rate Limiting Actually Works

### The Four Core Components

```
Incoming Request
       │
       ▼
┌──────────────────┐
│  Identity Layer  │  ← WHO is making the request?
│  (Key Extractor) │    (IP, user ID, API key, tenant)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Counter Store   │  ← a fast store (Redis, in-memory)
│  (State)         │    tracks: key → count + timestamp
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Algorithm       │  ← the math that decides ALLOW or DENY
│  (Decision)      │    (token bucket, sliding window, etc.)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Response Layer  │  ← 200 OK  OR  429 Too Many Requests
│  (Action)        │    + headers: X-RateLimit-Remaining
└──────────────────┘
```

### What the Response Headers Look Like

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1714000060
Retry-After: 45
Content-Type: application/json

{"error": "Rate limit exceeded. Try again in 45 seconds."}
```

---

## 3. THE FIVE ALGORITHMS — Deep Dive

### 3.1 Fixed Window Counter

**How it works:**  
Divide time into fixed buckets (e.g., each minute). Keep a counter per bucket. If counter ≥ limit, reject.

```
Timeline:  |___minute 1___|___minute 2___|___minute 3___|
Counter:        87              100(!)          3
                                 ↑ rejected from here
```

**Code:**
```javascript
// Fixed window in Node.js with in-memory store
const counters = new Map(); // key -> { count, windowStart }

function isAllowed(key, limit, windowMs) {
  const now = Date.now();
  const entry = counters.get(key);
  
  if (!entry || now - entry.windowStart >= windowMs) {
    // New window — reset counter
    counters.set(key, { count: 1, windowStart: now });
    return true;
  }
  
  if (entry.count < limit) {
    entry.count++;
    return true;
  }
  
  return false; // 429
}

// Usage: 5 requests per 10 seconds per IP
app.use((req, res, next) => {
  if (!isAllowed(req.ip, 5, 10_000)) {
    return res.status(429).json({ error: 'Rate limit exceeded' });
  }
  next();
});
```

**Critical flaw — the boundary spike problem:**

```
Minute 1:  ...........  [100 requests arrive at 00:58 and 00:59]
Minute 2:  [100 requests arrive at 01:00 and 01:01] ...........

→ 200 requests in 4 seconds. Your limit is "100/minute" but
  200 squeezed through because of the window boundary.
```

**Best for:** Simple rate limits where boundary spikes are acceptable. Internal tools.

---

### 3.2 Sliding Window Log

**How it works:**  
Store a **timestamp log** of every request. On each new request, remove timestamps older than the window, then count what's left.

```
Window: 1 minute
Log:    [00:20, 00:35, 00:50, 00:55, 00:58, 00:59]
                                              ↑ NOW = 01:00
Remove entries < (01:00 - 60s) = 00:00 → nothing removed
Count = 6 → if limit is 5, REJECT

One second later (NOW = 01:01):
Remove entries < 00:01 → [00:20, ...rest stays]
Actually: remove entries < (01:01 - 60s) = 00:01 → [00:20 removed]
Count = 5 → ALLOW
```

**Code:**
```javascript
const logs = new Map(); // key -> sorted array of timestamps

function isAllowed(key, limit, windowMs) {
  const now = Date.now();
  const cutoff = now - windowMs;
  
  if (!logs.has(key)) logs.set(key, []);
  const log = logs.get(key);
  
  // Remove expired timestamps (sliding window)
  while (log.length > 0 && log[0] <= cutoff) {
    log.shift();
  }
  
  if (log.length < limit) {
    log.push(now);
    return true;
  }
  
  return false;
}
```

**Problem:** Memory grows with traffic. 1M users × 100 requests = 100M timestamps stored. Not practical at scale without TTL expiry.

**Best for:** Low-traffic APIs where precision matters more than memory.

---

### 3.3 Sliding Window Counter (Hybrid — MOST PRACTICAL)

**How it works:**  
Approximation that combines fixed window's low memory with sliding window's smoothness.

Formula:
```
current_count = prev_window_count × (overlap_ratio) + current_window_count

overlap_ratio = time remaining in prev window / window_size
```

Example:
```
Window: 60s. Limit: 100.
Prev window: 84 requests
Current window (40s in): 36 requests
Overlap = (60-40)/60 = 0.333

Estimated count = 84 × 0.333 + 36 = 28 + 36 = 64 → ALLOW
```

**Redis implementation (production pattern):**
```javascript
const redis = require('redis');
const client = redis.createClient();

async function isAllowed(key, limit, windowMs) {
  const now = Date.now();
  const windowSec = windowMs / 1000;
  const currentWindow = Math.floor(now / windowMs);
  const prevWindow = currentWindow - 1;
  
  const currentKey = `rl:${key}:${currentWindow}`;
  const prevKey    = `rl:${key}:${prevWindow}`;
  
  const [prevCount, currentCount] = await Promise.all([
    client.get(prevKey),
    client.incr(currentKey)
  ]);
  
  // Set TTL to auto-expire old keys (2x window)
  await client.expire(currentKey, windowSec * 2);
  
  const elapsed = (now % windowMs) / windowMs; // 0.0 → 1.0
  const overlap = 1 - elapsed;
  const estimated = Math.floor((parseInt(prevCount) || 0) * overlap) + currentCount;
  
  if (estimated > limit) {
    await client.decr(currentKey); // undo the incr
    return false;
  }
  
  return true;
}
```

**Best for:** Production APIs. This is what Cloudflare, Nginx, and most platforms use.

---

### 3.4 Token Bucket

**How it works:**  
Imagine a bucket with a fixed capacity. Tokens are added at a constant rate (e.g., 10/sec). Each request consumes one token. If the bucket is empty, reject.

```
Bucket capacity: 20 tokens
Refill rate:     10 tokens/second
                                         
Time 0:   [████████████████████] 20 tokens (full)
Request:  [██████████████████  ] 18 tokens (2 consumed)
Time 1s:  [████████████████████] 20 tokens (refilled, capped at 20)

Burst:    20 requests can fire instantly (drain the bucket)
Steady:   sustained rate = 10 req/sec max
```

**Key insight:** Token bucket allows **bursting**. A user can consume their accumulated tokens all at once, then must wait for refill. This is desirable for APIs where users might batch requests.

**Code:**
```javascript
class TokenBucket {
  constructor(capacity, refillRate) {
    this.capacity = capacity;      // max tokens
    this.tokens = capacity;        // start full
    this.refillRate = refillRate;  // tokens per ms
    this.lastRefill = Date.now();
  }

  consume(tokens = 1) {
    this.refill();
    if (this.tokens >= tokens) {
      this.tokens -= tokens;
      return true;
    }
    return false;
  }

  refill() {
    const now = Date.now();
    const elapsed = now - this.lastRefill;
    const add = elapsed * this.refillRate;
    this.tokens = Math.min(this.capacity, this.tokens + add);
    this.lastRefill = now;
  }
}

// Per-user buckets
const buckets = new Map();

app.use((req, res, next) => {
  const userId = req.user?.id || req.ip;
  if (!buckets.has(userId)) {
    buckets.set(userId, new TokenBucket(20, 10 / 1000)); // 20 burst, 10/sec
  }
  if (!buckets.get(userId).consume()) {
    return res.status(429).json({ error: 'Rate limit exceeded' });
  }
  next();
});
```

**Best for:** APIs where bursty behavior is acceptable (mobile apps that sync on wake-up, webhook receivers). Used by Stripe, GitHub.

---

### 3.5 Leaky Bucket

**How it works:**  
Requests go into a queue (the bucket). They are processed at a **fixed constant rate** (the leak). If the queue is full, new requests are dropped.

```
Requests arriving:  ||||| ||| ||||||||||||||  (bursty)
                      ↓   ↓      ↓
Queue (capacity 5):  [r1 r2 r3 r4 r5]  ← FULL → DROP
                          ↓
Output: r1 → r2 → r3 → r4 (constant rate, smoothed)
```

**Key difference from Token Bucket:**
- Token Bucket: allows burst **output** (drain fast when tokens available)
- Leaky Bucket: enforces constant **output** rate regardless of input (smoothing)

**Best for:** Traffic shaping in network devices, video streaming rate smoothing. Less common in application-layer APIs.

---

## 4. ALGORITHM COMPARISON TABLE

| Algorithm | Memory | Precision | Burst | Complexity | Best Use |
|---|---|---|---|---|---|
| Fixed Window | O(1) per key | Low (boundary spike) | Yes | Simple | Internal tools |
| Sliding Window Log | O(n) — stores every timestamp | Perfect | No | Medium | Low-traffic precision APIs |
| Sliding Window Counter | O(1) per key | ~98% accurate | No | Medium | **Production default** ✅ |
| Token Bucket | O(1) per key | Precise | Yes (by design) | Medium | Stripe-style APIs |
| Leaky Bucket | O(queue size) | Exact (fixed rate) | No (smoothed) | Simple | Network/traffic shaping |

---

## 5. IMPLEMENTING WITH NGINX

### Basic Rate Limiting in nginx.conf

```nginx
http {
    # Define a shared memory zone for storing rate limit state
    # "10m" = 10 MB of shared memory (~160,000 IP addresses)
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
    
    # Per-IP connection limit
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    server {
        listen 80;

        location /api/ {
            # Apply rate limit: burst=20 allows up to 20 requests queued
            # nodelay: don't delay burst requests, process all at once (then enforce)
            limit_req zone=api_limit burst=20 nodelay;
            
            # Max 10 concurrent connections per IP
            limit_conn conn_limit 10;
            
            # Return 429 instead of default 503
            limit_req_status 429;
            limit_conn_status 429;
            
            proxy_pass http://backend;
        }

        # More generous limit for static files
        location /static/ {
            limit_req zone=api_limit burst=100 nodelay;
            root /var/www;
        }
    }
}
```

### Nginx: Rate-Limit by API Key (not just IP)

```nginx
http {
    # Map the API key header to a variable
    map $http_x_api_key $api_key_var {
        default $http_x_api_key;
        ""      $binary_remote_addr;  # fallback to IP if no key
    }

    limit_req_zone $api_key_var zone=keyed_limit:10m rate=100r/m;

    server {
        location /api/v2/ {
            limit_req zone=keyed_limit burst=10 nodelay;
            proxy_pass http://backend;
        }
    }
}
```

### Tiered Rate Limiting (Free vs. Pro)

```nginx
http {
    # Rate limit by user tier (set by upstream auth service via header)
    map $http_x_user_tier $rate_limit_key {
        "free"    "free:$binary_remote_addr";
        "pro"     "pro:$binary_remote_addr";
        "enterprise" "enterprise:$binary_remote_addr";
        default   "unknown:$binary_remote_addr";
    }

    limit_req_zone "free:$binary_remote_addr"       zone=free_zone:5m  rate=10r/m;
    limit_req_zone "pro:$binary_remote_addr"        zone=pro_zone:10m  rate=100r/m;
    limit_req_zone "enterprise:$binary_remote_addr" zone=ent_zone:10m  rate=1000r/m;

    # Apply the appropriate zone based on tier
    # In practice, you'd use Lua (OpenResty) or upstream auth for this
}
```

---

## 6. RATE LIMITING IN MICROSERVICES

### The Three Layers of Rate Limiting

```
Client
  │
  ▼
[API Gateway]          ← Layer 1: Global entry point (Nginx, Kong, AWS API GW)
  │   ↓ 429            │  - Rate limit per IP, API key, tenant
  │   ← 429            │  - Protects ALL services uniformly
  ▼
[Service A]            ← Layer 2: Per-service limits (protect downstream)
  │                    │  - A payment service limits to 50 tx/sec
  │                    │  - An email service limits to 100 emails/hour
  ▼
[Database / Redis]     ← Layer 3: Circuit breaker + DB connection pool limits
                       │  - Prevents DB saturation even if layers 1+2 fail
```

### Distributed Rate Limiting with Redis

When you have multiple instances of a service, each instance needs to share rate limit state. Redis is the standard choice.

```
Instance A ──▶ Redis ◀── Instance B
               │
               ├── key: "rl:user:42:window:28567"  = 34
               ├── key: "rl:user:99:window:28567"  = 8
               └── TTL auto-expires old keys
```

**Redis Lua script for atomic sliding window counter (race-condition-safe):**
```lua
-- rate_limit.lua
-- KEYS[1] = current window key
-- KEYS[2] = prev window key  
-- ARGV[1] = limit
-- ARGV[2] = current window overlap ratio (0.0–1.0)
-- ARGV[3] = window TTL in seconds

local curr = tonumber(redis.call('INCR', KEYS[1]))
redis.call('EXPIRE', KEYS[1], ARGV[3])

local prev = tonumber(redis.call('GET', KEYS[2])) or 0
local estimated = math.floor(prev * tonumber(ARGV[2])) + curr

if estimated > tonumber(ARGV[1]) then
  redis.call('DECR', KEYS[1])  -- undo INCR
  return 0  -- denied
end

return 1  -- allowed
```

**Why Lua?** Redis executes Lua scripts atomically — no race condition between `GET` and `INCR` from concurrent requests.

### Express Middleware with Redis (Production Pattern)

```javascript
const express = require('express');
const redis = require('redis');

const client = redis.createClient({ url: process.env.REDIS_URL });
client.connect();

/**
 * Rate limiter middleware factory
 * @param {Object} options
 * @param {number} options.limit - max requests per window
 * @param {number} options.windowMs - window size in milliseconds
 * @param {Function} options.keyGenerator - fn(req) => string key
 */
function rateLimiter({ limit = 100, windowMs = 60_000, keyGenerator = (req) => req.ip }) {
  return async (req, res, next) => {
    const key = `rl:${keyGenerator(req)}`;
    const windowSec = Math.ceil(windowMs / 1000);
    const now = Date.now();
    const currentWindow = Math.floor(now / windowMs);
    const prevWindow = currentWindow - 1;

    const currentKey = `${key}:${currentWindow}`;
    const prevKey    = `${key}:${prevWindow}`;

    try {
      const [prevCount, currentCount] = await Promise.all([
        client.get(prevKey).then(v => parseInt(v) || 0),
        client.incr(currentKey)
      ]);

      client.expire(currentKey, windowSec * 2); // non-blocking

      const elapsed = (now % windowMs) / windowMs;
      const overlap = 1 - elapsed;
      const estimated = Math.floor(prevCount * overlap) + currentCount;

      // Set informational headers
      res.set('X-RateLimit-Limit', limit);
      res.set('X-RateLimit-Remaining', Math.max(0, limit - estimated));
      res.set('X-RateLimit-Reset', Math.ceil((currentWindow + 1) * windowMs / 1000));

      if (estimated > limit) {
        await client.decr(currentKey); // undo incr
        const retryAfter = Math.ceil(((currentWindow + 1) * windowMs - now) / 1000);
        res.set('Retry-After', retryAfter);
        return res.status(429).json({
          error: 'Too Many Requests',
          retryAfter
        });
      }

      next();
    } catch (err) {
      // Fail open: if Redis is down, don't block traffic
      // In security-sensitive contexts, you might fail closed
      console.error('Rate limiter Redis error:', err);
      next();
    }
  };
}

const app = express();

// Global limit: 1000 req/min per IP
app.use(rateLimiter({ limit: 1000, windowMs: 60_000 }));

// Strict limit on auth endpoints: 5 attempts/minute per IP
app.use('/api/auth/login', rateLimiter({
  limit: 5,
  windowMs: 60_000,
  keyGenerator: (req) => `login:${req.ip}`
}));

// Per-user limit for authenticated routes: 100 req/min
app.use('/api/', rateLimiter({
  limit: 100,
  windowMs: 60_000,
  keyGenerator: (req) => `user:${req.user?.id || req.ip}`
}));
```

### API Gateway Level (Kong / AWS API Gateway)

```yaml
# Kong rate-limit-advanced plugin configuration
plugins:
  - name: rate-limiting-advanced
    config:
      limit: [100]             # 100 requests
      window_size: [60]        # per 60 seconds
      identifier: consumer     # per-consumer (not per-IP)
      strategy: redis          # distributed state
      redis:
        host: redis.internal
        port: 6379
      sync_rate: 10            # sync to Redis every 10 requests (performance trade-off)
      namespace: api_v2        # Redis key prefix
```

---

## 7. 🔑 KEY NOTES / MEMORY ANCHORS

- **429 Too Many Requests** is the correct HTTP status code (not 503, not 403)
- **X-RateLimit-Limit / Remaining / Reset** — standard headers clients use to back off gracefully
- **Retry-After** header tells clients exactly when to retry (seconds or HTTP-date)
- **Fail open vs fail closed** — if Redis is down: fail open = allow traffic (availability), fail closed = reject all (security). Choose based on context. Auth endpoints → fail closed. Regular API → fail open.
- **The boundary spike** is the #1 interview gotcha for fixed window. Always mention it and why sliding window solves it
- **Token bucket = burst-friendly** (Stripe-style, fills up over time, can be spent fast). Most intuitive for API users: "you have credits that refill"
- **Leaky bucket = smoothing** (output is constant regardless of input spikes). Network use case, not API.
- **Sliding window counter** is the pragmatic middle ground — O(1) memory, ~98% accuracy, no boundary spikes. Default recommendation
- **Distributed systems need Redis** — in-memory rate limits across multiple instances don't share state → same user hits different instances → limit bypassed
- **Lua scripts in Redis** → atomic operations → no race conditions. Critical for correctness under concurrency
- **Rate limit keys should expire** — always set TTL. Otherwise Redis fills up forever with stale keys
- **Identity granularity matters:** IP → API key → user ID → tenant. IP alone is weak (shared NAT, CDN). API key is better. User ID is best.

---

## 8. WHAT'S CHALLENGING

1. **Distributed correctness** — Without atomic Redis operations (Lua), you'll have race conditions where two concurrent requests both read count=99 (limit=100), both increment to 100, and both pass — you've allowed 101.

2. **Key design** — Bad key design leaks memory. If your key is `rl:${userId}:${timestamp}` and timestamp is milliseconds, you create millions of keys that never expire.

3. **Choosing the right identity** — IP-based limits fail for corporate networks (100 employees → same IP). User-ID-based limits require auth before rate limiting (chicken-and-egg). Compromise: IP for unauthenticated, user-ID for authenticated.

4. **Handling Redis failure** — Your rate limiter depends on Redis. If Redis goes down and you fail closed, you've taken down your entire API. If you fail open, you lose protection. You need a circuit breaker around your rate limiter.

5. **Clock skew in distributed systems** — If Instance A and Instance B have different system clocks, their window boundaries misalign. Use `Date.now()` consistently (wall clock) not monotonic timers for window calculation.

6. **Graceful degradation UX** — Returning 429 with no `Retry-After` is hostile to API consumers. Always include retry instructions.

7. **Nginx shared memory zones** — The `limit_req_zone` memory is per-nginx-worker-shared, but only on a single machine. Multi-server Nginx setups need sticky sessions or a shared Redis backend.

---

## 9. USE CASES (Real Companies)

| Company | How They Use Rate Limiting |
|---|---|
| **GitHub** | 5,000 req/hour for authenticated, 60 req/hour for unauthenticated. API key required for higher limits |
| **Twitter/X** | Per-endpoint limits: 300 tweet reads/15min, 50 DMs/day. OAuth token is the identity key |
| **Stripe** | Token bucket per API key. 100 req/sec burst. Webhook delivery retries with exponential backoff |
| **Cloudflare** | Sliding window at edge nodes. Firewall rules match on rate. Can rate-limit specific URL patterns |
| **AWS API Gateway** | "Usage Plans" → API keys → throttle (req/sec, burst) + quota (req/day, req/month) |
| **Twilio** | Per-country-number rate limits on SMS to comply with carrier regulations |
| **Slack** | Tier-based: T1 (1 req/min), T2 (20 req/min), T3 (50 req/min), T4 (100 req/min) per method |

---

## 10. BEST PRACTICES

1. **Always return `Retry-After`** — tells well-behaved clients exactly when to retry. Reduces useless retry pressure.

2. **Use sliding window counter in production** — not fixed window (boundary spike risk), not log (memory risk).

3. **Store state in Redis, not in-memory** — in-memory state is per-process; Redis is shared across all instances.

4. **Use Lua scripts for atomic Redis operations** — prevents race conditions between check + increment.

5. **Rate limit at the API gateway first** — protect all downstream services uniformly before requests reach your application code.

6. **Apply stricter limits to sensitive endpoints** — `/login`, `/register`, `/forgot-password` should have drastically lower limits (5/min) than general API endpoints (1000/min).

7. **Separate limits by tier** — anonymous < free < paid < enterprise. Different limits communicate product value and protect your infrastructure.

8. **Set TTL on all rate limit keys** — `EXPIRE` every key you `INCR`. Otherwise you get infinite key accumulation in Redis.

9. **Fail open for non-critical APIs, fail closed for auth** — your /login rate limit MUST work; your general CRUD API can pass traffic when Redis is temporarily down.

10. **Log and monitor violations** — 429s are signals. A spike in 429s from one IP might be a scraper or attacker. Alert on them.

11. **Test the boundary spike** — write a test that fires 50 requests in the last second of one window and 50 in the first second of the next. A fixed window will pass all 100; a sliding window should reject ~50.

---

## 11. HANDS-ON EXERCISES

### Exercise 1 — Build and Verify the Boundary Spike

Prove to yourself that fixed window has the boundary problem:

```javascript
// boundary-spike-test.js
// Run with: node boundary-spike-test.js

const counters = new Map();

function fixedWindow(key, limit, windowMs) {
  const now = Date.now();
  const entry = counters.get(key);
  if (!entry || now - entry.windowStart >= windowMs) {
    counters.set(key, { count: 1, windowStart: now });
    return true;
  }
  if (entry.count < limit) {
    entry.count++;
    return true;
  }
  return false;
}

async function runTest() {
  const LIMIT = 10;
  const WINDOW = 1000; // 1 second window
  const KEY = 'test-user';

  // Phase 1: fire 10 requests in the last 100ms of window 1
  let allowed = 0;
  for (let i = 0; i < 10; i++) {
    if (fixedWindow(KEY, LIMIT, WINDOW)) allowed++;
  }
  console.log(`Window 1: ${allowed}/10 allowed`);

  // Wait until we're in the NEXT window
  await new Promise(r => setTimeout(r, 1050)); // 1.05s — new window starts

  // Phase 2: fire 10 more requests in the first 100ms of window 2
  let allowed2 = 0;
  for (let i = 0; i < 10; i++) {
    if (fixedWindow(KEY, LIMIT, WINDOW)) allowed2++;
  }
  console.log(`Window 2: ${allowed2}/10 allowed`);
  console.log(`Total in ~2 seconds: ${allowed + allowed2}/20`);
  console.log(`Should be at most 10, but fixed window allows 20 at boundary!`);
}

runTest();
```

**Expected output:** 10 + 10 = 20 requests allowed in a 2-second span with a "10/sec" limit. This IS the boundary spike.

---

### Exercise 2 — Sliding Window Counter (No Redis)

Build the sliding window counter algorithm from scratch with in-memory maps:

```javascript
// sliding-window-counter.js
// node sliding-window-counter.js

class SlidingWindowCounter {
  constructor(limit, windowMs) {
    this.limit = limit;
    this.windowMs = windowMs;
    this.windows = new Map(); // key -> Map(windowId -> count)
  }

  isAllowed(key) {
    const now = Date.now();
    const currentWindowId = Math.floor(now / this.windowMs);
    const prevWindowId = currentWindowId - 1;

    if (!this.windows.has(key)) {
      this.windows.set(key, new Map());
    }
    const userWindows = this.windows.get(key);

    // Increment current window
    userWindows.set(currentWindowId, (userWindows.get(currentWindowId) || 0) + 1);

    // Clean up old windows (keep only last 2)
    for (const [wid] of userWindows) {
      if (wid < prevWindowId) userWindows.delete(wid);
    }

    const prevCount = userWindows.get(prevWindowId) || 0;
    const currentCount = userWindows.get(currentWindowId);

    const elapsed = (now % this.windowMs) / this.windowMs;
    const overlap = 1 - elapsed;
    const estimated = Math.floor(prevCount * overlap) + currentCount;

    if (estimated > this.limit) {
      userWindows.set(currentWindowId, currentCount - 1); // undo
      return { allowed: false, estimated, limit: this.limit };
    }

    return { allowed: true, estimated, limit: this.limit };
  }
}

// Test it
const limiter = new SlidingWindowCounter(10, 1000);

console.log('Firing 15 requests rapidly:');
for (let i = 0; i < 15; i++) {
  const result = limiter.isAllowed('user-42');
  console.log(`Request ${i + 1}: ${result.allowed ? '✅ ALLOW' : '❌ DENY'} (estimated: ${result.estimated}/${result.limit})`);
}
```

---

### Exercise 3 — Token Bucket with Burst Test

```javascript
// token-bucket.js
// node token-bucket.js

class TokenBucket {
  constructor({ capacity, refillRate }) {
    this.capacity = capacity;        // max tokens
    this.tokens = capacity;          // start full
    this.refillRatePerMs = refillRate; // tokens per millisecond
    this.lastRefill = Date.now();
  }

  refill() {
    const now = Date.now();
    const elapsed = now - this.lastRefill;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillRatePerMs);
    this.lastRefill = now;
  }

  consume(n = 1) {
    this.refill();
    if (this.tokens >= n) {
      this.tokens -= n;
      return true;
    }
    return false;
  }

  get remaining() {
    this.refill();
    return Math.floor(this.tokens);
  }
}

async function sleep(ms) {
  return new Promise(r => setTimeout(r, ms));
}

async function runTest() {
  // 20 burst capacity, refill 5 tokens/second
  const bucket = new TokenBucket({ capacity: 20, refillRatePerMs: 5 / 1000 });

  console.log('=== BURST TEST: drain all 20 tokens instantly ===');
  for (let i = 0; i < 25; i++) {
    const ok = bucket.consume();
    console.log(`Request ${i + 1}: ${ok ? '✅' : '❌'} (remaining: ${bucket.remaining})`);
  }

  console.log('\nWaiting 2 seconds for refill (2s × 5 tokens/s = 10 tokens)...');
  await sleep(2000);

  console.log(`\nTokens after 2s wait: ${bucket.remaining}`);
  console.log('\n=== POST-REFILL TEST: fire 12 requests ===');
  for (let i = 0; i < 12; i++) {
    const ok = bucket.consume();
    console.log(`Request ${i + 1}: ${ok ? '✅' : '❌'} (remaining: ${bucket.remaining})`);
  }
}

runTest();
```

---

### Exercise 4 — Express + Redis Rate Limiter (Full Production Setup)

**Prerequisites:**
```bash
npm install express redis
# Run Redis locally: docker run -d -p 6379:6379 redis:alpine
```

```javascript
// server.js — full production-grade rate limiter
const express = require('express');
const redis = require('redis');

const client = redis.createClient({ url: 'redis://localhost:6379' });
client.on('error', (err) => console.error('Redis error:', err));
client.connect();

function createRateLimiter({ limit, windowMs, keyFn = (req) => req.ip, failOpen = true }) {
  return async (req, res, next) => {
    const key = keyFn(req);
    const windowSec = Math.ceil(windowMs / 1000);
    const now = Date.now();
    const cw = Math.floor(now / windowMs);
    const pw = cw - 1;

    const luaScript = `
      local curr = tonumber(redis.call('INCR', KEYS[1]))
      redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
      local prev = tonumber(redis.call('GET', KEYS[2])) or 0
      local est = math.floor(prev * tonumber(ARGV[2])) + curr
      if est > tonumber(ARGV[3]) then
        redis.call('DECR', KEYS[1])
        return {0, curr - 1, prev}
      end
      return {1, curr, prev}
    `;

    try {
      const elapsed = (now % windowMs) / windowMs;
      const overlap = (1 - elapsed).toFixed(4);

      const result = await client.eval(luaScript, {
        keys: [`rl:${key}:${cw}`, `rl:${key}:${pw}`],
        arguments: [String(windowSec * 2), overlap, String(limit)]
      });

      const [allowed, currentCount, prevCount] = result;
      const estimatedCount = Math.floor(prevCount * parseFloat(overlap)) + currentCount;

      res.set({
        'X-RateLimit-Limit': limit,
        'X-RateLimit-Remaining': Math.max(0, limit - estimatedCount),
        'X-RateLimit-Reset': Math.ceil((cw + 1) * windowMs / 1000)
      });

      if (!allowed) {
        const retryAfter = Math.ceil(((cw + 1) * windowMs - now) / 1000);
        res.set('Retry-After', retryAfter);
        return res.status(429).json({ error: 'Too Many Requests', retryAfter });
      }

      next();
    } catch (err) {
      console.error('Rate limiter error:', err.message);
      if (failOpen) {
        next(); // fail open: allow traffic when Redis is down
      } else {
        res.status(503).json({ error: 'Service temporarily unavailable' });
      }
    }
  };
}

const app = express();
app.use(express.json());

// Global: 100/min per IP
app.use(createRateLimiter({ limit: 100, windowMs: 60_000 }));

// Strict: 5/min on login
app.post('/api/login', createRateLimiter({
  limit: 5,
  windowMs: 60_000,
  keyFn: (req) => `login:${req.ip}`,
  failOpen: false  // fail closed for auth
}), (req, res) => {
  res.json({ message: 'Login processed' });
});

app.get('/api/data', (req, res) => {
  res.json({ data: 'Here is your result', remaining: res.getHeader('X-RateLimit-Remaining') });
});

app.listen(3000, () => console.log('Server on http://localhost:3000'));
```

**Test it:**
```bash
# Fire 10 requests quickly to /api/login
for i in {1..10}; do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/api/login
done
# Expected: 200 200 200 200 200 429 429 429 429 429
```

---

## 12. PROS & CONS

### Rate Limiting in General

| Pros | Cons |
|---|---|
| Protects server from overload | Adds latency (Redis round-trip ~0.5–2ms) |
| Prevents brute-force attacks | Complexity: distributed state management |
| Enables fair multi-tenant usage | False positives: legitimate bursty users get blocked |
| Graceful degradation under load | Requires Redis HA — another component to operate |
| Monetization enabler (free/paid tiers) | IP-based limits break behind NAT/CDN proxies |

### Per-Algorithm

| Algorithm | Pros | Cons |
|---|---|---|
| Fixed Window | Simplest implementation, O(1) memory | Boundary spike allows 2× traffic at window edges |
| Sliding Log | Perfectly precise | O(n) memory — impractical at scale |
| Sliding Window Counter | Low memory, ~98% accurate, no boundary spike | Approximate (not exact) |
| Token Bucket | Natural burst support, intuitive credit model | Requires floating-point time math, slightly complex |
| Leaky Bucket | Guarantees constant output rate | Kills burst; poor for interactive APIs |

---

## 13. INTERVIEW CHEAT SHEET

**Q: What's wrong with fixed window rate limiting?**  
A: The boundary spike problem — a user can send 2× the limit by sending requests at the end of one window and the beginning of the next. Sliding window counters solve this.

**Q: How do you implement rate limiting across multiple instances?**  
A: Shared Redis store. Each instance reads from and writes to the same Redis keys. Use Lua scripts for atomic check-and-increment to prevent race conditions.

**Q: What HTTP status code should rate limiting return?**  
A: 429 Too Many Requests, with `Retry-After` and `X-RateLimit-*` headers.

**Q: Token bucket vs sliding window — when to use which?**  
A: Token bucket when you want to allow burst (e.g., Stripe API — you accumulate tokens and can spend them quickly). Sliding window counter when you want to enforce a sustained request rate without allowing burst spikes.

**Q: What's the difference between rate limiting and throttling?**  
A: Rate limiting rejects excess requests (429). Throttling queues or slows excess requests (adds delay). Rate limiting protects the server; throttling smooths traffic while maintaining service.

**Q: Should you fail open or closed when Redis is down?**  
A: Depends on context. For auth/security endpoints (login, password reset): fail closed to maintain security. For general API endpoints: fail open to maintain availability. Log the failure and alert.

**Q: How does Nginx rate limiting work?**  
A: `limit_req_zone` defines a shared memory zone with a key (usually IP) and rate. `limit_req` applies it with an optional burst queue. Uses token bucket internally.

---

## 14. REFERENCES

### Official Documentation
- [RFC 6585 — HTTP 429 Too Many Requests](https://tools.ietf.org/html/rfc6585)
- [Nginx limit_req_module docs](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- [Redis EVAL + Lua scripting](https://redis.io/docs/manual/programmability/eval-intro/)
- [AWS API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- [Cloudflare Rate Limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/)

### Books
- 📘 **System Design Interview Vol. 1** — Alex Xu — Chapter 4: Design a Rate Limiter (the best concise treatment)
- 📗 **Designing Data-Intensive Applications** — Kleppmann — Chapter 8: Distributed system problems (clock skew, race conditions)
- 📙 **High Performance Browser Networking** — Grigorik — Chapter 12: HTTP/2 flow control (related rate concepts)

### Real Projects to Study
| Project | URL | What to Look At |
|---|---|---|
| `express-rate-limit` npm | github.com/express-rate-limit/express-rate-limit | Store adapters, sliding window implementation |
| Redis `rate-limiter-flexible` | github.com/animir/node-rate-limiter-flexible | Production Node.js library, all 5 algorithms |
| Nginx Plus rate limiting | nginx.com/blog/rate-limiting-nginx | Official Nginx blog on rate limiting patterns |
| Envoy proxy rate limit | github.com/envoyproxy/ratelimit | gRPC-based distributed rate limit service |
| Kong rate-limit-advanced | docs.konghq.com/hub/kong-inc/rate-limiting-advanced | Enterprise API gateway implementation |

---

*← [SD-03: NodeJS API Development](sd-03-nodejs-api-development.md) | [SD-05: Load Balancer](sd-05-load-balancer.md) →*
