# SD-01: System Design Basics

> **Topics:** Networking Basics & Abstractions · Consistency Models · Failure Models · CAP Theorem · Connecting System Dots  
> **Track:** System Design  
> **Next:** [SD-02: Mathematics For System Design](sd-02-mathematics-for-system-design.md)

---

## 1. WHY This Module Exists

Before designing any system, you need a shared vocabulary and mental model. Every engineering decision — whether to use a cache, a queue, or a replicated database — comes down to three fundamental questions:

1. **How do computers talk to each other?** → Networking
2. **What happens when things go wrong?** → Failure Models
3. **What tradeoffs am I accepting?** → CAP Theorem + Consistency Models

Without this foundation, you are just copying patterns without understanding them. With it, you can reason about ANY system from first principles.

---

## 2. NETWORKING BASICS & ABSTRACTIONS

### 2.1 What Is Networking in System Design?

Networking is how processes and machines exchange data. A "system" is just many processes communicating over a network. Understanding networking means understanding **what can go wrong**, **how fast things move**, and **what abstractions hide the complexity**.

### 2.2 The OSI Model — The Only Way to Think About Networks

The OSI model is a 7-layer stack. In system design you mainly care about layers 3, 4, and 7.

```
Layer 7 — Application   → HTTP, WebSocket, gRPC, DNS
Layer 6 — Presentation  → TLS/SSL encryption, encoding
Layer 5 — Session       → (rarely used standalone)
Layer 4 — Transport     → TCP (reliable), UDP (fast, unreliable)
Layer 3 — Network       → IP, routing
Layer 2 — Data Link     → MAC addresses, Ethernet frames
Layer 1 — Physical      → cables, radio waves
```

**Why it matters in system design:**
- Load balancers operate at **L4** (TCP) or **L7** (HTTP) — different capabilities
- Firewalls can block at any layer
- "It works locally but not in prod" = usually L3/L4 routing or firewall issue

### 2.3 TCP vs UDP — The Core Tradeoff

| | TCP | UDP |
|--|--|--|
| Reliable delivery | ✅ Yes | ❌ No |
| Ordered | ✅ Yes | ❌ No |
| Connection setup | Handshake required (3-way) | None |
| Speed | Slower | Faster |
| Use case | APIs, DB connections, file transfer | Video streaming, DNS, gaming, VoIP |

**TCP 3-way handshake:**
```
Client → SYN     → Server
Client ← SYN-ACK ← Server
Client → ACK     → Server
[connection established]
```

**Mental model:** TCP is like a phone call (you confirm the other person is there before talking). UDP is like shouting into a room (some people may hear it, some may not).

### 2.4 HTTP — The Language of the Web

HTTP is a request-response protocol built on TCP. Key versions:

| Version | Key Feature |
|--|--|
| HTTP/1.1 | One request per TCP connection (keep-alive added) |
| HTTP/2 | Multiplexing — multiple requests over one connection |
| HTTP/3 | Built on UDP (QUIC) — no head-of-line blocking |

**HTTP in system design:**
- REST APIs use HTTP/1.1 or HTTP/2
- gRPC uses HTTP/2 (multiplexed, binary, schemas via protobuf)
- WebSockets upgrade an HTTP/1.1 connection to a persistent bidirectional channel

### 2.5 DNS — The Phone Book of the Internet

DNS translates domain names (`google.com`) to IP addresses (`142.250.80.46`).

```
Browser → Recursive Resolver → Root NS → TLD NS (.com) → Authoritative NS → IP
```

**Why it matters:** In distributed systems, DNS is used for service discovery and load balancing (Route 53 in AWS). DNS TTL controls how long clients cache an IP — low TTL = faster failover, but more DNS queries.

### 2.6 Ports, Sockets, and Connections

- A **port** is a number (0–65535) that identifies a specific process on a machine
- A **socket** = IP address + port (e.g., `10.0.0.5:8080`)
- A **connection** = two sockets communicating (client socket ↔ server socket)

Common ports to know:
```
22   → SSH
80   → HTTP
443  → HTTPS
5432 → PostgreSQL
6379 → Redis
5672 → RabbitMQ
9092 → Kafka
```

### 2.7 Key Networking Abstractions

**Reverse Proxy:** Sits in front of servers, receives client requests, forwards to backend. Client doesn't know which backend server it's talking to.
```
Client → [Reverse Proxy (Nginx)] → Backend Server(s)
```

**API Gateway:** Like a reverse proxy but with business logic — auth, rate limiting, routing, transformation.

**CDN (Content Delivery Network):** Geographically distributed cache servers. Static assets (images, JS, CSS) are served from the nearest CDN node.

**VPN / Tunneling:** Encapsulate traffic inside another protocol for privacy or to bridge networks.

---

## 3. CONSISTENCY MODELS

### 3.1 Why Consistency Matters

In a distributed system, data is replicated across multiple nodes. When you write data to node A, when does node B see that write? The answer depends on the **consistency model** your system guarantees.

**Mental model:** Imagine 3 friends (Alice, Bob, Carol) sharing a Google Doc, but the internet is slow and unreliable. The consistency model is the "rule" about when each person sees the latest version.

### 3.2 The Four Consistency Models

#### 🔴 Strict Consistency (Linearizability)
> "Every read sees the most recent write, instantly, globally."

- After a write completes, ALL subsequent reads (anywhere in the system) return that value
- Requires coordination — essentially a global lock or a single-master synchronous write
- **Real world:** Almost impossible to achieve in geographically distributed systems
- **Used in:** Single-node databases, Zookeeper (for specific operations)

```
Write(x=5) at t=1
All nodes: read(x) after t=1 → always returns 5
```

#### 🟡 Sequential Consistency
> "All nodes see operations in the same order, but not necessarily real-time."

- Operations appear in a single global order, but that order may be delayed
- Not real-time, but consistent across all nodes
- **Used in:** Multi-processor CPUs, some distributed systems research

#### 🟠 Causal Consistency
> "If A causes B, everyone sees A before B. Unrelated operations can be in any order."

- Causally related operations are ordered; concurrent (unrelated) operations are not
- **Example:** If you post a comment in response to a tweet, anyone who sees your comment must also see the original tweet first
- **Used in:** DynamoDB's conditional writes, some NoSQL systems

```
Alice writes: "Is anyone there?" → causes → Bob writes: "Yes!"
Everyone must see Alice's message before Bob's reply.
But Carol's unrelated post can appear in any order.
```

#### 🟢 Eventual Consistency
> "If no new writes happen, eventually all nodes will converge to the same value."

- No timing guarantee — reads may return stale data
- Highest availability, lowest latency
- **Used in:** DynamoDB (default), Cassandra, DNS, social media feeds

```
Write(x=5) to node A
node B may still return x=3 for some time
...eventually...
node B returns x=5
```

**The practical spectrum:**
```
Strict → Sequential → Causal → Eventual
[most consistent, least available] → [most available, least consistent]
```

### 3.3 Key Notes to Remember

> 📌 **Eventual consistency ≠ broken.** Most internet-scale systems use it. Your Facebook like count doesn't need to be exact to the millisecond.

> 📌 **Strict consistency requires synchronous replication** — every write must be confirmed by all replicas before returning to the client. This kills performance at geo-distributed scale.

> 📌 **Causal consistency is the sweet spot** for many systems — it preserves logical ordering without the cost of full linearizability.

> 📌 In interviews: "what are the consequences of stale data?" If it's a bank balance, strict. If it's a social feed, eventual.

---

## 4. FAILURE MODELS

### 4.1 Why Failure Models Matter

Distributed systems fail. The question is not IF they fail, but HOW they fail. Different failure modes require different handling strategies.

### 4.2 The Five Failure Models

#### ① Fail-Stop Failure
> "The node fails and stops completely. Other nodes can detect it."

- Clean death — the node halts, sends no more messages
- **Easiest to handle** — detect the stopped node and replace it
- **Real world:** A process killed by OOM killer, a server losing power
- **Detection:** Heartbeat timeouts, health checks

#### ② Crash Failure
> "The node crashes and stops, but you can't always tell if it crashed or is just slow."

- Core challenge: you can't distinguish a crashed node from a slow one
- **Real world:** Most real server failures are crash failures
- **Handling:** Timeouts + retries

> 📌 **This is why idempotency matters** — if you retry a payment request because the server seemed slow (but actually processed it), you might charge twice. Operations must be safe to retry.

#### ③ Omission Failure
> "The node is running but fails to send/receive some messages."

- **Send omission:** Node processes message but fails to send response
- **Receive omission:** Node fails to receive some incoming messages
- **Real world:** Network packet loss, full TCP buffers, firewall dropping packets
- **Handling:** Retransmission, ACK protocols, message queues (RabbitMQ/Kafka as buffer)

```
Client → [request] → Server (processed it)
Server → [response] → (LOST in network)
Client never knows if server processed it
```

#### ④ Temporal Failure (Performance Failure)
> "The node responds, but too slowly — outside the expected time window."

- The node is alive and correct, but violates timing assumptions
- **Real world:** GC pause, heavy DB query, CPU contention, network congestion
- **Handling:** Timeouts, circuit breakers, bulkheads

**Circuit Breaker Pattern:**
```
CLOSED (normal) → too many timeouts → OPEN (reject all requests)
     ↑                                        ↓
HALF-OPEN (test a few requests) ← after timeout period
```

#### ⑤ Byzantine Failure
> "The node behaves arbitrarily — it can lie, send corrupted data, or act maliciously."

- Node may send different values to different peers
- **Hardest to handle** — you cannot trust the node's responses
- **Real world:** Hardware bit-flip, malicious node, compromised server
- **Handling:** BFT consensus algorithms, checksums, cryptographic signatures
- **Used in:** Blockchain (Bitcoin, Ethereum), aerospace systems

> 📌 Most internal distributed systems do NOT defend against Byzantine failures — they assume crash failures. Byzantine defense is expensive. Blockchains need it because nodes are untrusted.

### 4.3 Failure Model Summary Table

| Model | Node State | Detectable? | Real-World Example | Complexity |
|--|--|--|--|--|
| Fail-Stop | Dead, silent | Easy (heartbeat) | Server power loss | Low |
| Crash | Dead, silent | Hard (timeout) | Process crash | Medium |
| Omission | Alive, drops msgs | Hard | Network packet loss | Medium |
| Temporal | Alive, too slow | Via timeout | GC pause, DB overload | Medium |
| Byzantine | Alive, arbitrary | Very hard | Corrupted hardware, malicious node | Very High |

---

## 5. CAP THEOREM

### 5.1 What Is CAP?

CAP Theorem (Brewer's Theorem, 2000) states:

> **A distributed system can guarantee at most 2 of these 3 properties simultaneously:**
>
> - **C — Consistency:** Every read returns the most recent write (or an error)
> - **A — Availability:** Every request receives a response (not an error), though it may be stale
> - **P — Partition Tolerance:** The system continues to operate even when network partitions occur

### 5.2 The Real Insight: P Is Not Optional

**Network partitions WILL happen.** The real choice is:

> **When a partition occurs, do you sacrifice Consistency or Availability?**

**CP System** — Choose Consistency over Availability
- During a partition: reject requests rather than return stale data
- **Examples:** HBase, Zookeeper, etcd, PostgreSQL with synchronous replication
- **Use when:** Money, inventory, healthcare — wrong data is worse than no data

**AP System** — Choose Availability over Consistency
- During a partition: return potentially stale data rather than an error
- **Examples:** Cassandra, DynamoDB (default), CouchDB
- **Use when:** Social media, search, recommendations — stale data is acceptable

### 5.3 PACELC — The More Complete Model

CAP only talks about partitions. PACELC adds the normal case:

> **If Partition → (C or A). Else (no partition) → (Latency or C)**

- Low latency = don't wait for all replicas → eventual consistency
- High consistency = wait for all replicas → higher latency

| System | Partition | Normal |
|--|--|--|
| DynamoDB | PA | EL (eventual, low latency) |
| Zookeeper | PC | EC (strong consistency) |
| Cassandra (default) | PA | EL |
| MySQL Master-Slave | PC | EC |

### 5.4 CAP in Real Interview Questions

**Q: Design a bank transaction system.** → CP (double-spending is worse than an error)  
**Q: Design a social media feed.** → AP (stale feed is fine, downtime is not)  
**Q: Design a distributed lock.** → CP (two nodes must not both think they hold the lock)

---

## 6. PAINTING A SOFTWARE SYSTEM — CONNECTING THE DOTS

Every modern backend system has these layers:

```
[Client: browser / mobile app]
          |
          | HTTP / WebSocket / gRPC
          |
[API Gateway / Reverse Proxy (Nginx, AWS ALB)]
          |
     [Load Balancer]
       /    |    \
[Service A] [Service B] [Service C]   ← stateless application servers
    |           |           |
[Cache Layer: Redis]
    |           |           |
[Message Queue: Kafka / RabbitMQ]     ← async decoupling
    |           |           |
[Database Layer: PostgreSQL / MongoDB / Cassandra]
    |
[Object Storage: S3]  →  [CDN: CloudFront]
```

**Stateless vs Stateful — The Key Design Principle**

- **Stateless servers:** No session stored on disk. Any server handles any request. Horizontally scalable. ← What you want for APIs.
- **Stateful servers:** Must remember client between requests (sticky sessions). Harder to scale. Example: WebSocket connections.

---

## 7. KEY NOTES / MEMORY ANCHORS

```
🔑 OSI layers 4 and 7 are where most system design decisions live.
🔑 TCP = reliable, ordered, slower. UDP = fast, unreliable, no ordering.
🔑 A socket = IP + port. A connection = two sockets talking.
🔑 Consistency spectrum: Strict > Sequential > Causal > Eventual
🔑 Eventual consistency ≠ broken — most of the internet runs on it.
🔑 Byzantine = lying node. Crash = silent node. Omission = dropping messages.
🔑 CAP: You can't have C, A, AND P simultaneously. Choose CP or AP.
🔑 P (Partition Tolerance) is not optional in real distributed systems.
🔑 PACELC adds the Latency dimension to CAP — even without partitions, tradeoffs exist.
🔑 Stateless servers = horizontally scalable. Keep state out of your application tier.
```

---

## 8. WHAT'S CHALLENGING TO LEARN & USE

1. **CAP feels theoretical** until you debug a real distributed failure. The "aha" moment comes when you see a partition happen in production.
2. **Consistency models are a spectrum**, not 4 discrete boxes. Systems like DynamoDB let you configure per-request (`ConsistentRead: true`).
3. **Byzantine failures are hard to reason about** — we're trained to assume nodes are honest.
4. **The CAP theorem is often misquoted.** People say "pick 2 of 3" but forget P is mandatory.
5. **Networking abstractions leak.** Reverse proxies, DNS caching, TCP keep-alive all have edge cases that bite in production.

---

## 9. USE CASES — WHERE THIS IS REALLY USED

| Concept | Real System | How |
|--|--|--|
| Eventual Consistency | Amazon shopping cart | DynamoDB, accepts stale reads |
| Strong Consistency | Bank ledger | PostgreSQL synchronous replication |
| Causal Consistency | Facebook comments | Comments appear after the post they reply to |
| Byzantine Fault Tolerance | Bitcoin blockchain | Proof-of-Work consensus |
| Circuit Breaker | Netflix Hystrix | Stops cascading failures between microservices |
| Omission failure handling | Kafka | Persistent queue absorbs dropped messages |
| Fail-stop detection | Kubernetes | Liveness probes restart dead pods |
| CAP CP choice | etcd (K8s config store) | Rejects writes during partition |
| CAP AP choice | Cassandra | Returns stale reads during partition |
| UDP-based comm | Zoom, Discord | Real-time audio/video (latency > reliability) |

---

## 10. BEST PRACTICES

1. **Design for failure, not uptime.** Assume every component will fail. Use retries, timeouts, circuit breakers.
2. **Make operations idempotent** so retries don't cause double-processing.
3. **Choose consistency based on business requirements**, not personal preference.
4. **Use timeouts everywhere.** Never make a remote call without a timeout.
5. **Prefer stateless services.** Push state to a dedicated store (DB, Redis, S3).
6. **Implement health checks** at every layer so failures are detected quickly.
7. **Put a message queue between services** if they have different scaling needs.
8. **Never assume the network is reliable.** Treat network calls like disk reads — they can fail.

---

## 11. HANDS-ON EXERCISES

### Exercise 1 — TCP Server + Client
```python
# tcp_server.py
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind(('localhost', 9000))
s.listen(1)
print('TCP server listening on 9000')
conn, addr = s.accept()
data = conn.recv(1024)
print(f'Received: {data}')
conn.send(b'Hello from TCP server')
conn.close()
```
```python
# tcp_client.py
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('localhost', 9000))
s.send(b'Hello TCP')
print(s.recv(1024))
s.close()
```

### Exercise 2 — UDP Server + Client (No Handshake)
```python
# udp_server.py
import socket
server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server.bind(('localhost', 9001))
print("UDP server listening on 9001")
data, addr = server.recvfrom(1024)
print(f"Received from {addr}: {data}")
server.sendto(b"Hello from UDP", addr)
```
```python
# udp_client.py
import socket
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
client.sendto(b"Hello UDP", ('localhost', 9001))
data, _ = client.recvfrom(1024)
print(data)
```
**Observe:** Kill the UDP server mid-test — the client doesn't know or get an error.

### Exercise 3 — Simulate Eventual Consistency
```python
import time, threading

node_a = {"x": 0}
node_b = {"x": 0}

def write_to_a(value):
    node_a["x"] = value
    print(f"[{time.time():.2f}] Write x={value} to node A")
    threading.Timer(2.0, lambda: node_b.update({"x": value})).start()

def read_from_b():
    print(f"[{time.time():.2f}] Read from node B: x={node_b['x']}")

write_to_a(42)
time.sleep(0.1)
read_from_b()   # → 0  (STALE — eventual consistency in action)
time.sleep(2.5)
read_from_b()   # → 42 (converged)
```

### Exercise 4 — Circuit Breaker
```python
import time

class CircuitBreaker:
    def __init__(self, failure_threshold=3, timeout=10):
        self.failures = 0
        self.state = "CLOSED"
        self.threshold = failure_threshold
        self.timeout = timeout
        self.opened_at = None

    def call(self, func, *args):
        if self.state == "OPEN":
            if time.time() - self.opened_at > self.timeout:
                self.state = "HALF-OPEN"
                print("Circuit HALF-OPEN — testing...")
            else:
                raise Exception("Circuit OPEN — request rejected")
        try:
            result = func(*args)
            self.failures = 0
            self.state = "CLOSED"
            return result
        except Exception as e:
            self.failures += 1
            if self.failures >= self.threshold:
                self.state = "OPEN"
                self.opened_at = time.time()
                print(f"Circuit OPENED after {self.failures} failures")
            raise e

cb = CircuitBreaker(failure_threshold=3)

def flaky_service():
    raise ConnectionError("Service down")

for i in range(6):
    try:
        cb.call(flaky_service)
    except Exception as e:
        print(f"Request {i+1}: {e}")
    time.sleep(0.5)
```

### Exercise 5 — CAP Thought Experiment
```
[Node A] ←--- PARTITION ---→ [Node B]

Client writes key="balance", value=1000 to Node A
Another client reads key="balance" from Node B

CP System: Node B returns ERROR (refuses stale data)
AP System: Node B returns 500 (old balance — stale but available)
```

**Answer for yourself:**
- ATM withdrawal → CP or AP?
- Twitter follower count → CP or AP?
- Hospital patient record → CP or AP?
- Game leaderboard → CP or AP?

---

## 12. PROS & CONS

### AP Systems (Cassandra, DynamoDB)
| Pros | Cons |
|--|--|
| Always available during partitions | May return stale data |
| Low latency reads | Developer handles conflict resolution |
| Horizontally scalable | Complex app-level consistency logic |

### CP Systems (Zookeeper, etcd, PostgreSQL sync)
| Pros | Cons |
|--|--|
| Guaranteed consistent reads | Rejects requests during partitions |
| Simpler application logic | Higher latency (waits for all replicas) |
| Easier to reason about | Lower availability |

### TCP vs UDP
| | TCP | UDP |
|--|--|--|
| Pros | Reliable, ordered, automatic loss handling | Very low latency, no overhead |
| Cons | Slower, handshake overhead | No guarantees, packets can be lost/reordered |

---

## 13. REFERENCES

### Official Docs & Papers
- [CAP Theorem — Eric Brewer's original paper (2000)](https://doi.org/10.1145/343477.343502)
- [Amazon DynamoDB — Consistency models](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Martin Kleppmann on PACELC](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
- [TCP RFC 793](https://tools.ietf.org/html/rfc793)
- [Cloudflare — OSI Model](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)

### Books
- 📘 **"Designing Data-Intensive Applications"** — Martin Kleppmann *(Ch. 5, 8, 9)*
- 📗 **"System Design Interview Vol 1"** — Alex Xu *(Ch. 1)*
- 📙 **"Computer Networks"** — Andrew Tanenbaum *(OSI, TCP/UDP deep dive)*
- 📕 **"Distributed Systems: Principles and Paradigms"** — Tanenbaum & Van Steen
- 📘 **"Release It!"** — Michael Nygard *(Circuit breaker, bulkhead patterns)*

### Real Projects
| Project | Concept | Where to look |
|--|--|--|
| [Apache Cassandra](https://github.com/apache/cassandra) | AP + eventual consistency | `docs/` → consistency levels |
| [etcd](https://github.com/etcd-io/etcd) | CP + Raft consensus | `raft/` package |
| [Netflix Hystrix](https://github.com/Netflix/Hystrix) | Circuit breaker | `hystrix-core/` |
| [Kubernetes](https://github.com/kubernetes/kubernetes) | Fail-stop detection | `pkg/kubelet/prober/` |
| [Amazon Dynamo Paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | AP design | Original paper |
| [Zookeeper](https://github.com/apache/zookeeper) | CP coordination | ZAB protocol |

---

## 14. INTERVIEW CHEAT SHEET

```
Q: What does eventual consistency mean?
A: All nodes will converge to the same value if no new writes happen.
   No timing guarantee — reads may return stale data temporarily.

Q: What is CAP theorem?
A: A distributed system can guarantee at most 2 of: Consistency,
   Availability, Partition Tolerance. Since partitions are unavoidable,
   the real choice is between CP and AP.

Q: When would you choose AP over CP?
A: When availability > accuracy. Social feeds, recommendations, DNS.

Q: What's a Byzantine failure?
A: A node behaves arbitrarily — may send incorrect/conflicting data.
   Requires BFT algorithms (like blockchain PoW) to handle.

Q: L4 vs L7 load balancing?
A: L4 routes based on IP/TCP. L7 routes based on HTTP headers/URL/cookies.

Q: What's a circuit breaker?
A: Stops sending requests to a failing service after N failures,
   allowing it time to recover. Prevents cascading failures.
```

---

> ✅ **Module SD-01 Complete.**  
> Next: [SD-02: Mathematics For System Design →](sd-02-mathematics-for-system-design.md)
