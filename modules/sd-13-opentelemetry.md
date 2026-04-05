# SD-13: Tracing & Instrumentation — OpenTelemetry

> **Track:** System Design · **Module:** 13 of 18  
> **Navigation:** ← [SD-12: Mapping System Design with AWS & Docker](sd-12-mapping-system-design.md) | [SD-14: Database Scaling & Monitoring](sd-14-database-scaling.md) →

---

## 1. WHY OBSERVABILITY EXISTS

**The distributed systems debugging problem:**

In a monolith, when a request fails you check one log file. In microservices:
```
User sees: "Order failed"
Reality: 
  API Gateway → Order Service → Inventory Service → Payment Service
                                      ↓ 
                               Redis timeout during lock acquisition
                               but Order Service swallowed the error
                               and returned HTTP 200 with empty body
                               and Inventory Service retried 3 times
                               causing Payment Service to double-charge
```

Without observability, debugging this takes days. With it, you trace the exact request path in seconds.

**The three pillars of observability:**

| Pillar | What it answers | Tool |
|---|---|---|
| **Logs** | What happened? (events, errors, state) | Winston, Pino, CloudWatch Logs |
| **Metrics** | How healthy? (counts, rates, percentiles) | Prometheus, CloudWatch Metrics |
| **Traces** | Where did time go? (request flow across services) | Jaeger, Zipkin, AWS X-Ray |

**OpenTelemetry's role:**  
A vendor-neutral **standard** for collecting all three. Write instrumentation once using the OpenTelemetry SDK. Export to Jaeger, Zipkin, Datadog, Honeycomb, AWS X-Ray — swappable without code changes.

**Mental model:**  
OpenTelemetry is the USB standard. Your services plug in once. The backend (Jaeger, Datadog, etc.) is the device you plug into — interchangeable.

---

## 2. HOW DISTRIBUTED TRACING WORKS

### Core Concepts

```
Trace: the complete journey of ONE request through ALL services
  │
  ├── Span A: API Gateway (root span)           [0ms ─────────────── 120ms]
  │   ├── Span B: Order Service                 [5ms ──────── 110ms]
  │   │   ├── Span C: Inventory Service         [10ms ─── 40ms]
  │   │   │   └── Span D: Redis GET             [12ms ─ 13ms]   ← 1ms
  │   │   └── Span E: Payment Service           [45ms ──── 105ms]
  │   │       └── Span F: Stripe API            [50ms ── 100ms]  ← 50ms (external)
  │   └── Span G: Write to DB                   [8ms ─ 9ms]     ← 1ms
```

**Trace ID:** A single 128-bit ID assigned at the entry point, propagated to every downstream service via HTTP headers. All spans share the same trace ID → they link together in the UI.

**Span:** One unit of work. Has:
- `traceId` — which trace it belongs to
- `spanId` — unique ID of this span
- `parentSpanId` — which span triggered this one (nil for root)
- `name` — e.g., "HTTP GET /users/:id" or "PostgreSQL SELECT"
- `startTime`, `endTime`
- `attributes` — key-value metadata (http.method, db.statement, user.id)
- `status` — OK or ERROR
- `events` — timestamped annotations mid-span (e.g., "cache miss")

**Context Propagation:**  
How trace IDs move between services. Standard headers (W3C TraceContext):
```
traceparent: 00-{traceId}-{spanId}-{flags}
# Example:
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

---

## 3. OPENTELEMETRY CONCEPTS

```
SDK                     Exporter           Backend
┌──────────────────┐    ┌──────────────┐   ┌─────────────────┐
│ Tracer Provider  │    │ OTLP/gRPC    │→  │ Jaeger (local)  │
│ Meter Provider   │───→│ OTLP/HTTP    │   │ AWS X-Ray (prod)│
│ Logger Provider  │    │ Jaeger       │   │ Datadog         │
└──────────────────┘    │ Zipkin       │   │ Honeycomb       │
        ↑               └──────────────┘   └─────────────────┘
   Your app code
   (auto-instrumentation
   + manual spans)
```

### Key Packages (Node.js)

```bash
npm install \
  @opentelemetry/sdk-node \               # core SDK
  @opentelemetry/auto-instrumentations-node \ # auto-instrument express, pg, redis, etc.
  @opentelemetry/exporter-trace-otlp-grpc \   # send traces to OTLP collector
  @opentelemetry/sdk-trace-node \
  @opentelemetry/api                           # API for manual spans
```

---

## 4. SETUP — FULL WORKING IMPLEMENTATION

### 4.1 Tracing Initializer (must load BEFORE anything else)

```javascript
// tracing.js — import this as NODE's FIRST module
// package.json: "start": "node --require ./tracing.js server.js"
// OR: node -r ./tracing.js server.js

const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { Resource } = require('@opentelemetry/resources');
const { SemanticResourceAttributes } = require('@opentelemetry/semantic-conventions');

const sdk = new NodeSDK({
  resource: new Resource({
    [SemanticResourceAttributes.SERVICE_NAME]: process.env.SERVICE_NAME || 'my-service',
    [SemanticResourceAttributes.SERVICE_VERSION]: process.env.npm_package_version || '1.0.0',
    [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: process.env.NODE_ENV || 'development',
  }),

  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://otel-collector:4317',
  }),

  instrumentations: [
    getNodeAutoInstrumentations({
      // Auto-instruments: HTTP, Express, PostgreSQL, Redis, MongoDB, gRPC, etc.
      '@opentelemetry/instrumentation-http': {
        requestHook: (span, request) => {
          span.setAttribute('http.request.header.x-user-id',
            request.headers['x-user-id'] || '');
        },
      },
      '@opentelemetry/instrumentation-express': { enabled: true },
      '@opentelemetry/instrumentation-pg': { enabled: true },
      '@opentelemetry/instrumentation-redis': { enabled: true },
      '@opentelemetry/instrumentation-fs': { enabled: false }, // too noisy
    }),
  ],
});

sdk.start();

// Graceful shutdown: flush remaining spans before process exits
process.on('SIGTERM', () => {
  sdk.shutdown()
    .then(() => console.log('Tracing shut down'))
    .catch(console.error)
    .finally(() => process.exit(0));
});

console.log('OpenTelemetry tracing initialized');
```

### 4.2 Manual Spans for Business Logic

```javascript
// server.js (loaded AFTER tracing.js)
const express = require('express');
const { trace, SpanStatusCode, context, propagation } = require('@opentelemetry/api');

const app = express();
const tracer = trace.getTracer('order-service', '1.0.0');

app.post('/orders', async (req, res) => {
  // Express auto-instrumentation creates the parent span automatically
  // The current span is already active — we can get it:
  const currentSpan = trace.getActiveSpan();
  if (currentSpan) {
    currentSpan.setAttribute('order.customer_id', req.body.customerId);
    currentSpan.setAttribute('order.item_count', req.body.items.length);
  }

  // Create a child span for business logic
  const order = await tracer.startActiveSpan('process-order', async (span) => {
    try {
      span.setAttribute('order.total', req.body.total);
      
      // Nested child span for inventory check
      const inventoryOk = await tracer.startActiveSpan('check-inventory', async (invSpan) => {
        invSpan.setAttribute('inventory.item_ids', JSON.stringify(req.body.items.map(i => i.id)));
        const result = await checkInventory(req.body.items);
        invSpan.setAttribute('inventory.available', result.available);
        invSpan.end();
        return result.available;
      });

      if (!inventoryOk) {
        span.setStatus({ code: SpanStatusCode.ERROR, message: 'Inventory unavailable' });
        span.end();
        return res.status(409).json({ error: 'Items out of stock' });
      }

      // Add a span event (annotation) at a specific moment
      span.addEvent('inventory-confirmed', { timestamp: performance.now() });

      const orderId = await createOrder(req.body);
      span.setAttribute('order.id', orderId);
      span.setStatus({ code: SpanStatusCode.OK });
      span.end();
      return orderId;

    } catch (err) {
      span.recordException(err);    // captures stack trace as span event
      span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      span.end();
      throw err;
    }
  });

  res.status(201).json({ orderId: order });
});
```

### 4.3 Context Propagation (Cross-Service)

```javascript
// When calling downstream services, propagate trace context via headers

const { context, propagation } = require('@opentelemetry/api');
const axios = require('axios');  // auto-instrumented → propagates automatically

// ✅ axios is auto-instrumented — context propagates automatically
// The instrumentation adds 'traceparent' header to every outgoing request

// Manual propagation (if using fetch or raw http):
async function callDownstreamService(url, data) {
  const headers = {};
  propagation.inject(context.active(), headers); // injects traceparent + tracestate
  
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', ...headers },
    body: JSON.stringify(data),
  });
  
  return response.json();
}

// Downstream service: extract context from incoming request
// (Express auto-instrumentation does this automatically)
// Manual approach:
app.use((req, res, next) => {
  const parentContext = propagation.extract(context.active(), req.headers);
  context.with(parentContext, next); // run subsequent handlers within that context
});
```

---

## 5. MYSQL & REDIS INSTRUMENTATION

Auto-instrumentation captures these automatically when you use `getNodeAutoInstrumentations()`. What gets captured:

**PostgreSQL spans:**
```
pg: SELECT
  db.system = postgresql
  db.name = mydb
  db.statement = SELECT * FROM users WHERE id = $1
  db.operation = SELECT
  db.sql.table = users
  net.peer.name = postgres
  net.peer.port = 5432
  duration = 3ms
```

**Redis spans:**
```
redis: GET
  db.system = redis
  db.statement = GET user:42
  db.operation = GET
  net.peer.name = redis
  net.peer.port = 6379
  duration = 0.5ms
```

**HTTP outgoing spans:**
```
HTTP POST
  http.method = POST
  http.url = http://payment-service:3001/charge
  http.status_code = 200
  http.flavor = 1.1
  duration = 48ms
```

---

## 6. OTEL COLLECTOR + JAEGER — LOCAL DOCKER SETUP

```yaml
# docker-compose.observability.yml
version: '3.9'

services:
  # ── OpenTelemetry Collector ────────────────────────────────────
  # Acts as a proxy: receives spans from apps, batches, forwards to backends
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    ports:
      - "4317:4317"   # OTLP gRPC (apps send spans here)
      - "4318:4318"   # OTLP HTTP
      - "8888:8888"   # metrics about the collector itself
    volumes:
      - ./otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml
    depends_on:
      - jaeger
    networks:
      - observability

  # ── Jaeger (traces UI) ─────────────────────────────────────────
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"   # Jaeger UI
      - "14250:14250"   # gRPC for collector → Jaeger
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
    networks:
      - observability

networks:
  observability:
    driver: bridge
```

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:           # batch spans before sending (improves throughput)
    timeout: 1s
    send_batch_size: 1024
  
  memory_limiter:  # prevent OOM
    check_interval: 1s
    limit_mib: 400
    spike_limit_mib: 128

exporters:
  jaeger:
    endpoint: jaeger:14250
    tls:
      insecure: true
  
  logging:         # also log to stdout for debugging
    loglevel: debug

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [jaeger, logging]
```

**Start observability stack:**
```bash
docker-compose -f docker-compose.observability.yml up -d

# Start your service with tracing
SERVICE_NAME=order-service OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317 \
  node -r ./tracing.js server.js

# View traces: http://localhost:16686
```

---

## 7. TRACING MULTIPLE SERVICES — END-TO-END DEMO

```javascript
// service-a.js (Order Service — receives HTTP, calls B)
const express = require('express');
const axios = require('axios');  // auto-instrumented
const { trace } = require('@opentelemetry/api');
const app = express();
const tracer = trace.getTracer('order-service');

app.post('/orders', async (req, res) => {
  // axios automatically propagates traceparent header
  const inventory = await axios.post('http://localhost:3002/reserve', {
    items: req.body.items
  });

  res.json({ orderId: '123', inventoryReserved: inventory.data.reserved });
});
app.listen(3001);
```

```javascript
// service-b.js (Inventory Service — receives from A, queries Redis)
const express = require('express');
const redis = require('redis');
const app = express();

const client = redis.createClient({ url: 'redis://localhost:6379' });
client.connect();

app.post('/reserve', async (req, res) => {
  // Redis call automatically creates a child span linked to A's trace
  const stock = await client.get(`stock:${req.body.items[0]}`);
  res.json({ reserved: parseInt(stock || '0') > 0 });
});
app.listen(3002);
```

**What you see in Jaeger:**
```
Trace: POST /orders  (total: 55ms)
├── HTTP POST /orders          [0ms ───────── 55ms]  service: order-service
│   ├── HTTP POST /reserve     [5ms ──── 50ms]       service: order-service (outgoing)
│   │   ├── HTTP POST /reserve [5ms ──── 50ms]       service: inventory-service (incoming)
│   │   │   └── redis: GET     [6ms ─── 7ms]         service: inventory-service
```

The trace spans ALL services — one Trace ID links them. Clicking into any span shows attributes, DB statements, HTTP status codes.

---

## 8. AWS X-RAY (PRODUCTION ON AWS)

For ECS/Lambda deployments, X-Ray is the native AWS tracing backend. You can use OpenTelemetry → OTLP Collector → X-Ray exporter to keep your code vendor-neutral.

```javascript
// Add X-Ray exporter to collector config:
exporters:
  awsxray:
    region: us-east-1
  jaeger:            # keep local for dev
    endpoint: jaeger:14250

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [awsxray, jaeger]  # send to both
```

**X-Ray Service Map:**  
AWS Console → X-Ray → Service Map shows a visual graph of all services, response times, error rates, and request volumes — automatically from OpenTelemetry trace data.

---

## 9. 🔑 KEY NOTES / MEMORY ANCHORS

- **One Trace ID = one user request across all services** — this is the key insight. Every hop adds a child span under the same trace ID.
- **W3C `traceparent` header is the context carrier** — format: `00-{traceId}-{spanId}-{flags}`. Auto-instrumentation injects this on outgoing HTTP calls.
- **Auto-instrumentation instruments Express, pg, Redis, HTTP without code changes** — just load `tracing.js` first with `--require`. You get DB statement tracing for free.
- **Always call `span.end()`** — spans don't auto-end. Use try/catch/finally or the `startActiveSpan` callback pattern to guarantee this.
- **`span.recordException(err)` captures stack traces** — adds the exception as a span event with full stack trace visible in Jaeger.
- **OTEL Collector is a deployment best practice** — apps export to a local Collector (sidecar or daemonset), Collector fans out to multiple backends. Decouples your app from backend choices.
- **Sampling is necessary at scale** — don't trace 100% of traffic at high volume. Head-based sampling: sample at entry (e.g., 10%). Tail-based sampling: sample based on duration or error status (better but harder to implement).
- **Attributes are how you find traces** — add `user.id`, `order.id`, `tenant.id` as span attributes so you can search by them in Jaeger/Datadog.
- **Service name differentiates services in traces** — always set `SERVICE_NAME` env var. It's what appears in the Jaeger service dropdown.

---

## 10. WHAT'S CHALLENGING

1. **Trace context loss** — if you use `setTimeout`, `setImmediate`, worker threads, or message queues, the async context can be lost. OpenTelemetry uses Node.js `AsyncLocalStorage` to propagate context automatically through most async patterns, but custom concurrency patterns may lose context. Test by checking that spans have a parentSpanId.

2. **Sampling strategy** — at 10,000 RPS, storing all traces is expensive. Head-based sampling (sample X% at random) is simple but misses rare errors. Tail-based sampling (keep traces with errors or high latency) is more useful but requires buffering all spans until the trace is complete.

3. **High cardinality attributes** — don't add `user_id` as a span attribute if you have 100M users and query by it in a metrics backend (Prometheus can't handle high-cardinality labels). OK for tracing backends (Jaeger, Datadog) which are designed for it.

4. **Propagating context through message queues** — when a service publishes to RabbitMQ, the next consumer gets a new "root" trace with no parent. You must manually inject the trace context into message headers and extract it in the consumer.

5. **Instrumentation overhead** — OpenTelemetry adds ~1–5% CPU overhead in typical Node.js apps. For very latency-sensitive hot paths, you can disable instrumentation for specific libraries.

---

## 11. USE CASES (Real Companies)

| Company | How They Use Distributed Tracing |
|---|---|
| **Netflix** | Uses Zipkin to trace requests across 700+ microservices. The service dependency map is auto-generated from trace data. |
| **Uber** | Jaeger was created by Uber. Used to trace requests spanning dispatch, mapping, payment, surge pricing — correlate user-visible latency to internal service bottlenecks. |
| **Shopify** | Uses OpenTelemetry + Datadog. Every checkout trace spans the entire inventory-payment-shipping stack, enabling SLA enforcement per service. |
| **Cloudflare** | Uses distributed tracing to debug performance issues in their global network — traces show which PoP is slow. |

---

## 12. BEST PRACTICES

1. **Load `tracing.js` before all other code** — use `--require ./tracing.js` in your start command. This ensures auto-instrumentation patches all libraries before they're first imported.

2. **Set `SERVICE_NAME` per service** — every ECS task/pod should have a unique service name. This is what Jaeger uses to group spans.

3. **Add business-level attributes** — `order.id`, `user.id`, `tenant.id` on root spans. This is what makes traces searchable and useful for debugging customer-reported issues.

4. **Always record exceptions** — `span.recordException(err); span.setStatus({ code: SpanStatusCode.ERROR })`. Without this, errors are invisible in the trace.

5. **Use batch processor** — the batch processor in the Collector buffers spans and sends them in bulk. Far more efficient than sending each span individually.

6. **Use a Collector sidecar in production** — don't export directly from app to Jaeger/Datadog. Use a local Collector that handles batching, buffering during backend downtime, and backend switching.

7. **Propagate context through queues** — when publishing to RabbitMQ or SQS, inject trace headers into the message properties. Extract in the consumer.

8. **Sample, don't trace everything** — use a 10% head-based sampler for baseline visibility, plus tail-based sampling rules to keep traces with errors or >95th-percentile latency.

---

## 13. HANDS-ON EXERCISES

### Exercise 1 — Instrument an Express + PostgreSQL Service

```bash
mkdir otel-demo && cd otel-demo
npm init -y
npm install express pg @opentelemetry/sdk-node @opentelemetry/auto-instrumentations-node \
  @opentelemetry/exporter-trace-otlp-grpc @opentelemetry/api \
  @opentelemetry/resources @opentelemetry/semantic-conventions
```

```javascript
// tracing.js — (see §4.1 above)

// app.js
const express = require('express');
const { Pool } = require('pg');
const { trace, SpanStatusCode } = require('@opentelemetry/api');

const app = express();
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const tracer = trace.getTracer('demo-service');

app.get('/users/:id', async (req, res) => {
  const span = trace.getActiveSpan();
  span?.setAttribute('user.id', req.params.id);

  const result = await pool.query('SELECT id, name FROM users WHERE id = $1', [req.params.id]);
  
  if (result.rows.length === 0) {
    span?.setStatus({ code: SpanStatusCode.ERROR, message: 'User not found' });
    return res.status(404).json({ error: 'Not found' });
  }
  
  res.json(result.rows[0]);
});

app.listen(3000, () => console.log('App on :3000'));
```

```bash
# Start Jaeger locally
docker run -d -p 16686:16686 -p 4317:4317 --name jaeger \
  -e COLLECTOR_OTLP_ENABLED=true \
  jaegertracing/all-in-one:latest

# Run the app
SERVICE_NAME=demo-service \
  OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317 \
  node -r ./tracing.js app.js

# Make a request
curl http://localhost:3000/users/1

# View trace: http://localhost:16686
# Select service "demo-service", click "Find Traces"
# Drill into the trace — see Express span → PostgreSQL span with SQL statement
```

---

### Exercise 2 — Manual Spans + Error Recording

```javascript
// business-logic.js
const { trace, SpanStatusCode } = require('@opentelemetry/api');
const tracer = trace.getTracer('checkout-service');

async function processCheckout(cart) {
  return tracer.startActiveSpan('checkout', async (checkoutSpan) => {
    checkoutSpan.setAttribute('cart.item_count', cart.items.length);
    checkoutSpan.setAttribute('cart.total', cart.total);
    
    try {
      // Child span: validate
      await tracer.startActiveSpan('validate-cart', async (s) => {
        if (cart.items.length === 0) throw new Error('Cart is empty');
        s.end();
      });
      
      // Child span: charge
      await tracer.startActiveSpan('charge-payment', async (s) => {
        s.setAttribute('payment.method', cart.paymentMethod);
        await new Promise(r => setTimeout(r, 50)); // simulate payment call
        s.addEvent('payment-authorized');
        s.end();
      });
      
      checkoutSpan.setStatus({ code: SpanStatusCode.OK });
      checkoutSpan.end();
      return { success: true, orderId: '789' };
      
    } catch (err) {
      checkoutSpan.recordException(err);
      checkoutSpan.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      checkoutSpan.end();
      throw err;
    }
  });
}
```

---

## 14. PROS & CONS

| Pros | Cons |
|---|---|
| Vendor-neutral (swap Jaeger → Datadog without code changes) | Initial setup overhead (tracing.js, collector config) |
| Auto-instrumentations cover most libraries for free | Context loss in custom async patterns |
| Latency attribution: instantly see which service is slow | High trace volume needs sampling strategy |
| Full stack trace on errors via `recordException` | Adds ~1–5% CPU overhead |
| Connects metrics, logs, traces in one pipeline (OTel SDK) | Steep learning curve for full OTLP/Collector/backend setup |

---

## 15. INTERVIEW CHEAT SHEET

**Q: What is distributed tracing and why do you need it in microservices?**  
A: Distributed tracing tracks a single user request as it flows through multiple services. Each service adds a "span" (timed unit of work) to the shared trace. All spans share a Trace ID propagated via HTTP headers. This lets you see the full call graph, attribute latency to specific services, and find errors. Without it, debugging why "Order failed" takes days in a system with 10+ services.

**Q: What is OpenTelemetry?**  
A: A vendor-neutral, open-source observability framework. You instrument your code once with the OTel SDK. A Collector receives the telemetry and routes it to any backend (Jaeger, Datadog, Honeycomb, AWS X-Ray) without changing your application code. It covers traces, metrics, and logs.

**Q: What is context propagation and how does it work?**  
A: Context propagation passes the Trace ID and Span ID between services so spans can be linked. The W3C `traceparent` header carries the current trace context. When Service A calls Service B via HTTP, A's instrumentation injects the `traceparent` header. B's instrumentation extracts it and creates a child span with A's span as parent — linking them in the same trace.

**Q: What is sampling and why is it necessary?**  
A: At high traffic volumes (10k+ RPS), storing 100% of traces is cost-prohibitive. Sampling retains a subset of traces. Head-based sampling: decide at the entry point (e.g., keep 10% of all requests). Tail-based sampling: buffer all spans and decide after the trace completes — keep traces with errors or high latency, discard normal fast ones. Better signal-to-noise ratio.

---

## 16. REFERENCES

### Official Documentation
- [OpenTelemetry JavaScript](https://opentelemetry.io/docs/languages/js/)
- [OTel Auto-Instrumentation for Node.js](https://opentelemetry.io/docs/zero-code/js/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)
- [W3C TraceContext Spec](https://www.w3.org/TR/trace-context/)
- [OTel Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)

### Books
- 📘 **Distributed Systems Observability** — Cindy Sridharan (free online) — excellent primer
- 📗 **Observability Engineering** — Charity Majors et al. — the authoritative book from the Honeycomb team

### Real Projects
| Project | Purpose |
|---|---|
| [opentelemetry-js](https://github.com/open-telemetry/opentelemetry-js) | Official OTel JS SDK |
| [opentelemetry-js-contrib](https://github.com/open-telemetry/opentelemetry-js-contrib) | Auto-instrumentations for Express, pg, Redis, etc. |
| [Jaeger](https://github.com/jaegertracing/jaeger) | Open-source distributed tracing backend |
| [otel-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) | Collector with 100+ receivers, processors, exporters |

---

*← [SD-12: Mapping System Design with AWS & Docker](sd-12-mapping-system-design.md) | [SD-14: Database Scaling & Monitoring](sd-14-database-scaling.md) →*
