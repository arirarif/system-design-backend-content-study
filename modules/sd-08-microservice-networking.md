# SD-08: Microservice Networking

> **Track:** System Design · **Module:** 08 of 18  
> **Navigation:** ← [SD-07: Docker For Backend Engineers](sd-07-docker-for-backend-engineers.md) | [SD-09: Redis](sd-09-redis.md) →

---

## 1. WHY Microservice Networking

**The problem with monoliths at scale:**  
In a monolith, your user service calls your order service via an in-process function call — zero network overhead, zero failure modes. When you split into microservices, that function call becomes an HTTP request — it can fail, timeout, be slow, or get lost.

**New networking challenges microservices introduce:**
- **Service Discovery** — how does "order-service" find the IP/port of "user-service" when there are 50 instances spread across 20 hosts?
- **Load Balancing** — which of the 50 user-service instances should this request go to?
- **Fault Tolerance** — what happens when user-service is slow? Do we wait forever? Do we overwhelm it with retries?
- **Observability** — which of the 30 services in a request chain caused the 800ms latency?
- **Security** — how do we ensure only authorized services communicate with each other?
- **Protocol mismatch** — service A speaks HTTP/1.1, service B prefers gRPC, service C uses WebSockets

**Mental model:**  
In a city, monolith = a giant factory where all workers are in the same building, talking face-to-face. Microservices = factories spread across the city, communicating via phone and postal mail. You now need: phone directories (service discovery), post offices (message brokers), reliability rules (retry/circuit breaker), and tracking numbers (tracing).

---

## 2. SERVICE DISCOVERY

How do services find each other without hardcoded IP addresses?

### The Problem

```
user-service needs to call order-service.
order-service runs on 5 dynamic EC2 instances with different IPs.
IPs change on every deploy, auto-scale event, or instance replacement.
You can't hardcode IPs.
```

### Client-Side Discovery

The calling service (client) queries a **Service Registry** to get the list of available instances, then picks one itself.

```
order-service                   Service Registry (Consul / Eureka)
     │                                │
     │── "Where is user-service?" ───▶│
     │◀── [10.0.1.5:3001,            │
     │     10.0.1.6:3001,            │
     │     10.0.1.7:3001] ───────────│
     │
     │── chooses 10.0.1.6:3001 (load balance locally)
     │── calls http://10.0.1.6:3001/users/42
```

Used by: Netflix Eureka, Consul in agent mode.

### Server-Side Discovery

The client calls a known stable address (load balancer DNS). The load balancer queries the registry and picks an instance.

```
order-service
     │
     │── http://user-service/users/42   ← stable DNS name, never changes
              │
         Load Balancer / API Gateway
              │── queries registry
              │── picks instance
              └── forwards to 10.0.1.6:3001
```

Used by: AWS ALB + ECS Service Discovery, Kubernetes.

### DNS-Based Discovery (Kubernetes)

```
In Kubernetes, every Service gets a DNS name automatically:
  user-service.default.svc.cluster.local

order-service calls: http://user-service:3000/users/42
kube-dns resolves "user-service" → ClusterIP of the Service
Service proxy (kube-proxy) routes to a healthy Pod

No registry querying needed — DNS + kube-proxy handles it.
```

---

## 3. INTER-SERVICE COMMUNICATION PATTERNS

### 3.1 Synchronous: REST (HTTP/1.1)

The caller waits for the response.

```javascript
// order-service calling user-service
const axios = require('axios');

async function getUserById(userId) {
  const response = await axios.get(
    `http://user-service:3000/users/${userId}`,
    { timeout: 3000 }  // always set a timeout!
  );
  return response.data;
}
```

**Pros:** Simple, universal, easy to debug with curl  
**Cons:** Tight coupling (if user-service is down, order-service fails), latency adds up in chains

---

### 3.2 Synchronous: gRPC

Google's Remote Procedure Call. Uses **Protocol Buffers** (binary serialization) over **HTTP/2** (multiplexed, streaming).

```protobuf
// user.proto
syntax = "proto3";

service UserService {
  rpc GetUser(GetUserRequest)   returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);  // server streaming
}

message GetUserRequest { string user_id = 1; }
message User {
  string id    = 1;
  string name  = 2;
  string email = 3;
}
```

```javascript
// gRPC server (user-service)
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('user.proto');
const proto = grpc.loadPackageDefinition(packageDef).user;

const server = new grpc.Server();
server.addService(proto.UserService.service, {
  getUser: async (call, callback) => {
    const user = await db.findUser(call.request.user_id);
    callback(null, { id: user.id, name: user.name, email: user.email });
  }
});
server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  server.start();
});

// gRPC client (order-service)
const client = new proto.UserService('user-service:50051', grpc.credentials.createInsecure());

client.getUser({ user_id: '42' }, (err, response) => {
  if (err) console.error(err);
  else console.log('User:', response);
});
```

**gRPC vs REST:**
| | REST | gRPC |
|---|---|---|
| Protocol | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
| Payload size | Larger (text JSON) | ~3-10× smaller (binary) |
| Speed | Baseline | ~5-10× faster |
| Type safety | Schema optional (OpenAPI) | Enforced by .proto schema |
| Browser support | Universal | Limited (needs grpc-web proxy) |
| Streaming | SSE/WebSocket separate | First-class (4 streaming modes) |
| Best for | Public APIs | Internal microservice calls |

---

### 3.3 Asynchronous: Message Queue

Services communicate through a message broker. The producer fires and forgets. The consumer processes at its own pace.

```
order-service ──POST /orders──▶ order created
     │                                │
     └── publish to queue ────────────▶ [notification-queue]
                                              │
                                    notification-service ◀── polls
                                              │
                                   sends email/SMS/push
```

**Why async:**
- **Decoupling** — order-service doesn't care if notification-service is slow/down
- **Resilience** — messages accumulate in queue; notification-service catches up when it recovers
- **Backpressure** — notification-service consumes at its own rate regardless of order spike

Covered in depth in SD-10 (RabbitMQ).

---

### 3.4 Event-Driven: Event Bus / Pub-Sub

Services publish events. Multiple subscribers react independently.

```
order-service publishes → "order.created" event
                              │
              ┌───────────────┼───────────────┐
              │               │               │
    notification-svc   analytics-svc    warehouse-svc
    (send email)       (update metrics) (reserve stock)
```

**Key difference from message queue:**
- Queue: one producer, one consumer (point-to-point, competing consumers)
- Pub/Sub: one producer, multiple independent consumers (broadcast fan-out)

---

## 4. RESILIENCE PATTERNS

### 4.1 Timeout

**Always set a timeout on outbound calls.** Without it, a slow downstream service causes your threads (or event loop) to hang indefinitely.

```javascript
// Bad: no timeout
const response = await axios.get('http://user-service/users/42');

// Good: always timeout
const response = await axios.get('http://user-service/users/42', {
  timeout: 3000  // 3 seconds max
});
```

**Timeout budget / cascading timeouts:**
```
API Gateway timeout: 10s
  └── order-service timeout: 8s
        └── user-service timeout: 4s
              └── DB query timeout: 2s

Each layer must have a timeout shorter than its caller's timeout.
Otherwise: order-service times out at 8s, but user-service is still running its 4s call.
```

---

### 4.2 Retry with Exponential Backoff

**Don't retry immediately** — if the service is overloaded, hammering it with instant retries makes it worse.

```javascript
async function callWithRetry(fn, { maxRetries = 3, baseDelayMs = 100 } = {}) {
  let lastError;
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      
      // Don't retry on client errors (4xx) — they won't fix themselves
      if (err.response?.status >= 400 && err.response?.status < 500) {
        throw err;
      }
      
      if (attempt < maxRetries - 1) {
        // Exponential backoff with jitter
        const delay = baseDelayMs * Math.pow(2, attempt) + Math.random() * 100;
        console.log(`Attempt ${attempt + 1} failed. Retrying in ${delay.toFixed(0)}ms...`);
        await new Promise(r => setTimeout(r, delay));
      }
    }
  }
  throw lastError;
}

// Usage
const user = await callWithRetry(() =>
  axios.get('http://user-service/users/42', { timeout: 3000 })
);
```

**Retry only:**
- 5xx errors (server errors — transient)
- Network timeouts / connection refused
- **Never retry:** 4xx errors (bad request — won't change), non-idempotent mutations (POST) without idempotency keys

**Jitter is critical** — without jitter, all retrying clients back off to the same millisecond and produce a synchronized retry storm. Jitter spreads them out.

---

### 4.3 Circuit Breaker

**The problem:** If user-service is down, every request to order-service that needs user data will hang for 3 seconds (timeout), then fail. With 100 req/sec, you have 300 pending requests all waiting for timeouts. Your service thread pool exhausts. Order-service goes down too.

**Circuit breaker prevents cascading failure:**

```
States:
  CLOSED (normal): requests pass through
       │
       │ failure_threshold exceeded (e.g., 5 failures in 10 seconds)
       ▼
  OPEN (tripped): requests fail immediately without calling the service
       │          (saves resources, gives broken service time to recover)
       │
       │ after cool_down period (e.g., 30 seconds)
       ▼
  HALF-OPEN (probing): allow one request through
       │                If it succeeds → CLOSED
       └───────────────  If it fails   → OPEN again
```

```javascript
class CircuitBreaker {
  constructor(fn, { failureThreshold = 5, cooldownMs = 30000, timeout = 3000 } = {}) {
    this.fn = fn;
    this.failureThreshold = failureThreshold;
    this.cooldownMs = cooldownMs;
    this.timeout = timeout;
    
    this.failures = 0;
    this.state = 'CLOSED';      // CLOSED | OPEN | HALF_OPEN
    this.openedAt = null;
  }

  async call(...args) {
    if (this.state === 'OPEN') {
      // Check if cooldown has passed
      if (Date.now() - this.openedAt >= this.cooldownMs) {
        this.state = 'HALF_OPEN';
        console.log('Circuit HALF_OPEN — probing...');
      } else {
        throw new Error('Circuit is OPEN — request rejected');
      }
    }

    try {
      const result = await Promise.race([
        this.fn(...args),
        new Promise((_, reject) => setTimeout(() => reject(new Error('Timeout')), this.timeout))
      ]);

      // Success: reset
      this.failures = 0;
      if (this.state === 'HALF_OPEN') {
        this.state = 'CLOSED';
        console.log('Circuit CLOSED — service recovered');
      }
      return result;
    } catch (err) {
      this.failures++;
      if (this.failures >= this.failureThreshold || this.state === 'HALF_OPEN') {
        this.state = 'OPEN';
        this.openedAt = Date.now();
        console.log(`Circuit OPEN after ${this.failures} failures`);
      }
      throw err;
    }
  }
}

// Usage
const getUserBreaker = new CircuitBreaker(
  (userId) => axios.get(`http://user-service/users/${userId}`),
  { failureThreshold: 5, cooldownMs: 15000 }
);

app.get('/orders/:id', async (req, res) => {
  try {
    const user = await getUserBreaker.call(req.params.id);
    res.json({ order: {}, user: user.data });
  } catch (err) {
    if (err.message.includes('OPEN')) {
      // Fallback: return partial data, serve from cache, or degrade gracefully
      res.json({ order: {}, user: null, degraded: true });
    } else {
      res.status(500).json({ error: err.message });
    }
  }
});
```

---

### 4.4 Bulkhead

**Concept:** Isolate failures. A ship's hull is divided into watertight compartments (bulkheads). If one floods, the others don't.

**In microservices:** Allocate separate thread/connection pools for different downstream services. If user-service exhausts its pool, order-service and payment-service still have their own pools.

```javascript
// Bulkhead via separate Axios instances with different concurrency limits
const userServiceClient = axios.create({
  baseURL: 'http://user-service',
  timeout: 3000,
  // Use a connection pool with max 10 concurrent connections to user-service
});

const paymentServiceClient = axios.create({
  baseURL: 'http://payment-service',
  timeout: 5000,
  // Max 5 concurrent connections to payment-service
});

// Even if user-service is slow and all 10 connections are waiting,
// payment-service connections are unaffected
```

---

### 4.5 Fallback and Degraded Mode

When downstream calls fail, return cached/default data rather than erroring completely.

```javascript
async function getUserWithFallback(userId) {
  try {
    return await getUserBreaker.call(userId);
  } catch (err) {
    // Try cache first
    const cached = await redis.get(`user:${userId}`);
    if (cached) return JSON.parse(cached);

    // Return minimal default — don't crash the whole request
    return { id: userId, name: 'Unknown User', degraded: true };
  }
}
```

Netflix popularized this with their "stubbed" user experience — if recommendation service is down, show popular movies instead of crashing the homepage.

---

## 5. API GATEWAY PATTERN

An **API Gateway** is a single entry point for all client requests. It handles cross-cutting concerns so individual services don't have to.

```
Mobile App  ─────┐
Web App     ─────┤
3rd Party   ─────┤──▶  API Gateway  ──▶  user-service
                 │          │        ──▶  order-service
                 │          │        ──▶  payment-service
                 │          │        ──▶  notification-service
                 │
                 │  API Gateway responsibilities:
                 │    ├── Authentication / Authorization (JWT validation)
                 │    ├── Rate Limiting
                 │    ├── Request routing (path-based)
                 │    ├── SSL termination
                 │    ├── Request/Response transformation
                 │    ├── Response aggregation (Backend for Frontend pattern)
                 │    ├── Logging / Tracing injection (X-Request-ID)
                 │    └── Caching
```

**Implementations:**
- **Kong** — open-source, plugin-based, highly configurable
- **AWS API Gateway** — managed, tight ALB/Lambda integration
- **Nginx / Envoy** — manual config, maximum flexibility
- **Traefik** — auto-discovers services in Docker/Kubernetes

**The Backend for Frontend (BFF) pattern:**  
Mobile apps often need different data shapes than web apps. Instead of one fat API gateway, create dedicated gateways per client type:

```
Mobile App ──▶ Mobile BFF ──▶ (aggregates calls to user + product + cart service)
Web App    ──▶ Web BFF    ──▶ (different response shapes, different fields)
```

---

## 6. SERVICE MESH

A service mesh handles networking concerns (mTLS, tracing, retries, circuit breaking) at the infrastructure level — **without changing application code**.

```
Without service mesh:
  order-service code: calls user-service + implements retry + circuit breaker + logs

With service mesh (e.g., Istio, Linkerd):
  order-service code: just calls user-service
  Sidecar proxy (Envoy): handles retry, circuit breaker, mTLS, traces — transparently

Every pod gets a sidecar:
  ┌─────────────────────────────────────┐
  │  Pod                                │
  │  ┌─────────────┐  ┌─────────────┐  │
  │  │  App (Node) │  │  Envoy      │  │
  │  │             │──│  (sidecar)  │  │
  │  └─────────────┘  └─────────────┘  │
  └─────────────────────────────────────┘
           ↑ all traffic flows through Envoy
```

**What the service mesh provides:**
- **Mutual TLS (mTLS)** — every service-to-service call is encrypted and authenticated automatically
- **Observability** — automatic distributed traces (Jaeger/Zipkin) for every call
- **Traffic control** — canary deployments, A/B testing, traffic shifting between versions
- **Retries/Timeouts/Circuit Breakers** — in the proxy, not in your code
- **Policy enforcement** — service A is not allowed to call service B (enforced at network level)

**Trade-off:** Complexity. A service mesh is powerful but adds significant operational overhead. Use only if you have 20+ services and a dedicated platform team.

---

## 7. DISTRIBUTED TRACING

When a request traverses 5 services, where did the 800ms go?

```
Browser
   │
   ▼ (10ms)
API Gateway
   │
   ▼ (200ms)
order-service
   │
   ├── (500ms) ──▶ user-service
   │                    │── (400ms) ── DB query  ← THIS is the bottleneck
   └── (50ms)  ──▶ inventory-service
```

**How distributed tracing works:**

1. A **Trace ID** is generated at the entry point (API Gateway)
2. Every service-to-service call propagates the Trace ID in a header (`traceparent` in W3C format / `X-B3-TraceId` in Zipkin)
3. Each service creates a **Span** (start time, end time, operation name) and reports it
4. The tracing backend (Jaeger/Zipkin) assembles spans into a complete trace

```javascript
// Express middleware: inject/propagate trace context
const { context, propagation, trace } = require('@opentelemetry/api');

app.use((req, res, next) => {
  // Extract incoming trace context (from API gateway or upstream service)
  const extractedContext = propagation.extract(context.active(), req.headers);
  
  // Create a span for this service's work
  const tracer = trace.getTracer('order-service');
  const span = tracer.startSpan('handle request', undefined, extractedContext);

  // Store span in request for use downstream
  req.span = span;

  // Inject trace context into outbound calls
  req.traceHeaders = {};
  propagation.inject(trace.setSpan(context.active(), span), req.traceHeaders);

  res.on('finish', () => {
    span.setAttribute('http.status_code', res.statusCode);
    span.end();
  });

  next();
});

// When calling another service, propagate headers
async function callUserService(userId, traceHeaders) {
  return axios.get(`http://user-service/users/${userId}`, {
    headers: traceHeaders  // propagates trace context
  });
}
```

**Key vocabulary:**
- **Trace** — represents one end-to-end request across all services
- **Span** — represents one operation within a service (DB query, HTTP call, etc.)
- **Context Propagation** — passing trace IDs in headers between services
- Tools: **Jaeger**, **Zipkin**, **AWS X-Ray**, **Datadog APM**, **OpenTelemetry** (the standard)

---

## 8. MUTUAL TLS (mTLS) — SERVICE AUTHENTICATION

In a microservice environment, how does user-service know that the caller claiming to be order-service actually IS order-service?

**Regular TLS:** Client verifies server identity (server cert). Server trusts all clients.
**mTLS:** Both parties present certificates. Server verifies client identity too.

```
order-service                  user-service
     │                              │
     │── "I am order-service"       │
     │── presents client cert ─────▶│
     │                              │── verifies cert against CA
     │◀─ "I am user-service" ───────│
     │◀─ presents server cert ──────│
     │── verifies server cert       │
     │                              │
     │◀──── encrypted channel ─────▶│  (mutual authentication established)
```

In Kubernetes + Istio, this happens automatically in the Envoy sidecar — no application code changes needed.

---

## 9. 🔑 KEY NOTES / MEMORY ANCHORS

- **Always set timeouts on all outbound HTTP calls.** No timeout = one slow service can hang your entire application.
- **Retry only 5xx and network errors, never 4xx.** A 404 won't fix itself on retry.
- **Add jitter to retries** — without it, all clients retry simultaneously = retry storm = makes the problem worse.
- **Circuit breaker prevents cascading failure** — CLOSED → OPEN on threshold → HALF_OPEN after cooldown. Fail fast instead of hanging.
- **gRPC for internal service calls** — 5-10× smaller payloads (binary vs JSON), HTTP/2 multiplexing, strong type safety from .proto files.
- **Service mesh (Istio/Linkerd) moves reliability concerns out of app code** — but adds significant operational complexity. Not for small teams.
- **Distributed tracing requires Trace ID propagation** — inject at entry point, propagate in every outbound header. Without this, traces are broken.
- **BFF pattern** — one API gateway per client type (mobile/web) rather than one fat gateway for all. Lets each client get exactly the data it needs.
- **Message queues for async workflows** — fire-and-forget decouples producer from consumer. Covered in SD-10.
- **Service discovery in Kubernetes is trivial** — DNS auto-resolution via `service-name.namespace.svc.cluster.local`.

---

## 10. WHAT'S CHALLENGING

1. **Distributed transactions** — in a monolith, wrapping an operation in a database transaction is trivial. In microservices, you can't do a JOIN across two services' databases. You must use the Saga pattern (sequence of local transactions with compensating rollbacks) or two-phase commit.

2. **Data consistency** — each service owns its data. When order-service needs user data, it either calls user-service (network failure risk) or maintains a local cache of user data (eventual consistency, may be stale).

3. **Testing** — integration testing microservices requires spinning up multiple services. Consumer-driven contract testing (Pact) solves this by letting services define contracts that can be validated independently.

4. **Debugging** — an error in service E could be caused by bad input from service A → B → C → D → E. Without distributed tracing, this is essentially impossible to debug.

5. **The latency budget** — each network hop adds latency. A request through 5 services adds 5 × round-trip-time + 5 × processing-time. Deep service chains can have 500ms+ latency from network alone.

6. **Versioning** — when you change a service's API, you must not break its consumers. Versioning strategies: URL versioning (`/v2/users`), header versioning, backward-compatible schema evolution.

7. **Service proliferation** — teams keep creating new microservices, and you end up with 200 services, half of which only one person understands. Governance is essential.

---

## 11. USE CASES (Real Companies)

| Company | Approach |
|---|---|
| **Netflix** | 700+ microservices. Uses Eureka for service discovery, Hystrix for circuit breaking, Zuul as API gateway. Pioneered many resilience patterns. |
| **Uber** | gRPC for all internal communication between 2,000+ microservices. Uses Envoy/Jaeger for traces. Kafka for async events. |
| **Lyft** | Invented Envoy (now CNCF). Uses it as sidecar for all service-to-service communication. Pioneered the service mesh concept. |
| **LinkedIn** | Created Kafka. Uses Rest.li (REST framework) for internal APIs. Pinot for real-time analytics. |
| **Twitter/X** | gRPC internally, Finagle (their Scala RPC library) for legacy services. Uses Zipkin (which they open-sourced) for tracing. |
| **Amazon** | The origin of microservices at scale. Internal "two-pizza team" rule = one team per service. AWS is the product of decomposing Amazon into external services. |

---

## 12. BEST PRACTICES

1. **Set timeouts on every outbound call** — and cascade them: outer timeout > inner timeout.

2. **Implement circuit breakers for critical dependencies** — anything that, if slow, could cascade to your service failing.

3. **Use retries with exponential backoff + jitter** — for 5xx and network errors only.

4. **Adopt distributed tracing from day one** — it's nearly impossible to retrofit. Use OpenTelemetry (vendor-neutral standard).

5. **Design for failure** — assume every service call can fail. What's the degraded behavior? Cache? Default? Partial response?

6. **Own your data** — each service owns its own database. Never share a database between two services. This is the hardest part of microservices.

7. **Use async messaging for workflows that don't need immediate response** — email sending, analytics events, notifications.

8. **Prefer gRPC for service-to-service** — REST for public APIs, gRPC for internal calls (performance + type safety).

9. **Avoid distributed transactions** — if you need ACID across services, reconsider your service boundaries. Sagas work but are complex.

10. **Contract testing (Pact)** — verify service contracts without running the entire fleet. Catch breaking changes before they reach production.

---

## 13. HANDS-ON EXERCISES

### Exercise 1 — Build a Circuit Breaker and Watch It Trip

```javascript
// circuit-breaker-demo.js
// node circuit-breaker-demo.js

const http = require('http');

// Mock upstream service — fails 80% of the time
let requestCount = 0;
const mockUpstream = http.createServer((req, res) => {
  requestCount++;
  if (requestCount % 5 !== 0) {
    res.writeHead(500);
    res.end('Service Error');
  } else {
    res.writeHead(200);
    res.end(JSON.stringify({ user: 'Alice', id: '42' }));
  }
}).listen(9999);

// Circuit Breaker (from §4.3)
class CircuitBreaker {
  constructor(fn, { failureThreshold = 3, cooldownMs = 5000 } = {}) {
    this.fn = fn;
    this.failureThreshold = failureThreshold;
    this.cooldownMs = cooldownMs;
    this.failures = 0;
    this.state = 'CLOSED';
    this.openedAt = null;
  }

  async call(...args) {
    if (this.state === 'OPEN') {
      if (Date.now() - this.openedAt >= this.cooldownMs) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit OPEN — fast fail');
      }
    }
    try {
      const result = await this.fn(...args);
      this.failures = 0;
      if (this.state === 'HALF_OPEN') { this.state = 'CLOSED'; console.log('Circuit CLOSED'); }
      return result;
    } catch (err) {
      this.failures++;
      if (this.failures >= this.failureThreshold || this.state === 'HALF_OPEN') {
        this.state = 'OPEN'; this.openedAt = Date.now();
        console.log(`Circuit OPEN (${this.failures} failures)`);
      }
      throw err;
    }
  }
}

function callUpstream() {
  return new Promise((resolve, reject) => {
    http.get('http://localhost:9999/user', (res) => {
      if (res.statusCode !== 200) return reject(new Error(`HTTP ${res.statusCode}`));
      let data = '';
      res.on('data', d => data += d);
      res.on('end', () => resolve(JSON.parse(data)));
    }).on('error', reject);
  });
}

const breaker = new CircuitBreaker(callUpstream, { failureThreshold: 3, cooldownMs: 3000 });

async function run() {
  for (let i = 1; i <= 20; i++) {
    await new Promise(r => setTimeout(r, 300));
    try {
      const result = await breaker.call();
      console.log(`[${i}] ✅ Success: ${JSON.stringify(result)} | State: ${breaker.state}`);
    } catch (err) {
      console.log(`[${i}] ❌ Error: ${err.message} | State: ${breaker.state}`);
    }
  }
  mockUpstream.close();
}

run();
```

---

### Exercise 2 — Retry with Exponential Backoff

```javascript
// retry-demo.js
let attempt = 0;

async function unreliableService() {
  attempt++;
  // Simulates a service that fails the first 4 times, then succeeds
  if (attempt < 4) throw new Error(`Service unavailable (attempt ${attempt})`);
  return { data: 'success', attempts: attempt };
}

async function withRetry(fn, maxRetries = 5, baseMs = 100) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === maxRetries - 1) throw err;
      const delay = baseMs * Math.pow(2, i) + Math.random() * 50;
      console.log(`  Attempt ${i + 1} failed: ${err.message}. Retry in ${delay.toFixed(0)}ms`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

console.log('Calling unreliable service with retry...');
withRetry(unreliableService).then(r => {
  console.log('Final result:', r);
});
```

---

### Exercise 3 — Simple Service Discovery with Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  user-service:
    image: node:20-alpine
    working_dir: /app
    command: node -e "
      require('http').createServer((req, res) => {
        res.writeHead(200, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({id: '42', name: 'Alice', service: 'user-service'}));
      }).listen(3000, () => console.log('user-service on :3000'));
    "
    networks: [backend]

  order-service:
    image: node:20-alpine
    working_dir: /app
    command: node -e "
      const http = require('http');
      require('http').createServer(async (req, res) => {
        // Service discovery: Docker DNS resolves 'user-service' by name
        const user = await new Promise((resolve, reject) => {
          http.get('http://user-service:3000/users/42', r => {
            let d = ''; r.on('data', c => d += c); r.on('end', () => resolve(JSON.parse(d)));
          }).on('error', reject);
        });
        res.writeHead(200, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({orderId: '101', user}));
      }).listen(3000, () => console.log('order-service on :3000'));
    "
    ports: ['3001:3000']
    networks: [backend]
    depends_on: [user-service]

networks:
  backend:
```

```bash
docker compose up -d
curl http://localhost:3001/orders
# Response: {"orderId":"101","user":{"id":"42","name":"Alice","service":"user-service"}}
# order-service found user-service by hostname — Docker DNS handled it
```

---

## 14. PROS & CONS

| Microservice Networking | Pros | Cons |
|---|---|---|
| REST HTTP | Universal, simple, readable | Verbose JSON, no type enforcement between services |
| gRPC | Fast, typed, streaming support | Learning curve (protobuf), limited browser support |
| Message Queue | Decoupling, backpressure, resilience | Eventual consistency, harder to trace, DLQ management |
| Service Mesh | Automatic mTLS, traces, retries — no code changes | High operational complexity, significant overhead |
| API Gateway | Single entry point, centralized auth/rate-limit | Another component to manage, potential bottleneck |

---

## 15. INTERVIEW CHEAT SHEET

**Q: How do services find each other in microservices?**  
A: Service discovery. Options: (1) Client-side — services query a registry (Consul/Eureka) and balance themselves. (2) Server-side — services call a stable DNS name; a load balancer queries the registry. (3) DNS-based (Kubernetes) — every service gets a DNS name automatically, kube-proxy routes to healthy pods.

**Q: What is a circuit breaker and why is it important?**  
A: A circuit breaker monitors calls to a downstream service. After N consecutive failures, it "opens" — subsequent calls fail immediately without actually calling the service (fast fail). After a cooldown, it allows one probe request (HALF_OPEN). This prevents cascading failures where one slow service takes down its callers.

**Q: REST vs gRPC — when do you choose each?**  
A: REST for public-facing APIs (universally supported, easy to consume). gRPC for internal microservice communication (5-10× faster due to binary protobuf over HTTP/2, enforced types, streaming support).

**Q: How do you trace a slow request across 5 microservices?**  
A: Distributed tracing. Inject a Trace ID at the entry point. Every service propagates it in outbound headers and creates a Span (start/end time, service name). A tracing backend (Jaeger/Zipkin/X-Ray) assembles spans into a full trace showing the exact latency contribution of each service.

**Q: What is the Saga pattern?**  
A: A way to manage distributed transactions without a 2-phase commit. You break the operation into a sequence of local transactions (each owned by one service). If any step fails, compensating transactions roll back previous steps. Two flavors: Choreography (services react to each other's events) and Orchestration (a central coordinator manages the sequence).

---

## 16. REFERENCES

### Official Documentation
- [OpenTelemetry — distributed tracing standard](https://opentelemetry.io/)
- [gRPC documentation](https://grpc.io/docs/)
- [Envoy Proxy](https://www.envoyproxy.io/)
- [Istio service mesh](https://istio.io/latest/docs/)
- [AWS X-Ray](https://docs.aws.amazon.com/xray/)

### Papers
- 📄 **Kafka: a Distributed Messaging System for Log Processing** — LinkedIn, 2011
- 📄 **Dynamo: Amazon's Highly Available Key-Value Store** — Amazon, 2007 (foundational for understanding service decoupling)

### Books
- 📘 **Building Microservices** — Sam Newman — the definitive book. Chapters on inter-service communication, service discovery, resilience are essential.
- 📗 **Microservices Patterns** — Chris Richardson — Saga, CQRS, API Gateway, BFF patterns in depth.
- 📙 **Release It!** — Michael Nygard — where Timeout, Retry, Circuit Breaker patterns were first systematically described.

### Real Projects
| Project | Purpose |
|---|---|
| [Envoy Proxy](https://github.com/envoyproxy/envoy) | L7 proxy used in service meshes (Istio, AWS App Mesh) |
| [Jaeger](https://github.com/jaegertracing/jaeger) | Open-source distributed tracing (CNCF) |
| [Hystrix](https://github.com/Netflix/Hystrix) | Netflix's original circuit breaker library (now maintenance mode) |
| [Resilience4j](https://github.com/resilience4j/resilience4j) | Modern Java circuit breaker / retry library |
| [opossum](https://github.com/nodeshift/opossum) | Circuit breaker for Node.js |
| [Pact](https://github.com/pact-foundation/pact-js) | Consumer-driven contract testing for microservices |

---

*← [SD-07: Docker For Backend Engineers](sd-07-docker-for-backend-engineers.md) | [SD-09: Redis](sd-09-redis.md) →*
