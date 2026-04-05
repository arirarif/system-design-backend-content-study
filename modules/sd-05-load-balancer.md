# SD-05: Load Balancer

> **Track:** System Design · **Module:** 05 of 18  
> **Navigation:** ← [SD-04: Rate Limiting](sd-04-rate-limiting.md) | [SD-06: AWS For Scaling](sd-06-aws-for-scaling.md) →

---

## 1. WHY Load Balancers Exist

**The core problem:**  
A single server has a ceiling — CPU, memory, network bandwidth, and open file descriptors are all finite. When traffic grows beyond that ceiling, one of two things happens: performance degrades, or the server crashes.

**What a load balancer does:**  
Sits in front of a pool of servers and distributes incoming requests across them so that no single server is overwhelmed. It's the **traffic cop** of distributed systems.

**Problems it solves beyond just distributing load:**

| Problem | How LB Solves It |
|---|---|
| Single server capacity limit | Spread requests across N servers |
| Single point of failure | If one server dies, LB routes around it |
| Rolling deployments | Drain one server, update it, bring it back |
| Geographic latency | Route users to nearest data center |
| SSL termination | Decrypt HTTPS once at LB, pass plain HTTP internally |
| Session persistence | "Sticky sessions" keep a user pinned to one server |
| Health checking | Remove unhealthy servers from the pool automatically |

**Mental model:**  
Think of a load balancer as a **smart post office router**. Letters (requests) arrive addressed to "example.com". The router knows there are 5 delivery trucks (servers) available, checks which ones are running, and decides which truck handles which letter — based on a routing rule (algorithm).

---

## 2. HOW A LOAD BALANCER ACTUALLY WORKS

### The Request Lifecycle

```
Browser → DNS → Load Balancer → Server Pool → Response
                     │
                     ├── Accepts TCP/TLS connection
                     ├── Reads request (Layer 4 or Layer 7)
                     ├── Selects a backend server (algorithm)
                     ├── Forwards request (or proxies it)
                     └── Returns response to client
```

### Layer 4 vs Layer 7 Load Balancing

This is one of the most important distinctions:

```
OSI Model:
┌─────────────────────────────────┐
│  Layer 7: Application (HTTP)    │ ← L7 LB sees URLs, headers, cookies
├─────────────────────────────────┤
│  Layer 6: Presentation (TLS)    │
├─────────────────────────────────┤
│  Layer 5: Session               │
├─────────────────────────────────┤
│  Layer 4: Transport (TCP/UDP)   │ ← L4 LB sees only IP + port
├─────────────────────────────────┤
│  Layer 3: Network (IP)          │
├─────────────────────────────────┤
│  Layer 2: Data Link (Ethernet)  │
└─────────────────────────────────┘
```

**Layer 4 Load Balancer:**
- Operates on TCP/UDP. Sees source IP, destination IP, and port only.
- Does **not** read the HTTP request body or headers.
- Extremely fast — just rewrites packet headers (NAT-based).
- Cannot make routing decisions based on URL, cookies, or content.
- Example: AWS Network Load Balancer (NLB), HAProxy in TCP mode.

```
Client → [L4 LB: "TCP port 443 → pick a server"] → Server A
                            ↑
              Doesn't know if it's GET /users or POST /orders
```

**Layer 7 Load Balancer:**
- Operates on HTTP/HTTPS. Fully terminates the connection and reads the request.
- Can route based on URL path, HTTP method, Host header, cookies, query params, request body.
- Supports SSL termination, HTTP/2, WebSocket upgrades, content-based routing.
- Slightly slower than L4 (parses HTTP), but vastly more capable.
- Example: AWS Application Load Balancer (ALB), Nginx, HAProxy in HTTP mode.

```
Client → [L7 LB reads request] → 
   GET /api/users → Server Pool A (API servers)
   GET /static/   → Server Pool B (CDN/static servers)
   POST /upload   → Server Pool C (heavy upload handlers)
```

**When to use which:**
- L4: TCP/UDP workloads, very high throughput, protocol-agnostic (MySQL, Redis, gRPC)
- L7: HTTP/HTTPS APIs, content-based routing, SSL termination, WebSockets

---

## 3. LOAD BALANCING ALGORITHMS

### 3.1 Round Robin

**How it works:** Requests are distributed to servers in a circular sequence.

```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A  (cycle restarts)
Request 5 → Server B
...
```

**Code:**
```javascript
class RoundRobinBalancer {
  constructor(servers) {
    this.servers = servers;
    this.index = 0;
  }

  next() {
    const server = this.servers[this.index];
    this.index = (this.index + 1) % this.servers.length;
    return server;
  }
}

const lb = new RoundRobinBalancer(['server-a:3001', 'server-b:3002', 'server-c:3003']);
console.log(lb.next()); // server-a:3001
console.log(lb.next()); // server-b:3002
console.log(lb.next()); // server-c:3003
console.log(lb.next()); // server-a:3001 (wraps)
```

**Problem:** Assumes all servers are identical AND all requests take the same time. If Server A is slow (memory pressure) and Server B is fast, round-robin still sends them equal load → Server A backs up.

**Best for:** Homogeneous server fleets with uniform request sizes.

---

### 3.2 Weighted Round Robin

**How it works:** Servers get assigned a weight. Higher-weight servers receive proportionally more requests.

```
Server A: weight=3  → gets 3 of every 6 requests
Server B: weight=2  → gets 2 of every 6 requests
Server C: weight=1  → gets 1 of every 6 requests

Sequence: A A A B B C  A A A B B C ...
```

**Use case:** Heterogeneous fleets — your new servers have 2× the RAM/CPU of old ones. Gradually migrate by weighting new servers higher during rollouts.

```javascript
class WeightedRoundRobin {
  constructor(servers) {
    // servers = [{ host, weight }]
    this.pool = [];
    for (const { host, weight } of servers) {
      for (let i = 0; i < weight; i++) this.pool.push(host);
    }
    this.index = 0;
  }

  next() {
    const server = this.pool[this.index];
    this.index = (this.index + 1) % this.pool.length;
    return server;
  }
}

const lb = new WeightedRoundRobin([
  { host: 'server-a', weight: 3 },
  { host: 'server-b', weight: 2 },
  { host: 'server-c', weight: 1 },
]);
```

---

### 3.3 Least Connections

**How it works:** New requests are sent to the server with the fewest **active** connections at that moment.

```
State at a given moment:
  Server A: 45 active connections
  Server B: 12 active connections  ← NEW REQUEST GOES HERE
  Server C: 38 active connections
```

**Why this is smart:** Naturally accounts for slow requests. If Server A is processing a 10-second DB query, it accumulates connections and gets fewer new requests until it catches up.

**Code:**
```javascript
class LeastConnectionsBalancer {
  constructor(servers) {
    this.servers = servers.map(host => ({ host, connections: 0 }));
  }

  acquire() {
    const server = this.servers.reduce((min, s) =>
      s.connections < min.connections ? s : min
    );
    server.connections++;
    return server;
  }

  release(server) {
    server.connections = Math.max(0, server.connections - 1);
  }
}

const lb = new LeastConnectionsBalancer(['server-a', 'server-b', 'server-c']);

// Simulate a request
const server = lb.acquire();
console.log(`Routing to: ${server.host}`);
// ... request completes
lb.release(server);
```

**Best for:** Workloads with variable request durations (WebSocket servers, long-polling, file uploads, video transcoding). Used when some requests are much heavier than others.

---

### 3.4 Least Response Time

Like Least Connections but also factors in the **average response time** of each server.

```
Score = active_connections × avg_response_time_ms

Server A: 5 connections × 200ms = 1000  
Server B: 10 connections × 80ms = 800   ← WINNER (lower score)
Server C: 3 connections × 400ms = 1200
```

Best for: when servers have different hardware profiles and response latency varies.

---

### 3.5 IP Hash (Sticky by Source IP)

**How it works:** Hash the client's IP address to a consistent server. The same client always goes to the same server.

```
hash("192.168.1.10") % 3 = 1 → always Server B
hash("10.0.0.55")    % 3 = 0 → always Server A
hash("172.16.0.3")   % 3 = 2 → always Server C
```

**Code:**
```javascript
function ipHash(ip, serverCount) {
  // Simple djb2 hash
  let hash = 5381;
  for (const char of ip) {
    hash = ((hash << 5) + hash) + char.charCodeAt(0);
    hash = hash & hash; // convert to 32-bit int
  }
  return Math.abs(hash) % serverCount;
}

const servers = ['server-a', 'server-b', 'server-c'];
const clientIp = '192.168.1.10';
const target = servers[ipHash(clientIp, servers.length)];
console.log(`IP ${clientIp} → ${target}`); // always same server
```

**Use case:** Stateful applications where session data is stored in-process (not in Redis). The same user keeps hitting the same server = their session is found.

**Problem:** If you add/remove a server, the hash changes for (almost) all clients — they all get rerouted and lose their sessions. Consistent hashing solves this.

---

### 3.6 Consistent Hashing

**The problem with regular IP hash:** Adding/removing servers re-maps ~(N-1)/N = most existing keys.

**Consistent hashing:** Place both servers and keys on a circular "ring". A key is served by the first server clockwise from it. Adding/removing a server only affects keys in one arc of the ring.

```
          0°
          ▲
          │
    S3    │    S1
  270° ───┼─── 90°
          │
          │  S2
         180°

Key K1 at 45°  → first server clockwise = S1
Key K2 at 200° → first server clockwise = S3 (wraps around)
Key K3 at 100° → first server clockwise = S2
```

**Adding Server S4 at 130°:** Only K3 (between S2 and S4) remaps. K1 and K2 are unchanged.

**Used by:** Amazon DynamoDB, Apache Cassandra, Memcached, CDNs.

---

### Algorithm Comparison

| Algorithm | State Needed | Handles Heterogeneous? | Sticky? | Best For |
|---|---|---|---|---|
| Round Robin | Counter (O(1)) | No | No | Uniform, stateless APIs |
| Weighted Round Robin | Counter (O(1)) | Yes | No | Mixed-hardware fleets |
| Least Connections | Active conn count | Yes | No | Variable request duration |
| Least Response Time | Conn count + latency | Yes | No | Heterogeneous hardware |
| IP Hash | None (stateless) | No | Yes (by IP) | Stateful apps, no Redis |
| Consistent Hash | Ring structure | No | Yes (by key) | Caches, distributed stores |

---

## 4. HEALTH CHECKING

A load balancer is only as good as its knowledge of which servers are alive. Without health checks, it will keep routing to dead servers.

### Passive Health Checks
The LB watches live traffic. If a server returns 5xx errors or times out, it gets marked unhealthy.

- Pro: zero extra requests, no overhead
- Con: you don't detect failures until real traffic hits them

### Active Health Checks
The LB periodically sends synthetic requests to each server (e.g., GET /health every 5 seconds). If the server doesn't respond with 200, it's removed from the pool.

```
LB                     Server Pool
│                       │
│── GET /health ───────▶│  Server A  → 200 OK ✅
│── GET /health ───────▶│  Server B  → timeout ❌ → mark unhealthy
│── GET /health ───────▶│  Server C  → 200 OK ✅
│
│  Pool: [Server A, Server C]  (Server B removed)
│
│  (After 3 consecutive 200s from Server B)
│── Server B re-added to pool
```

**Nginx health check config:**
```nginx
upstream backend {
    server server-a:3000;
    server server-b:3000;
    server server-c:3000;

    # Passive: mark unhealthy after 3 failures, re-check after 30s
    server server-a:3000 max_fails=3 fail_timeout=30s;
}

# Active health checks (Nginx Plus / OpenResty):
# health_check interval=5s fails=3 passes=2 uri=/health;
```

**Express health endpoint (what servers expose):**
```javascript
// Always respond quickly — health checks must be fast
app.get('/health', async (req, res) => {
  try {
    // Check critical dependencies
    await db.query('SELECT 1');  // DB reachable?
    res.status(200).json({
      status: 'healthy',
      uptime: process.uptime(),
      timestamp: new Date().toISOString()
    });
  } catch (err) {
    // Return 503 — LB will remove this server from pool
    res.status(503).json({ status: 'unhealthy', error: err.message });
  }
});
```

**Health check tiers:**
1. **Shallow** (`/ping`) — just "is the process running?" Returns 200 immediately.
2. **Deep** (`/health`) — checks DB, cache, upstream services. Returns 503 if any are down.
3. **Readiness** (`/ready`) — Kubernetes pattern: "am I ready to receive traffic?" (different from liveness).

---

## 5. SSL TERMINATION

**Problem:** Decrypting HTTPS is CPU-expensive. If every server had to do TLS handshakes, it wastes application server CPU on crypto.

**Solution:** The load balancer terminates TLS. It decrypts traffic once, then forwards plain HTTP internally (the internal network is trusted).

```
Client ──── HTTPS (TLS) ────▶ [Load Balancer] ──── HTTP ────▶ Server A
                    ↑                                              ↑
              encrypt/decrypt                              plain text
              happens here                              (trust the LAN)
```

**Benefits:**
- Application servers don't need TLS certificates
- TLS offloading cards can accelerate crypto at the LB
- Centralized certificate management (one place to renew certs)
- Simpler debugging (plain HTTP in internal logs)

**Trade-off:** Traffic inside your datacenter is unencrypted. For regulated industries (finance, healthcare), you may need end-to-end TLS (mTLS between LB and servers).

**Nginx SSL termination:**
```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/ssl/certs/api.example.com.crt;
    ssl_certificate_key /etc/ssl/private/api.example.com.key;

    # Modern TLS only — no TLS 1.0/1.1
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers off;

    # Session tickets for TLS resumption (performance)
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    location / {
        # Forward to backend as plain HTTP
        proxy_pass http://backend;
        proxy_set_header X-Forwarded-Proto https;  # tell backend original scheme
        proxy_set_header X-Real-IP $remote_addr;   # tell backend real client IP
        proxy_set_header Host $host;
    }
}

upstream backend {
    server server-a:3000;
    server server-b:3000;
    server server-c:3000;
}
```

---

## 6. SESSION PERSISTENCE (STICKY SESSIONS)

**Problem:** Some apps store user state in server memory (in-process sessions). If request 1 lands on Server A (session created there) and request 2 lands on Server B (session not there), the user is "logged out."

**Solution options (in order of preference):**

### Option A — Externalize State (Best Practice ✅)
Store sessions in Redis. Any server can serve any request. No stickiness needed.

```
Server A ──▶ Redis (session store) ◀── Server B
                   ↑
         sessions stored here, not in-process
```

### Option B — Cookie-Based Sticky Sessions
LB sets a cookie on the first response. Subsequent requests include the cookie; LB routes to the same server.

```nginx
upstream backend {
    ip_hash;  # sticky by IP (simpler)
    server server-a:3000;
    server server-b:3000;
}

# OR with cookie-based stickiness (Nginx Plus):
# sticky cookie srv_id expires=1h domain=.example.com path=/;
```

### Option C — IP Hash Sticky Sessions
As described in §3.5 — same IP always routes to same server.

**Why sticky sessions are a code smell:**
- Server restarts lose all sessions → users get logged out
- You can't scale horizontally freely (certain servers get overloaded)
- Rolling deployments become dangerous (draining a server logs out all its users)

**The rule:** Design for statelessness. Push state to Redis, a database, or JWTs. If you're using sticky sessions, it's usually a technical debt flag.

---

## 7. NGINX AS A LOAD BALANCER — FULL CONFIGURATION

```nginx
# /etc/nginx/nginx.conf

worker_processes auto;  # one worker per CPU core

events {
    worker_connections 1024;  # max concurrent connections per worker
}

http {
    # Define the server pool
    upstream api_servers {
        # Algorithm: least connections (better than default round-robin for APIs)
        least_conn;

        server server-a:3000 weight=3;  # newer, bigger server
        server server-b:3000 weight=2;
        server server-c:3000 weight=1;

        # Passive health check: 3 failures in 30s → mark down, retry after 30s
        server server-a:3000 max_fails=3 fail_timeout=30s;

        # Keep idle upstream connections open (connection pooling)
        keepalive 32;
    }

    # Rate limiting zone (shared with load balancer)
    limit_req_zone $binary_remote_addr zone=api_zone:10m rate=100r/s;

    server {
        listen 80;
        # Redirect all HTTP to HTTPS
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name api.example.com;

        ssl_certificate     /etc/ssl/api.example.com.crt;
        ssl_certificate_key /etc/ssl/api.example.com.key;
        ssl_protocols       TLSv1.2 TLSv1.3;

        # Compression
        gzip on;
        gzip_types application/json text/plain text/css;

        location /api/ {
            # Rate limit
            limit_req zone=api_zone burst=50 nodelay;

            # Proxy to upstream pool
            proxy_pass         http://api_servers;
            proxy_http_version 1.1;

            # Required for keepalive upstream connections
            proxy_set_header   Connection "";

            # Pass real client info to backend
            proxy_set_header   Host              $host;
            proxy_set_header   X-Real-IP         $remote_addr;
            proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header   X-Forwarded-Proto $scheme;

            # Timeouts
            proxy_connect_timeout 5s;
            proxy_send_timeout    60s;
            proxy_read_timeout    60s;
        }

        location /health {
            # Expose LB-level health (not proxied, handled by nginx itself)
            access_log off;
            return 200 '{"status":"ok"}';
            add_header Content-Type application/json;
        }
    }
}
```

---

## 8. AWS LOAD BALANCERS — THE THREE TYPES

AWS offers three distinct load balancers:

### Application Load Balancer (ALB) — Layer 7
- HTTP/HTTPS aware
- Routes by path (`/api/*` → service A, `/admin/*` → service B)
- Routes by hostname (`api.example.com` → service A, `admin.example.com` → service B)
- Supports WebSockets and HTTP/2
- Integrates with WAF (web application firewall)
- **Best for:** Microservices, HTTP APIs, ECS/EKS

### Network Load Balancer (NLB) — Layer 4
- TCP/UDP/TLS
- Extremely high throughput (millions of requests/second)
- Ultra-low latency (~microseconds)
- Static IP address per AZ (important for IP whitelisting)
- **Best for:** TCP workloads, game servers, IoT, financial systems requiring static IPs

### Classic Load Balancer (CLB) — Legacy
- Both L4 and L7, but less capable than ALB/NLB
- Being phased out (avoid for new projects)

```
ALB Routing Example:

Listener: HTTPS :443
Rules (evaluated top to bottom):
  1. IF path = /api/*       → Target Group: API servers (port 3000)
  2. IF path = /admin/*     → Target Group: Admin servers (port 4000)
  3. IF host = ws.example.com → Target Group: WebSocket servers
  4. Default               → Target Group: Frontend servers (port 80)
```

---

## 9. GLOBAL SERVER LOAD BALANCING (GSLB) — Geographic Routing

When you operate in multiple regions, you need to route users to the nearest/healthiest region. This is done at the **DNS level**.

```
User in Tokyo ──DNS query──▶ "api.example.com"
                                    │
                              Amazon Route 53
                              (or Cloudflare)
                                    │
                      ┌─────────────┴─────────────┐
                      │                           │
               ap-northeast-1               us-east-1
               (Tokyo region)            (Virginia region)
               Latency: 12ms             Latency: 180ms
                      │
              Route 53 returns Tokyo IP
```

**DNS-based GSLB policies:**
- **Latency-based:** return the IP of the region with lowest measured latency to the user
- **Geolocation:** route based on user's country/continent (GDPR compliance — keep EU users in EU)
- **Weighted:** send 10% of traffic to a new region (canary deployment at global scale)
- **Failover:** primary region serves traffic; if it fails health check, DNS switches to secondary

---

## 10. LOAD BALANCER PATTERNS

### Active-Active
All servers receive traffic simultaneously. Full utilization.
```
          ┌── Server A (100%)
Client ──▶├── Server B (100%)
          └── Server C (100%)
```

### Active-Passive (Hot Standby)
Primary servers handle traffic; standby servers sit idle until a primary fails.
```
          ┌── Server A (active, 100%)
Client ──▶├── Server B (active, 100%)
          └── Server C (standby, 0%) ← only activates if A or B fails
```

### Connection Draining (Graceful Shutdown)
Before taking a server offline (deployment, maintenance), tell the LB to stop sending new requests to it but allow existing connections to complete.

```
Step 1: Mark server as "draining" in LB
        → LB stops routing NEW requests to it
        → LB continues serving existing connections

Step 2: Wait for existing connections to finish (drain timeout: 30-300s)
        → Server handles its remaining requests to completion

Step 3: Server count reaches 0
        → Safe to shut down / deploy / restart
```

```bash
# AWS ALB: deregister target with connection draining
aws elbv2 deregister-targets \
  --target-group-arn arn:aws:elasticloadbalancing:... \
  --targets Id=i-0abc123,Port=3000

# The target stays "draining" state for deregistration_delay (default 300s)
# before being fully removed
```

---

## 11. 🔑 KEY NOTES / MEMORY ANCHORS

- **L4 = fast, dumb; L7 = smart, content-aware.** L4 sees IP+port only. L7 reads HTTP headers/URL.
- **Round Robin + Least Connections** are the two most common algorithms. Use Least Connections for variable-duration requests.
- **Health checks are mandatory** — without them, LB keeps routing to dead servers. `/health` endpoint should check real dependencies.
- **SSL termination at the LB** = one cert to manage, CPU offloaded from app servers, simpler internal network.
- **Sticky sessions = code smell** — if your app needs them, you should be storing sessions in Redis instead.
- **Connection draining** is how you do zero-downtime deployments — drain, then restart.
- **X-Forwarded-For** header carries the real client IP after it passes through the LB. Your app should read this, not `req.socket.remoteAddress` (which would be the LB's IP).
- **ALB = HTTP/HTTPS/WebSocket; NLB = TCP/UDP, high throughput.** AWS chose based on what L layer matters.
- **Consistent hashing** is used in caches and databases to minimize remapping when nodes are added/removed.
- **GSLB works at DNS level** — Route 53, Cloudflare, etc. resolve to different IPs based on latency/geo.
- **Two-layer load balancing** is common: external LB (Nginx/ALB) handles internet traffic; internal LB (service mesh) handles microservice-to-microservice traffic.

---

## 12. WHAT'S CHALLENGING

1. **The LB becomes a single point of failure** — your load balancer is now the most critical component. Solution: run two LBs in active-active or active-passive with a floating IP (keepalived, or use a managed service like AWS ALB).

2. **Logging real client IPs** — after SSL termination and proxying, `req.ip` in your backend shows the LB's IP. You must configure `X-Forwarded-For` header parsing and trust it only from known LB IP ranges (avoid IP spoofing).

3. **WebSocket load balancing** — WebSockets maintain long-lived TCP connections. Round-robin and least-connections work, but once a WebSocket upgrade happens, the connection is pinned to one server. If that server dies, the client must reconnect. Design WebSocket handlers to be stateless (state in Redis pub/sub).

4. **Health check false positives** — a `/health` that pings the DB adds DB load from every LB across every AZ. Use lightweight checks intelligently; not every request needs a full deep check.

5. **Thundering herd after recovery** — when a server comes back online after being unhealthy, the LB might immediately flood it with all the backlogged connections. Solution: slow-start (gradually ramp up traffic to a recovered server).

6. **Hot spots with IP hash** — popular IPs (enterprise proxies, mobile carrier NAT IPs) representing thousands of users all hash to the same server → uneven load. IP hash looks good in theory but often fails in practice.

7. **mTLS (mutual TLS)** — in zero-trust architectures, not only does the client verify the server cert, but the server also verifies the client cert. LBs must pass the client cert to backends or verify it themselves. This is complex to configure correctly.

---

## 13. USE CASES (Real Companies)

| Company | Load Balancing Approach |
|---|---|
| **Netflix** | Multi-tier: AWS ELB at edge, Zuul (their own L7 LB) internally, Eureka for service discovery. Zuul is open-source. |
| **Facebook/Meta** | Katran (L4, XDP/eBPF-based, open-source) at edge, Proxygen (L7 HTTP) internally. Handles millions of req/sec per host. |
| **Google** | Maglev (L4, consistent hashing, described in a famous 2016 paper) for frontend. gRPC load balancing via Envoy sidecars internally. |
| **Cloudflare** | Anycast routing at DNS level: same IP is advertised globally, BGP routes users to closest PoP. Each PoP runs L7 LBs. |
| **GitHub** | HAProxy for API tier, Nginx for static assets. Active health checks via GitHub's own Smocker. |
| **Uber** | NGINX + Envoy sidecar (service mesh). Per-route rate limiting + circuit breakers at the proxy layer. |

---

## 14. BEST PRACTICES

1. **Never put the LB itself as a single point of failure** — use managed LBs (AWS ALB/NLB) or run two in active-active with keepalived for self-hosted setups.

2. **Use Least Connections for API workloads**, not Round Robin — request durations vary, and LC naturally adapts.

3. **Always implement a `/health` endpoint** — make it check real upstream dependencies (DB, cache). Return 503 if any critical dependency is down. Keep it lightweight (target < 10ms).

4. **Configure connection draining before shutting down servers** — otherwise you'll see errors during deployments.

5. **Strip or validate `X-Forwarded-For`** — never trust this header from untrusted sources. Only strip/overwrite it at your LB and have your backend trust it unconditionally.

6. **Set proper timeouts** — both on the LB (proxy_read_timeout) and on the backend. Mismatched timeouts cause mysterious disconnections.

7. **Enable keepalive upstream connections** — without keepalive, the LB creates a new TCP connection to the backend for every request. With keepalive, it reuses them. Dramatically reduces latency.

8. **Externalize session state (use Redis)** — don't rely on sticky sessions. Design backends to be stateless; put state in Redis.

9. **Log with correlation IDs** — inject a unique `X-Request-ID` header at the LB. All backend services log it. This makes distributed traces possible.

10. **Use slow-start after service recovery** — gradually ramp up traffic to a server that just came back from failure (Nginx: `slow_start=30s`). Prevents thundering herd.

---

## 15. HANDS-ON EXERCISES

### Exercise 1 — Build a Simple HTTP Load Balancer in Node.js

```javascript
// simple-lb.js
// A minimal HTTP load balancer from scratch
// Run: node simple-lb.js
// Then: curl http://localhost:8080 (multiple times)

const http = require('http');

const backends = [
  { host: 'localhost', port: 3001 },
  { host: 'localhost', port: 3002 },
  { host: 'localhost', port: 3003 },
].map(b => ({ ...b, connections: 0 }));

// Algorithm: Least Connections
function pickServer() {
  return backends.reduce((min, s) => s.connections < min.connections ? s : min);
}

const lb = http.createServer((req, res) => {
  const server = pickServer();
  server.connections++;

  const options = {
    hostname: server.host,
    port: server.port,
    path: req.url,
    method: req.method,
    headers: {
      ...req.headers,
      'X-Forwarded-For': req.socket.remoteAddress,
      'X-Real-IP': req.socket.remoteAddress,
    }
  };

  const proxy = http.request(options, (backendRes) => {
    res.writeHead(backendRes.statusCode, backendRes.headers);
    backendRes.pipe(res);
  });

  proxy.on('error', (err) => {
    server.connections--;
    console.error(`Backend ${server.port} error:`, err.message);
    res.writeHead(502);
    res.end('Bad Gateway');
  });

  proxy.on('close', () => {
    server.connections--;
  });

  req.pipe(proxy);
});

lb.listen(8080, () => {
  console.log('Load balancer on :8080');
  console.log('Backends:', backends.map(b => b.port));
});

// Start mock backend servers
for (const { port } of backends) {
  http.createServer((req, res) => {
    // Simulate variable response time (real servers do this)
    const delay = Math.random() * 100;
    setTimeout(() => {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ server: port, url: req.url, delay: Math.round(delay) }));
    }, delay);
  }).listen(port, () => console.log(`Backend :${port} started`));
}
```

Test it:
```bash
# Fire 20 requests and see which backends get them
for i in {1..20}; do curl -s http://localhost:8080 | python3 -m json.tool; done
```

---

### Exercise 2 — Consistent Hashing from Scratch

```javascript
// consistent-hash.js
// Demonstrates that adding a node only remaps a fraction of keys

class ConsistentHashRing {
  constructor(virtualNodes = 150) {
    this.virtualNodes = virtualNodes; // more = more even distribution
    this.ring = new Map();  // position -> serverName
    this.sortedKeys = [];
  }

  // Simple hash: maps string to 0–(2^32-1)
  _hash(str) {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      hash = (Math.imul(31, hash) + str.charCodeAt(i)) | 0;
    }
    return Math.abs(hash);
  }

  addServer(name) {
    for (let i = 0; i < this.virtualNodes; i++) {
      const key = this._hash(`${name}:vn${i}`);
      this.ring.set(key, name);
    }
    this.sortedKeys = [...this.ring.keys()].sort((a, b) => a - b);
  }

  removeServer(name) {
    for (let i = 0; i < this.virtualNodes; i++) {
      this.ring.delete(this._hash(`${name}:vn${i}`));
    }
    this.sortedKeys = [...this.ring.keys()].sort((a, b) => a - b);
  }

  getServer(key) {
    if (this.ring.size === 0) return null;
    const hash = this._hash(key);
    // Find first ring position >= hash (clockwise)
    for (const pos of this.sortedKeys) {
      if (hash <= pos) return this.ring.get(pos);
    }
    // Wrap around: return first server on the ring
    return this.ring.get(this.sortedKeys[0]);
  }
}

// Test: measure remapping when adding a server
const ring = new ConsistentHashRing(150);
ring.addServer('server-a');
ring.addServer('server-b');
ring.addServer('server-c');

// Map 1000 keys to servers
const keys = Array.from({ length: 1000 }, (_, i) => `user:${i}`);
const before = new Map(keys.map(k => [k, ring.getServer(k)]));

// Add a new server
ring.addServer('server-d');

const after = new Map(keys.map(k => [k, ring.getServer(k)]));

// Count how many keys remapped
const remapped = keys.filter(k => before.get(k) !== after.get(k)).length;
console.log(`Keys remapped after adding server-d: ${remapped}/1000 (${(remapped/10).toFixed(1)}%)`);
console.log(`Expected ~25% (1/4 of keys should move to the new server)`);

// Distribution check
const dist = {};
for (const k of keys) {
  const s = after.get(k);
  dist[s] = (dist[s] || 0) + 1;
}
console.log('\nKey distribution:', dist);
```

---

### Exercise 3 — Round Robin vs Least Connections Comparison

```javascript
// algorithm-comparison.js
// Simulate both algorithms under variable load and compare max server load

function simulateRoundRobin(requests) {
  const servers = [{ name: 'A', load: 0 }, { name: 'B', load: 0 }, { name: 'C', load: 0 }];
  let idx = 0;
  let maxLoad = 0;
  for (const duration of requests) {
    servers[idx].load += duration;
    maxLoad = Math.max(maxLoad, servers[idx].load);
    idx = (idx + 1) % servers.length;
  }
  return { servers, maxLoad };
}

function simulateLeastConn(requests) {
  const servers = [{ name: 'A', load: 0 }, { name: 'B', load: 0 }, { name: 'C', load: 0 }];
  let maxLoad = 0;
  for (const duration of requests) {
    const server = servers.reduce((min, s) => s.load < min.load ? s : min);
    server.load += duration;
    maxLoad = Math.max(maxLoad, server.load);
  }
  return { servers, maxLoad };
}

// Simulate 30 requests with VARIABLE durations (1ms to 500ms)
// This represents real API traffic: some fast, some slow
const requests = Array.from({ length: 30 }, () => Math.floor(Math.random() * 500) + 1);

const rr = simulateRoundRobin(requests);
const lc = simulateLeastConn(requests);

console.log('Round Robin server loads:', rr.servers.map(s => `${s.name}:${s.load}ms`).join(', '));
console.log('  Max server load:', rr.maxLoad + 'ms');
console.log('');
console.log('Least Conn server loads:', lc.servers.map(s => `${s.name}:${s.load}ms`).join(', '));
console.log('  Max server load:', lc.maxLoad + 'ms');
console.log('');
console.log(`Least Connections reduces max load by ${(((rr.maxLoad - lc.maxLoad) / rr.maxLoad) * 100).toFixed(1)}%`);
```

---

### Exercise 4 — Nginx LB + Health Check Demo with Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api1
      - api2
      - api3

  api1:
    image: node:18-alpine
    working_dir: /app
    volumes: [./server.js:/app/server.js]
    command: node server.js
    environment:
      - PORT=3000
      - SERVER_NAME=api1

  api2:
    image: node:18-alpine
    working_dir: /app
    volumes: [./server.js:/app/server.js]
    command: node server.js
    environment:
      - PORT=3000
      - SERVER_NAME=api2

  api3:
    image: node:18-alpine
    working_dir: /app
    volumes: [./server.js:/app/server.js]
    command: node server.js
    environment:
      - PORT=3000
      - SERVER_NAME=api3
```

```javascript
// server.js — the backend API
const http = require('http');
const PORT = process.env.PORT || 3000;
const NAME = process.env.SERVER_NAME || 'unknown';

http.createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    return res.end(JSON.stringify({ status: 'healthy', server: NAME }));
  }
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ server: NAME, url: req.url, ts: Date.now() }));
}).listen(PORT);
```

```nginx
# nginx.conf
events { worker_connections 1024; }
http {
    upstream api {
        least_conn;
        server api1:3000 max_fails=2 fail_timeout=10s;
        server api2:3000 max_fails=2 fail_timeout=10s;
        server api3:3000 max_fails=2 fail_timeout=10s;
    }
    server {
        listen 80;
        location / {
            proxy_pass http://api;
            proxy_set_header X-Forwarded-For $remote_addr;
        }
        location /health {
            proxy_pass http://api;
        }
    }
}
```

```bash
# Run it
docker compose up

# Test load balancing
for i in {1..9}; do curl -s http://localhost:8080 | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['server'])"; done
# Expected: api1, api2, api3, api1, api2, api3, api1, api2, api3

# Simulate server failure: stop api2
docker compose stop api2
# Now fire more requests — api2 should never appear
for i in {1..6}; do curl -s http://localhost:8080 | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['server'])"; done

# Bring it back
docker compose start api2
```

---

## 16. PROS & CONS

| Pros | Cons |
|---|---|
| Horizontal scalability — add servers to increase capacity | The LB itself must be highly available (don't introduce a new SPOF) |
| Fault tolerance — auto-routes around failed servers | Adds network hop latency (typically 0.5–5ms) |
| Zero-downtime deployments via connection draining | Complexity: another component to configure, monitor, and maintain |
| SSL termination — centralized cert management | Sticky sessions + stateful apps = deployment headache |
| Security: hides internal server IPs from clients | L7 LB inspects requests = slight CPU overhead vs L4 |
| Traffic shaping: rate limiting, routing rules, A/B testing | WebSocket load balancing is more complex than HTTP |

---

## 17. INTERVIEW CHEAT SHEET

**Q: What's the difference between L4 and L7 load balancing?**  
A: L4 (Network LB) operates on TCP/UDP, sees only IP + port, and is extremely fast but cannot inspect HTTP content. L7 (Application LB) reads the full HTTP request — can route by URL, headers, method, and supports SSL termination. Use L4 for TCP workloads; L7 for HTTP microservices.

**Q: How do you handle session persistence without sticky sessions?**  
A: Store session state in Redis instead of in-process memory. Then any backend can serve any request — stickiness is unnecessary.

**Q: What happens if your load balancer goes down?**  
A: Your entire service goes down — the LB is now a SPOF. Solutions: (1) use a managed service (AWS ALB is multi-AZ by default), or (2) run two LBs in active-passive with a shared virtual IP (keepalived/VRRP), or (3) use DNS failover.

**Q: Explain consistent hashing and why it's used.**  
A: Regular hashing re-maps ~(N-1)/N of keys when a node is added/removed (disruptive for caches). Consistent hashing places servers on a ring; adding/removing a server only remaps ~1/N of keys (the arc next to the new/removed server). Used in Cassandra, Memcached, DynamoDB.

**Q: What are the `X-Forwarded-For` and `X-Real-IP` headers?**  
A: After the LB proxies a request, the backend sees the LB's IP as the "client." `X-Forwarded-For` is a comma-separated list of all proxy IPs the request passed through. `X-Real-IP` is the original client IP set by the first proxy. Backends must read these to get the real client IP for logging, rate limiting, geo-detection.

**Q: How do you do zero-downtime deployments with a load balancer?**  
A: Connection draining. Before shutting down a server, tell the LB to stop routing new requests to it (drain). Wait for existing connections to finish (30–300s drain timeout). Then safely shut down and redeploy. Bring it back up, pass health checks, LB starts routing again.

---

## 18. REFERENCES

### Official Documentation
- [Nginx Load Balancing Guide](https://nginx.org/en/docs/http/load_balancing.html)
- [AWS ALB Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [AWS NLB Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [HAProxy Configuration Manual](https://www.haproxy.org/download/2.8/doc/configuration.txt)
- [Consistent Hashing — original paper (Karger et al., 1997)](https://dl.acm.org/doi/10.1145/258533.258660)

### Papers Worth Reading
- 📄 **Maglev: A Fast and Reliable Software Network Load Balancer** — Google 2016 (describes consistent hashing with connection tracking at Google scale)
- 📄 **Katran** — Facebook's open-source L4 LB using XDP/eBPF

### Books
- 📘 **System Design Interview Vol. 1** — Alex Xu — Chapter 1 covers vertical vs horizontal scaling with load balancers
- 📗 **Designing Data-Intensive Applications** — Kleppmann — Chapter 6 on consistent hashing and partitioning
- 📙 **The Art of Capacity Planning** — Limoncelli — real-world capacity and traffic shaping

### Real Projects to Study
| Project | URL | What to Look At |
|---|---|---|
| Nginx | github.com/nginx/nginx | `ngx_http_upstream_module.c` — actual algorithm implementations |
| HAProxy | github.com/haproxy/haproxy | `lb_*.c` files — 8+ balancing algorithms in C |
| Envoy Proxy | github.com/envoyproxy/envoy | Modern L7 proxy, used as Kubernetes ingress + sidecar |
| Traefik | github.com/traefik/traefik | Go-based LB with automatic service discovery (great for Docker/K8s) |
| Caddy | github.com/caddyserver/caddy | Automatic HTTPS LB, simple config, written in Go |

---

*← [SD-04: Rate Limiting](sd-04-rate-limiting.md) | [SD-06: AWS For Scaling](sd-06-aws-for-scaling.md) →*
