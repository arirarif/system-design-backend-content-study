# SD-10: RabbitMQ As Service Bus

> **Track:** System Design · **Module:** 10 of 18  
> **Navigation:** ← [SD-09: Redis](sd-09-redis.md) | SD-11: Databases →

---

## 1. WHY RabbitMQ Exists

**The problem with synchronous service communication:**

```
Order Service → [HTTP call] → Email Service

If Email Service is:
  - Down: Order Service call fails → order fails → bad UX
  - Slow: Order Service waits → cascading slowness
  - Overloaded: All callers pile up → death spiral
```

**The message broker solution:**

```
Order Service → [publish message to broker] → [immediate return]
                                               ↓ broker holds message
                                    Email Service ← [polls/receives when ready]
```

The **Order Service doesn't know or care** whether Email Service is up, slow, or restarting. It just drops a message and moves on. Services are **decoupled** in time, space, and failure.

**Mental model:**  
RabbitMQ is a **post office**. Publishers (senders) drop letters (messages) at the post office. The post office sorts letters into mailboxes (queues) based on routing rules (bindings). Consumers are the recipients — they pick up mail from their mailbox when they're ready. The post office holds letters until they're delivered or declared undeliverable.

**What RabbitMQ provides:**
| Need | RabbitMQ Feature |
|---|---|
| Decouple producer from consumer | Messages persist in queues even when consumer is down |
| Fan-out to multiple consumers | Fanout exchanges broadcast to all bound queues |
| Route by message type | Topic/Direct exchanges with routing keys |
| Durable, reliable delivery | Message persistence + consumer acknowledgment |
| Handle traffic spikes | Queue absorbs burst; consumers drain at their pace |
| Dead letter handling | DLX (Dead Letter Exchange) catches failed messages |

---

## 2. HOW RABBITMQ ACTUALLY WORKS

### The AMQP Model

RabbitMQ implements **AMQP 0-9-1** (Advanced Message Queuing Protocol).

```
Producer → [Exchange] → [Binding] → [Queue] → Consumer
```

The key insight: **Producers do NOT send directly to queues.** They send to **Exchanges**, and exchanges route messages to queues based on routing rules called **bindings**.

```
AMQP Entities:
┌──────────────────────────────────────────────────────────────┐
│ RabbitMQ Broker                                              │
│                                                              │
│  Producer → Exchange → Binding ──→ Queue → Consumer         │
│                ↳ Binding ──→ Queue → Consumer               │
│                ↳ Binding ──→ Queue → Consumer               │
│                                                              │
│  Virtual host (vhost): isolated namespace (like DB schema)  │
└──────────────────────────────────────────────────────────────┘

Properties:
- Exchange: routing engine (4 types: direct, fanout, topic, headers)
- Queue: buffer/mailbox that stores messages until consumed
- Binding: rule that tells an exchange which queues to route to
- Routing key: label attached to a message by the producer
- Virtual Host: logical isolation (separate user, exchange, queue namespaces)
```

### Message Flow (Step-by-step)

```
1. Producer connects and opens a Channel (lightweight multiplexed connection)
2. Producer declares an exchange (idempotent: no-op if already exists)
3. Producer publishes a message with a routing key:
   channel.basicPublish(exchange, routingKey, properties, body)

4. Exchange receives the message
5. Exchange checks its bindings to decide which queues to route to
6. Exchange copies the message to all matching queues

7. Consumer connects and declares a queue
8. Consumer creates a binding: exchange → queue (on matching routing key)
9. Consumer calls basicConsume — RabbitMQ pushes messages to consumer

10. Consumer processes the message
11. Consumer sends basicAck → RabbitMQ deletes the message from queue
    OR basicNack / basicReject → message is nacked (requeued or dead-lettered)
```

---

## 3. EXCHANGE TYPES — DEEP DIVE

### 3.1 Direct Exchange

Routes messages to queues where the queue's **binding key exactly matches** the routing key.

```
Exchange: orders.direct (type: direct)

Binding 1: routing_key="order.created" → queue: order-created-queue
Binding 2: routing_key="order.shipped" → queue: shipping-queue
Binding 3: routing_key="order.cancelled" → queue: refund-queue

Producer publishes with routing_key="order.shipped"
→ Only shipping-queue receives it
```

**Use case:** Route specific event types to specific handler queues. Simple point-to-point routing.

```javascript
// Direct exchange example
channel.assertExchange('orders', 'direct', { durable: true });

// Bind a queue to routing key
await channel.assertQueue('shipping-queue', { durable: true });
await channel.bindQueue('shipping-queue', 'orders', 'order.shipped');

// Publish with a routing key
channel.publish('orders', 'order.shipped', Buffer.from(JSON.stringify({ orderId: 101 })));

// Consumer receives only 'order.shipped' events
channel.consume('shipping-queue', (msg) => {
  const data = JSON.parse(msg.content.toString());
  console.log('Ship order:', data.orderId);
  channel.ack(msg); // acknowledge
});
```

---

### 3.2 Fanout Exchange

Ignores routing keys. Broadcasts every message to **all queues** bound to the exchange.

```
Exchange: events.fanout (type: fanout)

Bound queues:
  - analytics-queue
  - logging-queue
  - audit-queue

Producer publishes one message (routing key is ignored)
→ All three queues receive a copy of the message
```

**Use case:** Broadcasting events to multiple independent consumers. Notifications sent to multiple systems (analytics, logging, alerts) without knowing how many systems exist.

```javascript
channel.assertExchange('broadcast', 'fanout', { durable: true });

// Each consumer creates its own queue and binds to fanout exchange
const q = await channel.assertQueue('', { exclusive: true }); // auto-named, auto-deleted
await channel.bindQueue(q.queue, 'broadcast', ''); // routing key ignored for fanout

channel.consume(q.queue, (msg) => {
  console.log('Broadcast received:', msg.content.toString());
  channel.ack(msg);
});
```

---

### 3.3 Topic Exchange

Routes messages based on **pattern matching** between the routing key and binding pattern.

**Pattern syntax:**
- `*` matches exactly one word (word = characters separated by `.`)
- `#` matches zero or more words

```
Producer routing key: "order.europe.created"

Binding patterns:
  "order.*.*"       → matches (3 words, first is "order")
  "order.#"         → matches (starts with "order.", anything after)
  "*.europe.*"      → matches (second word is "europe")
  "order.#.created" → matches (starts with "order", ends with "created")
  "payment.#"       → NO MATCH (starts with "payment")
```

**Use case:** Multi-dimensional routing. Route by region, event type, priority, or any combination.

```javascript
channel.assertExchange('events', 'topic', { durable: true });

// Bind to all EU events
await channel.bindQueue('eu-queue', 'events', 'order.europe.*');

// Bind to all high-priority events regardless of region
await channel.bindQueue('priority-queue', 'events', '*.*.critical');

// Bind to everything
await channel.bindQueue('audit-queue', 'events', '#');

// Publish a EU critical order
channel.publish('events', 'order.europe.critical', Buffer.from('...'));
// → eu-queue, priority-queue, and audit-queue all receive it
```

---

### 3.4 Headers Exchange

Routes based on **message header attributes** rather than routing key. Rarely used in practice; topic exchange is more common.

```javascript
// Match on headers instead of routing key
await channel.bindQueue('queue', 'myheaders', '', {
  'x-match': 'all', // 'all' = AND, 'any' = OR
  format: 'pdf',
  type: 'report'
});

// Only messages with headers {format: 'pdf', type: 'report'} are routed
channel.publish('myheaders', '', Buffer.from('...'), {
  headers: { format: 'pdf', type: 'report' }
});
```

---

## 4. QUEUES — PROPERTIES AND PATTERNS

### Queue Declaration Properties

```javascript
channel.assertQueue('my-queue', {
  durable: true,      // Survives broker restart (stored to disk)
                      // false = memory-only, faster but lost on restart

  exclusive: false,   // Only accessible by current connection; auto-deleted on disconnect
                      // Use for one-time, temporary queues (RPC reply queues)

  autoDelete: false,  // Auto-deleted when last consumer disconnects

  arguments: {
    'x-message-ttl': 60000,          // Messages expire after 60s (per-queue TTL)
    'x-max-length': 10000,           // Max number of messages; oldest dropped when full
    'x-overflow': 'reject-publish',  // reject-publish / drop-head when full
    'x-dead-letter-exchange': 'dlx', // Dead letter exchange (where failed msgs go)
    'x-dead-letter-routing-key': 'dead', // DLX routing key
    'x-expires': 600000,             // Queue itself deleted after 10 min of no consumers
  }
});
```

### Message Properties

```javascript
channel.publish(exchange, routingKey, content, {
  persistent: true,         // 2 = persist to disk (survives restart), 1 = transient
  contentType: 'application/json',
  messageId: uuid(),        // For deduplication
  timestamp: Date.now(),
  expiration: '30000',      // Message-level TTL in milliseconds (as string)
  headers: { retry: 0 },   // Custom headers (for retry tracking, etc.)
  priority: 5,              // 0-9 (requires x-max-priority queue argument)
  replyTo: 'reply-queue',   // For RPC pattern
  correlationId: 'req-123', // For RPC pattern (match response to request)
});
```

---

## 5. CONSUMER ACKNOWLEDGMENT (ACK/NACK)

**The critical mechanism for reliability:**

```
Consumer receives message → processes it → ACKs → RabbitMQ deletes message
                         ↘ fails processing → NACKs → message is requeued OR dead-lettered
                         ↘ crashes before ACK → RabbitMQ redelivers to another consumer
```

```javascript
// autoAck: false (manual acknowledgment — production standard)
channel.consume('orders', async (msg) => {
  if (!msg) return; // consumer was cancelled
  
  try {
    const order = JSON.parse(msg.content.toString());
    await processOrder(order);
    
    channel.ack(msg); // ✅ Tell RabbitMQ: message processed successfully, delete it
    
  } catch (err) {
    console.error('Processing failed:', err);
    
    const isRetryable = !(err instanceof ValidationError);
    const alreadyRetried = (msg.properties.headers?.xRetryCount || 0) >= 3;
    
    if (isRetryable && !alreadyRetried) {
      // Requeue: put back for another attempt
      channel.nack(msg, false, true);
    } else {
      // Don't requeue: send to DLX (dead letter exchange)
      channel.nack(msg, false, false);
    }
  }
}, { noAck: false }); // noAck: false = manual ack mode
```

**prefetch (QoS):** How many unacknowledged messages a consumer can receive at once:

```javascript
// Only receive 1 message at a time — don't push more until this one is ACKed
channel.prefetch(1);

// Or limit per consumer for concurrent processing
channel.prefetch(10); // receive 10 at a time, process concurrently
```

**Why prefetch matters:** Without it, RabbitMQ pushes all queued messages to the first consumer that connects, overwhelming it while other consumers sit idle. `prefetch(1)` enables fair dispatch — slower consumers get fewer messages automatically.

---

## 6. DEAD LETTER EXCHANGE (DLX)

Messages become "dead" when:
1. Consumer NACKs or rejects with `requeue: false`
2. Message TTL expires in the queue
3. Queue reaches max length and `x-overflow` is `reject-publish`

DLX catches dead letters so you can inspect, alert, or retry later.

```javascript
// Setup: main queue with DLX configured
await channel.assertExchange('orders.dlx', 'direct', { durable: true });
await channel.assertQueue('orders.dead', { durable: true });
await channel.bindQueue('orders.dead', 'orders.dlx', 'dead');

// Main processing queue sends dead letters to orders.dlx
await channel.assertQueue('orders.processing', {
  durable: true,
  arguments: {
    'x-dead-letter-exchange': 'orders.dlx',
    'x-dead-letter-routing-key': 'dead',
    'x-message-ttl': 30000,   // also dead-letters if not consumed in 30s
  }
});

// DLX consumer: inspect failed messages, alert ops, or move to manual review
channel.consume('orders.dead', (msg) => {
  const headers = msg.properties.headers;
  const deathInfo = headers['x-death'];   // contains reason, exchange, routing-key, etc.
  
  console.error('Dead letter received:', {
    reason: deathInfo?.[0]?.reason,      // "rejected", "expired", "maxlen"
    queue: deathInfo?.[0]?.queue,
    count: deathInfo?.[0]?.count,
    body: msg.content.toString()
  });
  
  // Could: store in DB for manual review, alert on-call, attempt delayed retry
  channel.ack(msg); // ack the dead letter itself
});
```

---

## 7. FULL NODE.JS PRODUCER & CONSUMER

```javascript
// rabbitmq.js — shared connection utility
const amqp = require('amqplib');

let connection, channel;

async function getChannel() {
  if (channel) return channel;
  
  connection = await amqp.connect(process.env.RABBITMQ_URL || 'amqp://localhost');
  channel = await connection.createChannel();
  
  // Graceful shutdown
  process.once('SIGINT', async () => {
    await channel.close();
    await connection.close();
  });
  
  return channel;
}

module.exports = { getChannel };
```

```javascript
// producer.js
const { getChannel } = require('./rabbitmq');

async function publishOrder(order) {
  const ch = await getChannel();
  const EXCHANGE = 'orders';
  
  await ch.assertExchange(EXCHANGE, 'topic', { durable: true });
  
  const routingKey = `order.${order.region}.${order.type}`; // e.g., "order.europe.created"
  
  const published = ch.publish(
    EXCHANGE,
    routingKey,
    Buffer.from(JSON.stringify(order)),
    {
      persistent: true,               // survive broker restart
      contentType: 'application/json',
      messageId: order.id,
      timestamp: Date.now(),
    }
  );
  
  if (!published) {
    // Channel's write buffer is full — wait for drain event
    await new Promise(resolve => ch.once('drain', resolve));
  }
  
  console.log(`Published: ${routingKey}`, order);
}

// Send some orders
await publishOrder({ id: '101', region: 'europe', type: 'created', amount: 99 });
await publishOrder({ id: '102', region: 'us', type: 'shipped', amount: 149 });
```

```javascript
// consumer.js
const { getChannel } = require('./rabbitmq');

async function startConsumer() {
  const ch = await getChannel();
  const EXCHANGE = 'orders';
  const QUEUE = 'eu-orders';
  
  await ch.assertExchange(EXCHANGE, 'topic', { durable: true });
  await ch.assertQueue(QUEUE, {
    durable: true,
    arguments: {
      'x-dead-letter-exchange': 'orders.dlx',
      'x-message-ttl': 60000, // 60 second max processing window
    }
  });
  
  // Bind to all EU orders
  await ch.bindQueue(QUEUE, EXCHANGE, 'order.europe.*');
  
  // Process one message at a time for this consumer
  ch.prefetch(5);
  
  console.log(`Waiting for EU orders on queue: ${QUEUE}`);
  
  ch.consume(QUEUE, async (msg) => {
    if (!msg) return;
    
    try {
      const order = JSON.parse(msg.content.toString());
      console.log(`Processing EU order: ${order.id} (type: ${order.type})`);
      
      await handleEuOrder(order);
      
      ch.ack(msg);
      console.log(`Order ${order.id} processed successfully`);
      
    } catch (err) {
      console.error(`Failed to process order:`, err.message);
      ch.nack(msg, false, false); // don't requeue → goes to DLX
    }
  }, { noAck: false });
}

async function handleEuOrder(order) {
  // Business logic here
  await new Promise(r => setTimeout(r, 100)); // simulate work
}

startConsumer().catch(console.error);
```

---

## 8. COMPETING CONSUMERS PATTERN

Multiple consumers on the same queue — RabbitMQ distributes messages to whichever consumer is ready.

```
Queue: image-processing

Consumer 1 (on server A): [busy]       → receives message when free
Consumer 2 (on server B): [free] ← ✅  receives next message
Consumer 3 (on server C): [free] ←     in round-robin / by prefetch availability
```

**This is the bread-and-butter pattern for scaling workers:**

```javascript
// Start multiple consumer instances, all consuming same queue
// They compete for messages — horizontal scaling!

// scale.js — launch N consumers
async function scaleConsumers(n) {
  const promises = Array.from({ length: n }, (_, i) =>
    startConsumer(`consumer-${i}`)
  );
  await Promise.all(promises);
}

// Or in Docker/Kubernetes, just run multiple replicas of the consumer container
// All bind to the same queue name → automatic load balancing
```

**With `prefetch(1)`:** Slow consumers get fewer messages. Fast consumers get more. Automatic work-stealing.

---

## 9. RPC PATTERN WITH REPLY QUEUE

Request-reply over async message passing:

```javascript
// rpc-client.js
const { getChannel } = require('./rabbitmq');
const { v4: uuidv4 } = require('uuid');

async function rpcCall(routingKey, payload) {
  const ch = await getChannel();
  const correlationId = uuidv4();
  
  // Temporary reply queue (exclusive, auto-deleted)
  const { queue: replyQueue } = await ch.assertQueue('', {
    exclusive: true,
    autoDelete: true
  });
  
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => reject(new Error('RPC timeout after 5s')), 5000);
    
    ch.consume(replyQueue, (msg) => {
      if (msg.properties.correlationId === correlationId) {
        clearTimeout(timeout);
        resolve(JSON.parse(msg.content.toString()));
        ch.ack(msg);
      }
    }, { noAck: false });
    
    ch.sendToQueue(routingKey, Buffer.from(JSON.stringify(payload)), {
      correlationId,
      replyTo: replyQueue,
      expiration: '5000',
    });
  });
}

// Usage
const result = await rpcCall('rpc.pricing', { productId: 42, quantity: 3 });
console.log('Price:', result.price);
```

```javascript
// rpc-server.js
async function startRpcServer() {
  const ch = await getChannel();
  await ch.assertQueue('rpc.pricing', { durable: false });
  ch.prefetch(1);

  ch.consume('rpc.pricing', async (msg) => {
    const { productId, quantity } = JSON.parse(msg.content.toString());
    const price = await calculatePrice(productId, quantity);

    ch.sendToQueue(
      msg.properties.replyTo,
      Buffer.from(JSON.stringify({ price })),
      { correlationId: msg.properties.correlationId }
    );
    ch.ack(msg);
  });
}
```

---

## 10. HIGH AVAILABILITY — QUORUM QUEUES

Classic mirrored queues (deprecated) vs **Quorum Queues** (modern, Raft-based HA):

```javascript
// Quorum queue: replicated across N nodes (majority = N/2 + 1)
await channel.assertQueue('orders.critical', {
  durable: true,
  arguments: {
    'x-queue-type': 'quorum',           // 🔑 enables quorum queue
    'x-quorum-initial-group-size': 3,    // replicate to 3 nodes
    'x-delivery-limit': 5,               // max delivery attempts before DLX
  }
});
```

**Quorum queue guarantees:**
- Message is persisted on a majority of nodes before publisher gets confirmation
- If a node fails, messages are not lost (Raft consensus ensures quorum agreement)
- Use for any business-critical queue that can't afford message loss

**When to use quorum vs classic:**
| | Classic Queue | Quorum Queue |
|---|---|---|
| Replication | Mirror sync (manual setup, crash-safe issues) | Raft consensus (better safety guarantees) |
| Message ordering | Strict FIFO | Strict FIFO |
| Data safety | Lower (async replication can lose messages) | Higher (write acknowledged by majority) |
| Lazy mode | Supported | Always lazy (disk backing) |
| Recommendation | Legacy only | Default for new deployments |

---

## 11. RABBITMQ vs KAFKA vs SQS

| Dimension | RabbitMQ | Apache Kafka | AWS SQS |
|---|---|---|---|
| **Primary model** | Message broker (route & deliver) | Distributed event log | Managed message queue |
| **Message retention** | Until consumed (and ACKed) | Configurable retention (days/GBs) | Up to 14 days |
| **Replay messages** | No (consumed = gone) | Yes — rewind to any offset | No |
| **Ordering** | Per-queue FIFO | Per-partition order | Best-effort (FIFO queues available) |
| **Exchange/routing** | Rich: direct/fanout/topic/headers | No native routing (use topics + consumer groups) | No routing |
| **Throughput** | Moderate (~50k msg/s per node) | Very high (millions/s per cluster) | High (auto-scales) |
| **Consumer model** | Push (broker pushes to consumer) | Pull (consumer polls) | Pull (consumer polls) |
| **Delivery guarantee** | At-least-once (with ack) | At-least-once or exactly-once | At-least-once |
| **Protocol** | AMQP 0-9-1 | Kafka binary / REST proxy | HTTP/SQS API |
| **Ops complexity** | Medium | High | None (managed) |
| **Best for** | Complex routing, RPC, task queues | Event streaming, audit logs, replay | Simple decoupling in AWS, serverless |

**Decision guide:**
- **RabbitMQ** → when you need rich routing (topic/fanout), RPC patterns, or complex message workflows with DLX
- **Kafka** → when you need event replay, audit log, high throughput, or stream processing (analytics, ML pipelines)
- **SQS** → when you're on AWS and need simple, zero-operations queueing between AWS services (Lambda, ECS, etc.)

---

## 12. 🔑 KEY NOTES / MEMORY ANCHORS

- **Producers publish to exchanges, not queues** — RabbitMQ routes via bindings. This is the key architectural insight.
- **ACK or NACK every message in manual ACK mode** — unacknowledged messages stay in "unacked" state and consume memory. If your consumer crashes, they get redelivered. If you never ACK, queue grows forever.
- **prefetch(1) enables fair dispatch** — prevents one fast consumer from hog all messages while slow consumers are idle.
- **Durable exchange + durable queue + persistent messages = survive broker restart** — all three must be true for full durability.
- **DLX (Dead Letter Exchange) = your safety net** — always configure DLX on production queues. Otherwise, bad messages (validation failures, bug-triggered exceptions) get requeued forever in a poison message loop.
- **Fanout = broadcast, Direct = exact match, Topic = wildcard pattern** — the three patterns you use 95% of the time.
- **`#` matches zero or more words, `*` matches exactly one word** — in topic routing keys.
- **Quorum queues for critical workloads** — classic mirrored queues have known edge cases. Quorum queues are Raft-based and safer.
- **Competing consumers = horizontal scaling** — run N instances of a consumer all bound to the same queue; RabbitMQ load-balances.
- **Poison message loop** — if you always requeue NACKed messages without a retry limit, a message that always fails will loop forever, blocking other messages and crashing consumers. Always use a delivery limit + DLX.

---

## 13. WHAT'S CHALLENGING

1. **Poison message loops** — a message your consumer can't process (e.g., bad schema, bug) gets NACKed and requeued → immediately sent back → NACKed again → infinite loop. Fix: check `msg.fields.redelivered`, use delivery limit (`x-delivery-limit` on quorum queues), or check retry headers.

2. **Message ordering** — consumers process messages concurrently. If order matters (e.g., `order.created` must come before `order.cancelled`), you can't use competing consumers. Use a single consumer or per-entity queues.

3. **Back-pressure** — if consumers are slow, queues grow unbounded and RabbitMQ runs out of RAM. Set `x-max-length` with `x-overflow: reject-publish` to push pressure back to producers.

4. **Connection vs Channel management** — each connection uses a TCP socket. Each channel is multiplexed over one connection. Creating a new connection per request is wrong. Create one connection, multiple channels.

5. **Idempotency** — with at-least-once delivery, a message can be delivered more than once (consumer crashes after processing but before ACKing). Your handler must be idempotent: processing the same message twice must have the same effect as once. Use the message's `messageId` to deduplicate.

6. **Schema evolution** — producers and consumers are independently deployed. When you change a message format, old consumers receive new messages. Use versioning in routing keys (`order.v2.created`) or a schema registry.

7. **Cluster partition behavior** — RabbitMQ clusters don't split-brain tolerantly by default. Configure `cluster_partition_handling = pause_minority` to avoid split-brain (minority partition pauses rather than accepting writes).

---

## 14. USE CASES (Real Companies)

| Company | How They Use RabbitMQ |
|---|---|
| **Instagram** | Photo processing pipeline: upload service publishes to RabbitMQ → thumbnail/resize workers consume → async notification to user when done |
| **Reddit** | Fanout of post votes and comment events to feed ranking, notification, and analytics consumers |
| **Heroku** | Internal service bus for routing deployment events (git push → build queue → release queue → routing notification) |
| **Trivago** | Hotel search: query fan-out to dozens of provider adapters via fanout exchange, aggregate results |
| **WeWork** | Booking service events (reservation created/cancelled) fanned out to billing, CRM, calendar sync workers |

---

## 15. BEST PRACTICES

1. **Always use manual ACK (`noAck: false`)** — auto-ack removes messages before processing completes. One crash = message loss.

2. **Configure DLX on all production queues** — never let bad messages loop forever. `x-dead-letter-exchange` + `x-delivery-limit` on quorum queues.

3. **Set `prefetch(1)` for equal work distribution** — without it, RabbitMQ does round-robin dispatch regardless of consumer speed.

4. **Make handlers idempotent** — at-least-once delivery means duplicates. Use `messageId` to deduplicate writes (upsert, not insert).

5. **Use quorum queues for important workloads** — set `x-queue-type: quorum` on queues you can't afford to lose.

6. **One connection, many channels** — AMQP channels are cheap (in-process mux). Connections are TCP sockets (expensive). Use 1 connection per application process.

7. **Set `persistent: true` AND declare queues as `durable: true`** — message persistence requires both. One without the other is useless.

8. **Name your exchanges and queues explicitly** — `order-events` not `queue1`. RabbitMQ management UI will thank you.

9. **Monitor queue depth** — a growing queue is a symptom: consumers are too slow, dead, or blocked. Alert on queue depth thresholds.

10. **Use vhosts for environment isolation** — `dev`, `staging`, `prod` each get their own vhost. They share a broker but are completely isolated.

---

## 16. HANDS-ON EXERCISES

### Exercise 1 — Topic Exchange Fan-Out + DLX

```javascript
// setup.js — declare topology
const amqp = require('amqplib');

async function main() {
  const conn = await amqp.connect('amqp://localhost');
  const ch = await conn.createChannel();

  // Dead letter exchange + queue
  await ch.assertExchange('app.dlx', 'direct', { durable: true });
  await ch.assertQueue('app.dead', { durable: true });
  await ch.bindQueue('app.dead', 'app.dlx', 'dead');

  // Main exchange
  await ch.assertExchange('app.events', 'topic', { durable: true });

  // Queues for different consumers
  for (const q of ['email-queue', 'analytics-queue', 'audit-queue']) {
    await ch.assertQueue(q, {
      durable: true,
      arguments: {
        'x-dead-letter-exchange': 'app.dlx',
        'x-dead-letter-routing-key': 'dead',
        'x-message-ttl': 60000,
      }
    });
  }

  // Bindings
  await ch.bindQueue('email-queue', 'app.events', 'order.*.created');
  await ch.bindQueue('analytics-queue', 'app.events', 'order.#');
  await ch.bindQueue('audit-queue', 'app.events', '#');

  console.log('Topology created!');
  console.log('email-queue: receives order.*.created');
  console.log('analytics-queue: receives all order events');
  console.log('audit-queue: receives ALL events');
  
  await ch.close();
  await conn.close();
}

main().catch(console.error);
```

```javascript
// publish.js — send some events
const amqp = require('amqplib');

async function main() {
  const conn = await amqp.connect('amqp://localhost');
  const ch = await conn.createChannel();
  
  const events = [
    ['order.europe.created',   { orderId: 1, region: 'europe', type: 'created' }],
    ['order.us.created',       { orderId: 2, region: 'us', type: 'created' }],
    ['order.europe.shipped',   { orderId: 1, region: 'europe', type: 'shipped' }],
    ['payment.europe.success', { orderId: 1, amount: 99 }],
  ];
  
  for (const [key, payload] of events) {
    ch.publish('app.events', key, Buffer.from(JSON.stringify(payload)), {
      persistent: true
    });
    console.log(`Published: ${key}`);
  }
  
  await ch.close();
  await conn.close();
}

main().catch(console.error);

// Expected routing:
// order.europe.created → email-queue ✅, analytics-queue ✅, audit-queue ✅
// order.us.created     → email-queue ✅, analytics-queue ✅, audit-queue ✅
// order.europe.shipped → analytics-queue ✅, audit-queue ✅ (NOT email-queue)
// payment.europe.success → audit-queue ✅ only
```

---

### Exercise 2 — Competing Consumers (Worker Pool)

```javascript
// worker.js — run 3 instances simultaneously
const amqp = require('amqplib');

const WORKER_ID = process.argv[2] || 'worker-1';

async function main() {
  const conn = await amqp.connect('amqp://localhost');
  const ch = await conn.createChannel();
  
  await ch.assertQueue('tasks', { durable: true });
  ch.prefetch(1); // one task at a time per worker
  
  console.log(`[${WORKER_ID}] Waiting for tasks...`);
  
  ch.consume('tasks', async (msg) => {
    const task = JSON.parse(msg.content.toString());
    const duration = task.duration || 1000;
    
    console.log(`[${WORKER_ID}] Processing task ${task.id} (${duration}ms work)...`);
    await new Promise(r => setTimeout(r, duration)); // simulate work
    console.log(`[${WORKER_ID}] Task ${task.id} done`);
    
    ch.ack(msg);
  }, { noAck: false });
}

main().catch(console.error);

// Publish tasks with varying durations:
// node producer.js → sends tasks [1..10] with random durations
// node worker.js worker-1 &
// node worker.js worker-2 &
// node worker.js worker-3 &
// Watch: fast workers pull more tasks!
```

```javascript
// task-producer.js
const amqp = require('amqplib');

async function main() {
  const conn = await amqp.connect('amqp://localhost');
  const ch = await conn.createChannel();
  await ch.assertQueue('tasks', { durable: true });

  for (let i = 1; i <= 10; i++) {
    const duration = Math.floor(Math.random() * 3000) + 500; // 500ms - 3500ms
    ch.sendToQueue('tasks', Buffer.from(JSON.stringify({ id: i, duration })), {
      persistent: true
    });
    console.log(`Queued task ${i} (${duration}ms)`);
  }

  await ch.close();
  await conn.close();
}

main().catch(console.error);
```

---

## 17. PROS & CONS

| Pros | Cons |
|---|---|
| Rich routing (direct/fanout/topic/headers) | Harder to scale horizontally than Kafka |
| Standards-based AMQP protocol | Consumed messages are gone — no replay |
| Excellent for complex workflows (DLX, TTL, priority queues) | Classic mirrored queues have HA edge cases (quorum queues fix this) |
| RPC pattern built-in (replyTo/correlationId) | Not ideal for high-throughput event streaming |
| Per-message TTL, queue TTL, max-length | Schema evolution requires careful coordination |
| Management UI out of the box | Single broker RAM limits queue capacity |
| at-least-once delivery with ACKs | Requires manual idempotency handling in consumers |

---

## 18. INTERVIEW CHEAT SHEET

**Q: What is the role of an Exchange in RabbitMQ?**  
A: The exchange is the routing engine. Producers publish messages to exchanges, not queues. The exchange examines the message's routing key and its bindings to determine which queues receive the message. There are four exchange types: direct (exact match), fanout (broadcast all), topic (wildcard pattern), and headers (header attributes).

**Q: What is the difference between Fanout and Topic exchanges?**  
A: Fanout broadcasts every message to all bound queues, ignoring the routing key — useful for broadcasting events to multiple independent systems. Topic exchanges route based on pattern matching on the routing key using `*` (one word) and `#` (zero or more words) wildcards — useful for multi-dimensional routing like region+event-type patterns.

**Q: How does RabbitMQ ensure at-least-once delivery?**  
A: Through consumer acknowledgments. In manual ACK mode, RabbitMQ holds a message in "unacked" state after delivery until the consumer sends `basicAck`. If the consumer crashes without ACKing, RabbitMQ redelivers the message to another consumer. This guarantees at-least-once delivery. The consumer must be idempotent to handle potential duplicates.

**Q: What is a Dead Letter Exchange and when would you use it?**  
A: A DLX is an exchange where messages are routed when they "die" — either because a consumer NACKs/rejects them without requeue, they expire (TTL), or the queue is full. Configure with `x-dead-letter-exchange` on the queue. Uses: (1) prevent poison message loops — failed messages go to DLX for human inspection instead of infinite requeue cycles; (2) capture expired messages for alerting; (3) delayed retry via per-message TTL in a hold queue.

**Q: How does `prefetch` affect consumer load balancing?**  
A: Without prefetch, RabbitMQ dispatches messages in round-robin regardless of consumer load. With `prefetch(1)`, RabbitMQ only sends a consumer another message after it ACKs the current one. This means fast consumers naturally pull more work while slow or busy consumers receive less — enabling fair, load-aware dispatch across a worker pool.

**Q: When would you choose RabbitMQ over Kafka?**  
A: RabbitMQ when you need: rich message routing (topic/fanout exchanges), complex workflow patterns (DLX, TTL, priority), RPC request-reply, or moderate throughput with strong per-message delivery guarantees. Kafka when you need: event replay and rewind, audit logs, very high throughput (millions/sec), stream processing, or fan-out to many independent consumer groups without message deletion.

---

## 19. REFERENCES

### Official Documentation
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials) — official tutorials for all 6 core patterns (hello world, fanout, topic, headers, RPC, pub/sub)
- [AMQP 0-9-1 Concepts](https://www.rabbitmq.com/tutorials/amqp-concepts) — the full AMQP model explained
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) — Raft-based HA queues
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
- [Production Checklist](https://www.rabbitmq.com/docs/production-checklist)

### Books
- 📘 **RabbitMQ in Action** — Alvaro Videla & Jason Williams — the definitive book
- 📗 **Enterprise Integration Patterns** — Hohpe & Woolf — the canonical patterns (message routing, transformers, DLX correlates to dead letter channel)
- 📙 **Designing Distributed Systems** — Burns — Chapter 8 on message-passing systems

### Real Projects
| Project | Purpose |
|---|---|
| [amqplib](https://github.com/amqp-node/amqplib) | Low-level AMQP 0-9-1 for Node.js (used in all examples above) |
| [amqp-connection-manager](https://github.com/jwalton/node-amqp-connection-manager) | Auto-reconnect + channel recovery on top of amqplib |
| [Celery](https://docs.celeryq.dev/) | Python distributed task queue, supports RabbitMQ as broker |
| [Shovel Plugin](https://www.rabbitmq.com/docs/shovel) | Built-in RabbitMQ federation between clusters |

---

*← [SD-09: Redis](sd-09-redis.md) | SD-11: Databases →*
