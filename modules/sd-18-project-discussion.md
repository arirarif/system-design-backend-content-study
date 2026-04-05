# SD-18: Project Discussion — Putting It All Together

> **Track:** System Design · **Module:** 18 of 18  
> **Navigation:** ← [SD-17: Proximity Service](sd-17-proximity-service.md)

---

## 1. THE COMPLETE CURRICULUM AT A GLANCE

You've completed 18 modules. Here's what you can now do — and how everything connects.

```
Fundamentals          →  API Layer          →  Resilience & Scale
─────────────────────────────────────────────────────────────────
SD-01 System Design      SD-03 Node.js API     SD-04 Rate Limiting
SD-02 Math for SD        SD-11 WebSockets      SD-05 Load Balancer
                         SD-14 DB Transactions SD-09 Redis
                                               SD-10 RabbitMQ

Infrastructure        →  Observability       →  Real Systems
─────────────────────────────────────────────────────────────────
SD-06 AWS                SD-13 OpenTelemetry   SD-12 URL Shortener
SD-07 Docker             SD-14 DB Monitoring   SD-16 Chat App
SD-08 Microservices      SD-15 K8s Monitoring  SD-17 Proximity/Yelp
SD-15 Kubernetes
```

---

## 2. THE SYSTEM DESIGN INTERVIEW FRAMEWORK

When given a system design problem in an interview, use this structure every time.

### Step 1: Clarify Requirements (5 minutes)

Never start designing without clarifying:

```
Functional:
  - What are the core features? (3-5 max)
  - What is explicitly OUT of scope?
  
Non-Functional:
  - How many users? DAU / MAU?
  - Read vs write ratio?
  - Latency SLA? (P99 < X ms?)
  - Consistency requirements? (strong vs eventual?)
  - Availability target? (99.9%? 99.99%?)
  - Data retention? (7 days? Forever?)
  - Global or single region?
```

**Interviewer says "design Twitter":**  
Wrong: "OK so we need..."  
Right: "Before I start, let me clarify scope. Are we designing the full Twitter or specific components? If I focus on the tweet feed: read-heavy or write-heavy? Do we need to design the fan-out service? What's the scale — 500M DAU like real Twitter, or smaller? Let me assume..."

---

### Step 2: Back-of-Envelope Estimation (3 minutes)

Always do these calculations. They dictate your architecture choices.

```
Usage pattern → Choose storage type
  Write-heavy → Consider LSM-tree DBs (Cassandra), Kafka, Redis streams
  Read-heavy  → Add caching layer (Redis), read replicas, CDN

QPS → Choose service count
  Rule: 1 Node.js API pod ≈ 1,000-3,000 RPS (depending on I/O)
  Rule: 1 Redis node ≈ 100,000 ops/sec
  Rule: 1 PostgreSQL primary ≈ 5,000-10,000 QPS (with indexes)

Data size → Choose storage strategy
  < 100GB → Single PostgreSQL instance (simple)
  100GB-1TB → PostgreSQL + partitioning + read replicas
  > 1TB → Sharding or distributed DB (CockroachDB, Cassandra)

Latency requirements:
  < 10ms P99  → Pure in-memory (Redis)
  < 50ms P99  → Cache-aside (Redis + DB)
  < 200ms P99 → DB with good indexes
  > 200ms P99 → Acceptable for non-critical paths
```

---

### Step 3: High-Level Architecture (10 minutes)

Draw the components and their connections. Name each one.

```
Client → CDN → (optional) API Gateway → Load Balancer → Services
                                               ↓
                                          [App Servers]
                                          /           \
                                     [Cache]        [Database]
                                    (Redis)        (PostgreSQL)
                                                        |
                                               [Read Replica]
                                                        
Async path:
App Servers → Message Queue (RabbitMQ/Kafka) → Workers
```

**State the layers explicitly:**
1. Client layer (browser, mobile)
2. Edge layer (CDN, DDoS protection)
3. API gateway (auth, rate limiting, routing)
4. Application layer (stateless services)
5. Cache layer (Redis)
6. Persistence layer (DB primary + replicas)
7. Async layer (message queue + workers)

---

### Step 4: Deep Dive Key Components (15 minutes)

Pick 2-3 hard components and go deep. Don't go deep on obvious parts.

**What to go deep on:**
- The component that handles the hardest constraint (high QPS, strict latency, complex consistency)
- The data model (most interviewers want to see schema design)
- The most novel/non-obvious part of your design

**Common deep-dive areas:**

**Database schema:**
```sql
-- Always: primary keys, foreign keys, NOT NULL, indexes on query columns
-- Show you know: UUID vs serial, JSONB for flexible data, partial indexes, composite indexes
```

**Caching strategy:**
```
Cache-aside (lazy):     Read → hit? return. Miss → DB read → cache set → return.
Write-through:          Write → cache write → DB write simultaneously.
Write-behind:           Write → cache write → async DB write later (risk: data loss on crash).
Read-through:           Cache handles DB reads transparently.
```

**API design:**
```
REST conventions:
  GET    /resources          → list
  GET    /resources/:id      → get one
  POST   /resources          → create
  PATCH  /resources/:id      → partial update
  DELETE /resources/:id      → delete

Pagination:
  Cursor-based:  GET /messages?after=<id>&limit=50  → stable, handles inserts between pages
  Offset-based:  GET /messages?offset=100&limit=50  → simpler, drifts when new items inserted
```

---

### Step 5: Handle Failure + Scaling (5 minutes)

Show you think about edge cases:

```
What happens when the DB goes down?
  → Read replicas serve reads; cache warms with recent data; writes fail gracefully with 503

What happens when Redis goes down?
  → Fall through to DB; accept higher latency; circuit breaker prevents DB flood

What happens when a service crashes mid-request?
  → Idempotency keys; at-least-once delivery; dedup on consumer side

How do you scale from 100 to 100M users?
  → Add caching → read replicas → horizontal scaling of app layer → DB sharding
```

---

## 3. MODULE-TO-PROBLEM MAPPING

This table maps common interview problems to the modules that directly apply:

| Interview Problem | Primary Modules |
|---|---|
| URL Shortener | SD-12 (mapping), SD-09 (Redis), SD-06 (AWS) |
| Chat App / Messaging | SD-11 (Sockets), SD-09 (Redis), SD-10 (RabbitMQ) |
| Yelp / Proximity Service | SD-17 (geohash), SD-09 (Redis geo), SD-14 (DB) |
| Twitter / Social Feed | SD-03 (API), SD-09 (Redis), SD-10 (fanout), SD-06 (CDN) |
| Rate Limiter | SD-04 (rate limiting), SD-09 (Redis sliding window) |
| Notification System | SD-10 (RabbitMQ), SD-08 (microservices), SD-06 (SNS/SQS) |
| Design YouTube | SD-06 (S3/CDN), SD-07 (Docker), SD-14 (read replicas) |
| Design a Key-Value Store | SD-09 (Redis internals), SD-02 (consistent hashing) |
| API Design + Auth | SD-03 (Node.js API), SD-04 (rate limiting) |
| Deploy Microservices | SD-07 (Docker), SD-08 (networking), SD-15 (K8s) |
| Observability / Debugging | SD-13 (OpenTelemetry), SD-14 (DB monitoring) |

---

## 4. ARCHITECTURAL PATTERNS CHEAT SHEET

### Pattern 1: Cache-Aside (Most Common)

```javascript
// All 3 cache strategies in one helper
async function getWithCache(key, fetchFn, ttlSeconds = 3600) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);
  
  const data = await fetchFn();
  await redis.setEx(key, ttlSeconds, JSON.stringify(data));
  return data;
}

// Usage
const business = await getWithCache(
  `business:${id}`,
  () => db.query('SELECT * FROM businesses WHERE id = $1', [id]).then(r => r.rows[0])
);
```

### Pattern 2: Async Fan-Out (Notifications, email, analytics)

```javascript
// Producer: fire-and-forget async work
await channel.sendToQueue('notifications', Buffer.from(JSON.stringify({
  userId,
  message: 'Your order was shipped',
  type: 'push'
})), { persistent: true });

// Consumer: process at own pace
channel.consume('notifications', async (msg) => {
  const payload = JSON.parse(msg.content.toString());
  await sendPushNotification(payload);
  channel.ack(msg);
}, { noAck: false });
```

### Pattern 3: Idempotent Write

```sql
-- Idempotent: safe to call multiple times with same input
INSERT INTO orders (id, user_id, amount)
VALUES ($1, $2, $3)
ON CONFLICT (id) DO NOTHING;
-- First call: inserts. Subsequent calls with same ID: do nothing.
```

### Pattern 4: Circuit Breaker

```javascript
// Prevent cascading failures when a dependency is down
const breaker = new CircuitBreaker(callDB, {
  timeout: 3000,          // fail if > 3s
  errorThresholdPercentage: 50,  // open after 50% failures
  resetTimeout: 30000     // try again after 30s
});

breaker.fallback(() => getCachedVersion()); // serve stale on open circuit
```

### Pattern 5: CQRS (Command Query Responsibility Segregation)

```
Write path (Command): Client → API → Primary DB → CDC → Read models
Read path  (Query):   Client → API → Read Replica / Cache / Elasticsearch

Why: read and write have different scaling needs. Read models can be
denormalized for query performance without affecting write integrity.
```

---

## 5. COMMON MISTAKES IN SYSTEM DESIGN INTERVIEWS

### Mistake 1: Jumping to solution without requirements

Don't design a Twitter that needs to handle 500M DAU when the interviewer wanted 10k DAU startups. Always calibrate first.

### Mistake 2: Over-engineering from the start

A startup with 10k users doesn't need Kafka, Kubernetes, and a sharded database. Show you can start simple and identify when to add complexity.

```
Stage 1 (0-10k users):     Single server, PostgreSQL, no cache
Stage 2 (10k-100k users):  Separate DB server, add Redis cache
Stage 3 (100k-1M users):   Load balancer + multiple API servers, read replicas
Stage 4 (1M-10M users):    Microservices, CDN, message queue for async work
Stage 5 (10M+ users):      Database sharding, multi-region, dedicated infra per service
```

### Mistake 3: Ignoring failure modes

Every design must answer: what happens when X fails?

```
DB primary fails  → failover to replica (Patroni, RDS Multi-AZ)
Cache fails       → fall through to DB (accept latency spike)
Message queue full → backpressure, circuit break, drop + dead-letter queue
Network partition → consistency vs availability (CAP theorem) — pick one
```

### Mistake 4: No data model

Abstract boxes aren't enough. Show at least: 2-3 key tables, primary keys, relevant indexes, relationships.

### Mistake 5: Ignoring cost

Cloud infra costs money. An interviewer at a senior level expects you to know:

```
PostgreSQL RDS Multi-AZ db.r6g.2xl = ~$800/month
ElastiCache r6g.large              = ~$120/month
ECS Fargate (0.25 vCPU, 0.5GB) ×10 containers = ~$50/month
CloudFront (10TB/month transfer)   = ~$850/month
```

### Mistake 6: Forgetting consistency tradeoffs

When you add a cache, you create eventual consistency. Be explicit: "Business data is eventually consistent — cache TTL is 5 minutes, so a business update takes up to 5 minutes to reflect in search results. This is acceptable because business hours rarely change."

---

## 6. YOUR PERSONAL REVISION CHECKLIST

Use this before a system design interview:

**Foundations (SD-01, SD-02):**
- [ ] Can you draw a scalability pyramid (vertical → horizontal → distributed)?
- [ ] Can you calculate RPS from DAU?
- [ ] Can you state CAP theorem and give an example of each tradeoff?
- [ ] Can you explain consistent hashing and why it minimizes key remapping?

**API + Rate Limiting (SD-03, SD-04):**
- [ ] Can you design a JWT auth flow from scratch (register, login, middleware)?
- [ ] Can you implement sliding window rate limiting with Redis?
- [ ] Can you explain the difference between token bucket and sliding window?

**Infrastructure (SD-05, SD-06, SD-07, SD-08):**
- [ ] Can you draw a Docker Compose stack for a 3-tier app?
- [ ] Can you name 5 AWS services and when you'd use each?
- [ ] Can you explain how service discovery works in Docker (DNS) and K8s (CoreDNS)?
- [ ] Can you write a basic Nginx upstream config with load balancing strategies?

**Real-Time + Async (SD-09, SD-10, SD-11):**
- [ ] Can you explain how Redis pub/sub differs from Redis Streams?
- [ ] Can you explain exactly why you need a Redis adapter for Socket.IO at scale?
- [ ] Can you describe the AMQP exchange types (direct, fanout, topic)?
- [ ] Can you draw the Socket.IO connection upgrade flow?

**Kubernetes (SD-15):**
- [ ] Can you explain Pod vs Deployment vs StatefulSet?
- [ ] Can you explain liveness vs readiness probe?
- [ ] Can you write an HPA that scales on CPU?
- [ ] Can you explain how K8s service discovery works?

**Observability (SD-13, SD-14):**
- [ ] Can you explain what a trace, span, and traceId are?
- [ ] Can you name the top 5 PostgreSQL monitoring queries?
- [ ] Can you explain optimistic vs pessimistic locking and when to use each?

**System Design Problems (SD-12, SD-16, SD-17):**
- [ ] URL Shortener: what's the short code algorithm? How does cache-aside work?
- [ ] Chat App: why do you need a Redis adapter? How do you handle presence?
- [ ] Proximity Service: what are the two steps of geospatial search? What's the neighbor problem?

---

## 7. ARCHITECTURE DECISION RECORD TEMPLATE

Use this when making technology choices in real projects:

```markdown
## Decision: [Title]

### Status: Accepted

### Context
[What is the situation that requires a decision?]

### Decision
[What was decided and why?]

### Options Considered
1. [Option A] — Pro: X, Con: Y
2. [Option B] — Pro: X, Con: Y
3. [Option C] — Pro: X, Con: Y

### Consequences
- Positive: [What improves?]
- Negative: [What gets harder?]
- Neutral: [What changes without clear benefit/harm?]
```

**Example — Redis vs DB for rate limiting:**

```markdown
## Decision: Use Redis for rate limiting counters

### Status: Accepted

### Context
Need to limit API to 100 req/min per user. API runs on 5 pods.

### Decision
Use Redis sliding window with sorted sets. Each pod writes to shared Redis.

### Options Considered
1. In-memory per pod — Pro: no network hop. Con: 5 pods = 5× the limit effectively
2. Redis sorted set — Pro: consistent across pods, atomic ZADD/ZREMRANGEBYSCORE, TTL-based expiry. Con: extra Redis dependency, ~0.5ms per check
3. PostgreSQL counter — Pro: no extra infra. Con: high write load, no TTL, too slow

### Consequences
- Positive: accurate rate limiting across all pods
- Negative: Redis becomes a dependency for every API request
```

---

## 8. WHAT HAPPENS AFTER THIS CURRICULUM

This curriculum took you from "what is system design?" to being able to build and deploy production-grade distributed systems. Here's what to do next:

### Deepen Specific Areas

```
Databases deeper:
  → "Designing Data-Intensive Applications" (Kleppmann) — the bible
  → CMU Database Systems (free on YouTube) — for DB internals

Distributed Systems:
  → MIT 6.824 Distributed Systems (free on MIT OpenCourseWare)
  → "Distributed Systems" by Maarten van Steen (free PDF)

System Design Interviews:
  → "System Design Interview" Vol 1 & 2 — Alex Xu
  → Grokking the System Design Interview (Educative)

Real code to read:
  → Redis source (C) — incredible engineering
  → Nginx source — master/worker architecture
  → Node.js libuv — event loop internals
```

### Build More Projects

Each project forces you to make decisions and discover problems not in any book:

1. **Clone Twitter home feed** — fan-out, denormalized timelines, cache invalidation
2. **Build Kafka from scratch** (toy version) — log segments, consumer groups, offsets
3. **Build a key-value store** (toy Redis) — hash table + RDB snapshot + AOF
4. **Build a circuit breaker library** — state machine: closed → open → half-open
5. **Multi-region deployment** — Route 53 geolocation routing → 2 AWS regions → data sync

### Interview Preparation

```
Easy wins (< 1 week each):
  Implement: sliding window rate limiter, LRU cache, URL shortener
  Design: pastebin, TinyURL, notification service

Medium (1-2 weeks each):
  Implement: WebSocket chat app (done — SD-16!)
  Design: Twitter, Discord, Uber

Hard (deep research required):
  Design: Google Drive, YouTube, WhatsApp at global scale
  Implement: distributed lock (Redis Redlock), distributed transaction (2PC/saga)
```

---

## 9. 🔑 KEY NOTES / MEMORY ANCHORS

- **Every design is a series of tradeoffs** — there is no "correct" answer in system design. There is only "given these constraints, this is the best tradeoff I can justify." Interviewers reward the ability to articulate tradeoffs, not to produce a perfect diagram.
- **The back-of-envelope calculation is non-negotiable** — it separates senior engineers from mid-level. A 10-minute estimate tells you: one server vs. cluster, PostgreSQL vs. Cassandra, Redis vs. CDN.
- **Stateless > Stateful in the application layer** — keep app servers stateless (no local session, no in-memory state that can't survive a pod restart). Push state to Redis/DB. This is the only way horizontal scaling works.
- **Read path and write path have different scaling needs** — always design them separately. Read path: CDN + cache + read replicas. Write path: primary DB + async queue for non-critical work.
- **Async is the answer to most high-throughput write problems** — don't pay for email send latency in your API response time. Enqueue and return 202 Accepted.
- **Observability is not optional in production** — every service you build should have: a `/health` endpoint, structured JSON logs, Prometheus metrics, and distributed tracing. Without these, debugging production issues is guesswork.

---

## 10. CONGRATULATIONS

You have completed the full **System Design & Backend Engineering** curriculum:

| Module | Topic | Status |
|---|---|---|
| SD-01 | System Design Basics | ✅ |
| SD-02 | Mathematics for System Design | ✅ |
| SD-03 | Node.js API Development | ✅ |
| SD-04 | Rate Limiting | ✅ |
| SD-05 | Load Balancer | ✅ |
| SD-06 | AWS for Scaling | ✅ |
| SD-07 | Docker for Backend Engineers | ✅ |
| SD-08 | Microservice Networking | ✅ |
| SD-09 | Redis | ✅ |
| SD-10 | RabbitMQ | ✅ |
| SD-11 | Sockets | ✅ |
| SD-12 | Mapping System Design | ✅ |
| SD-13 | OpenTelemetry Tracing | ✅ |
| SD-14 | Database Scaling & Monitoring | ✅ |
| SD-15 | Kubernetes | ✅ |
| SD-16 | Fullstack Chat App Project | ✅ |
| SD-17 | Proximity Service | ✅ |
| SD-18 | Project Discussion | ✅ ← YOU ARE HERE |

You now have the mental models, vocabulary, and practical code to build, deploy, scale, observe, and reason about production distributed systems. The rest is practice.

---

## 11. REFERENCES

### System Design
- 📘 **System Design Interview Vol. 1 & 2** — Alex Xu
- 📗 **Designing Data-Intensive Applications** — Martin Kleppmann  
- 📙 **Clean Architecture** — Robert C. Martin
- 📄 [High Scalability](http://highscalability.com/) — real architecture case studies

### Engineering Blogs
| Company | Blog |
|---|---|
| Netflix | [Netflix Tech Blog](https://netflixtechblog.com/) |
| Uber | [Uber Engineering](https://www.uber.com/en-US/blog/engineering/) |
| Airbnb | [Airbnb Engineering](https://medium.com/airbnb-engineering) |
| Discord | [Discord Engineering](https://discord.com/blog/engineering) |
| Cloudflare | [Cloudflare Blog](https://blog.cloudflare.com/) |

### Open Source Projects to Study
| Project | Why |
|---|---|
| [Redis](https://github.com/redis/redis) | Data structures, persistence, Pub/Sub |
| [Nginx](https://github.com/nginx/nginx) | Reverse proxy, load balancing |
| [RabbitMQ](https://github.com/rabbitmq/rabbitmq-server) | Message broker internals |
| [Kubernetes](https://github.com/kubernetes/kubernetes) | Container orchestration |
| [Prometheus](https://github.com/prometheus/prometheus) | Time-series metrics |
| [Jaeger](https://github.com/jaegertracing/jaeger) | Distributed tracing |

---

*← [SD-17: Proximity Service](sd-17-proximity-service.md)*
