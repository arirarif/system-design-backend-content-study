# SD-02: Mathematics For System Design

> **Topics:** Back-of-the-envelope calculations · Latencies · Server Types · Request estimation · Resource estimation · Availability · Reliability · Scalability · Fault Tolerance  
> **Track:** System Design  
> **Prev:** [SD-01: System Design Basics](sd-01-system-design-basics.md) | **Next:** [SD-03: NodeJS API Development](sd-03-nodejs-api-development.md)

---

## 1. WHY This Module Exists

System design interviews and real architecture decisions both require you to **justify your choices with numbers**. Anyone can say "we need more servers" — but the engineer who says "we need 12 servers based on 10K RPS, 50ms average response time, and CPU target of 70%" is the one who gets hired and trusted.

This module teaches you to **estimate before you build**. It's the difference between:
- Overprovisioning (wasting $50K/month on AWS)
- Underprovisioning (your system falls over on day 1)

These calculations are called **back-of-the-envelope (BOTE)** — rough but directionally correct. You don't need exact numbers. You need the right **order of magnitude**.

---

## 2. HOW IT WORKS — THE MENTAL MODEL

Think of every system as a pipeline with a bottleneck:

```
[Clients] → [Network] → [Load Balancer] → [Servers] → [Database] → [Storage]
```

Your job:
1. Estimate the **load** (traffic, data, compute)
2. Estimate the **capacity** of each component
3. Find the **bottleneck** (first stage that gets overloaded)
4. Scale that bottleneck

---

## 3. POWERS OF 2 — THE FOUNDATION

All storage and count estimates use powers of 2. Memorize this:

```
2^10  =  1,024           ≈ 1 Thousand    (KB)
2^20  =  1,048,576        ≈ 1 Million     (MB)
2^30  =  1,073,741,824    ≈ 1 Billion     (GB)
2^40  ≈  1 Trillion                       (TB)
2^50  ≈  1 Quadrillion                    (PB)
```

**Quick size reference:**
```
1 char (ASCII)       = 1 byte
1 int (32-bit)       = 4 bytes
1 long/double        = 8 bytes
1 UUID               = 16 bytes
1 tweet (280 chars)  ≈ 280 bytes
1 photo (compressed) ≈ 300 KB
1 video (1 min HD)   ≈ 50 MB
1 page (web HTML)    ≈ 100 KB
```

---

## 4. LATENCY NUMBERS — THE CHEAT SHEET

From Jeff Dean's famous talk — what every senior engineer keeps in their head:

```
Operation                          Latency        Notes
─────────────────────────────────────────────────────────────────────
L1 cache reference                 ~0.5 ns
L2 cache reference                 ~7 ns
RAM reference (main memory read)   ~100 ns        200x L1 cache
Read 1 MB sequentially from RAM    ~250 µs
SSD random read (4K block)         ~100 µs
Read 1 MB sequentially from SSD    ~1 ms
HDD random seek                    ~10 ms         100x SSD
Read 1 MB sequentially from HDD    ~20 ms
Send 1 KB over 1 Gbps network      ~10 µs
Round trip within same datacenter  ~500 µs
Round trip across the internet     ~150 ms
```

**What this tells you:**
- RAM is 1,000x faster than SSD → cache hot data in Redis
- SSD is 100x faster than HDD → use SSD for DB random reads
- Datacenter (~0.5ms) is 300x faster than internet (~150ms) → keep microservices in same AZ
- A DB disk hit is **10,000x slower** than a Redis RAM hit

### Latency Mental Model

```
ns (nanosecond)  = billionth of a second   → CPU ops, L1/L2 cache
µs (microsecond) = millionth of a second   → SSD reads, datacenter network
ms (millisecond) = thousandth of a second  → DB queries, internet calls
s  (second)      = 1 second               → User-perceptible wait
```

**Human perception thresholds:**
- < 100ms → feels instant
- 100ms–1s → slight delay
- 1s–10s → frustration
- > 10s → user leaves

---

## 5. TIME UNITS — EASY CONVERSION

```
1 minute  = 60 seconds
1 hour    = 3,600 seconds
1 day     = 86,400 seconds      ≈ 100,000 seconds  ← USE THIS
1 month   = 2,592,000 seconds   ≈ 2.5 million seconds
1 year    = 31,536,000 seconds  ≈ 30 million seconds
```

> 📌 **Trick:** 1 day ≈ 100K seconds. This is the most useful shortcut in every BOTE.

---

## 6. TRAFFIC ESTIMATION — RPS FRAMEWORK

### Step-by-Step

**Example: App with 10M DAU**

```
Step 1 — Requests per user per day
  Typical user: ~10 requests/day
  Total: 10M × 10 = 100M requests/day

Step 2 — Convert to RPS
  RPS = 100M / 100,000 (1 day) = 1,000 RPS average

Step 3 — Peak traffic
  Peak = 2x–5x average
  Peak RPS ≈ 1,000 × 3 = 3,000 RPS

Step 4 — Read/Write split (80/20 rule)
  Read RPS  = 3,000 × 0.8 = 2,400
  Write RPS = 3,000 × 0.2 = 600
```

### DAU → RPS Reference

| DAU | Avg RPS | Peak RPS (3x) |
|--|--|--|
| 100K | 10 | 30 |
| 1M | 100 | 300 |
| 10M | 1,000 | 3,000 |
| 100M | 10,000 | 30,000 |
| 1B (WhatsApp) | 100,000 | 300,000 |

---

## 7. SERVER CAPACITY ESTIMATION

### Throughput Per Server (Rule of Thumb)

```
Web/API server (Node.js, FastAPI): ~1,000–5,000 RPS
Database (PostgreSQL reads):       ~1,000–5,000 queries/sec
Cache (Redis):                     ~100,000–1,000,000 ops/sec
```

### Formula

```
Servers needed = ceil(Peak RPS / RPS per server) × safety_margin

Example:
  Peak RPS   = 3,000
  RPS/server = 1,000
  Margin     = 1.3  (30% headroom)

  Servers = ceil(3,000 / 1,000) × 1.3 = 4 servers
```

### Server Types

| Type | Purpose | Bottleneck |
|--|--|--|
| Web/API server | Handle HTTP, business logic | CPU-bound |
| Database server | Persist + query data | I/O-bound (needs fast SSD) |
| Cache (Redis) | In-memory key-value | RAM-bound |
| Queue (Kafka/RabbitMQ) | Buffer + decouple | Disk-bound (sequential writes) |
| CDN edge | Serve static assets near user | Network-bound |
| Object storage (S3) | Blobs: images, videos, backups | Cheap, durable |

---

## 8. STORAGE ESTIMATION

### Formula

```
Storage = (bytes per record) × (records per day) × (retention days)
```

**Example — Twitter-like:**
```
100K tweets/day
1 tweet = 330 bytes (text + metadata)
10% have photos = 10K photos/day × 300 KB

Text:  100K × 330 bytes = 33 MB/day → 4 GB/year (trivial)
Photo: 10K  × 300 KB   = 3 GB/day  → 1 TB/year (meaningful)

→ Storage is dominated by media, not text.
```

### Quick Reference

| Record type | Size |
|--|--|
| User profile | ~1 KB |
| Tweet/post | ~300 bytes |
| Chat message | ~500 bytes |
| Profile thumbnail | ~50 KB |
| Full photo | ~300 KB |
| Video (1 min, 720p) | ~30–50 MB |

---

## 9. BANDWIDTH ESTIMATION

```
Bandwidth = (data per request) × RPS

Example — YouTube-like:
  10M DAU, 10% watching video at once = 1M concurrent
  Video bitrate: 5 Mbps (HD)

  Bandwidth out = 1M × 5 Mbps = 5 Tbps
  → This is why CDNs exist. No single datacenter handles 5 Tbps.
```

**Units:**
```
1 Gbps = 1,000 Mbps = 125 MB/s
1 Tbps = 1,000 Gbps = 125 GB/s

Single server NIC:     1–10 Gbps
Datacenter rack uplink: 40–100 Gbps
CDN total:             Tbps scale
```

---

## 10. AVAILABILITY — THE "NINES" TABLE

```
Availability = Uptime / (Uptime + Downtime)
```

| Availability | Downtime/year | Downtime/month | Downtime/day |
|--|--|--|--|
| 90% (1 nine) | 36.5 days | 72 hours | 2.4 hours |
| 99% (2 nines) | 3.65 days | 7.2 hours | 14.4 minutes |
| **99.9% (3 nines)** | **8.76 hours** | **43.8 minutes** | **1.44 minutes** |
| **99.99% (4 nines)** | **52.6 minutes** | **4.38 minutes** | **8.6 seconds** |
| 99.999% (5 nines) | 5.26 minutes | 26.3 seconds | 0.86 seconds |

**AWS SLAs:** EC2 = 99.99%, S3 = 99.99%, RDS Multi-AZ = 99.95%

### Composite Availability (Service Chains)

```
Service A (99.9%) calls Service B (99.9%):
  Combined = 99.9% × 99.9% = 99.8%

5 microservices at 99.9%:
  Combined = 0.999^5 = 99.5%
```

> 📌 **This is why microservices need circuit breakers.** Chaining 99.9% services degrades your SLA.

### MTBF / MTTR Formula

```
Availability = MTBF / (MTBF + MTTR)

MTBF = Mean Time Between Failures (how often it breaks)
MTTR = Mean Time To Recovery    (how fast you fix it)

Increase availability:
  → Increase MTBF: better hardware, redundancy, testing
  → Decrease MTTR: automation, runbooks, auto-restart
```

---

## 11. RELIABILITY vs AVAILABILITY

| | Availability | Reliability |
|--|--|--|
| Definition | % of time system is up | Probability it works *correctly* |
| Metric | Uptime % | MTBF |
| Bad scenario | Up 99.9% but returns wrong data 5% of the time | Crashes every 2h but restarts in 10s |

> 📌 A system can be highly available but unreliable. You want both.

---

## 12. SCALABILITY & MAINTAINABILITY

### Scalability

**Vertical (Scale Up):** Add CPU/RAM/disk to same machine.
- Simple, no code changes
- Hard ceiling, single point of failure
- Exponentially expensive at top end

**Horizontal (Scale Out):** Add more machines.
- Unlimited scale, fault tolerant
- Requires **stateless design** and a load balancer
- Linear cost growth
- Used by: Google, Facebook, Netflix, everyone at scale

```
Scale Up:   [1 server: 2 CPU → 16 CPU]
Scale Out:  [Server A: 2 CPU] + [Server B: 2 CPU] + [Server C: 2 CPU]
```

### Maintainability (from "Designing Data-Intensive Applications")

1. **Operability** — Can your team keep it running? (good logs, metrics, runbooks)
2. **Simplicity** — Can a new engineer understand it in a week?
3. **Evolvability** — Can you change it without breaking everything?

---

## 13. FAULT TOLERANCE

**Redundancy:** Duplicate components so one failure doesn't stop the system.
```
Multi-AZ DB → if one zone fails, standby takes over
Multiple API servers behind LB → one crash doesn't matter
```

**Replication:** Multiple copies of data.
```
Primary DB → Replica 1 → Replica 2
If primary fails → promote a replica
```

**Graceful Degradation:** Partial failure → reduced functionality, not total outage.
```
Netflix recommendation engine down:
  Bad:  Show error page
  Good: Show generic "Top 10 movies" list
```

**Bulkhead Pattern:** Isolate failures so they don't cascade.
```
Shared thread pool → Order Service overload kills Payment Service too
Separate thread pools → Payment Service unaffected
```

---

## 14. KEY NOTES / MEMORY ANCHORS

```
🔑 1 day ≈ 100,000 seconds — use this shortcut always.
🔑 RAM is 1,000x faster than SSD. SSD is 100x faster than HDD.
🔑 Internet roundtrip ≈ 150ms. Datacenter roundtrip ≈ 0.5ms.
🔑 3 nines = 8.7 hours downtime/year. 4 nines = 52 minutes/year.
🔑 Composite availability = multiply individual availabilities.
🔑 Peak traffic = 2–5x average. Always design for peak.
🔑 80% reads, 20% writes in most systems. Optimize reads first.
🔑 Storage is dominated by media (photos/videos), not text.
🔑 Scale out > scale up for long-term. Keep servers stateless.
🔑 Reliability ≠ Availability. Up ≠ Correct.
🔑 Fault tolerance = redundancy + replication + graceful degradation.
```

---

## 15. WHAT'S CHALLENGING

1. **Knowing what to assume.** State assumptions explicitly: "I'll assume 10M DAU, 10 req/user/day, 80/20 read/write split."
2. **Order of magnitude.** Off by 1000x is a disaster. Off by 2x is fine. Practice until MB/GB/TB is instinct.
3. **Availability compounding.** Engineers forget chaining services multiplies downtime.
4. **Latency vs throughput confusion.** Latency = time for one request. Throughput = requests per second. Different problems, different solutions.
5. **Not accounting for peak.** Systems designed for average fall over during events.

---

## 16. USE CASES

| Scenario | Calculation that matters |
|--|--|
| Sizing a new API service on AWS | RPS → instance type and count |
| Deciding whether to add Redis cache | Latency: DB 10ms vs Redis 0.1ms |
| Designing a video platform | Bandwidth → CDN budget |
| Writing an SLA for a client | Availability nines → contractual meaning |
| Database capacity planning | Storage → when to shard |
| Black Friday traffic prep | Peak traffic → auto-scaling config |
| Proposing Redis over DB | 1,000x latency difference as justification |

---

## 17. BEST PRACTICES

1. **Always state assumptions first**: "I'll assume DAU = 10M, 10 req/user/day..."
2. **Round aggressively**: 1,024 → 1K. 86,400 → 100K. Precision is the enemy of speed.
3. **Work top-down**: users → RPS → servers → storage → bandwidth
4. **Sanity-check against known systems**: Twitter ≈ 6K tweets/sec globally. If your estimate says 1M, recalculate.
5. **Design for 10x headroom** on storage, 3x on compute.
6. **Separate read and write paths** — they scale differently.
7. **Monitor estimates vs actuals.** BOTE is a starting point; instrument and revisit.

---

## 18. HANDS-ON EXERCISES

### Exercise 1 — Estimate Twitter
```python
DAU = 200_000_000
tweets_per_user_day = 3
reads_per_user_day = 100
tweet_size_bytes = 300
photo_fraction = 0.20
photo_size_bytes = 300_000  # 300 KB

# Traffic
write_rps_avg = (DAU * tweets_per_user_day) / 100_000
read_rps_avg  = (DAU * reads_per_user_day)  / 100_000
peak_write    = write_rps_avg * 3
peak_read     = read_rps_avg  * 3

# Storage
tweets_per_day = DAU * tweets_per_user_day
text_GB_day    = (tweets_per_day * tweet_size_bytes) / (1024**3)
photo_GB_day   = (tweets_per_day * photo_fraction * photo_size_bytes) / (1024**3)
total_TB_year  = (text_GB_day + photo_GB_day) * 365 / 1024

# Servers
rps_per_server = 1000
write_servers  = -(-int(peak_write) // rps_per_server)
read_servers   = -(-int(peak_read)  // rps_per_server)

print(f"Write RPS (peak): {peak_write:,.0f}")
print(f"Read  RPS (peak): {peak_read:,.0f}")
print(f"Storage/year:     {total_TB_year:.1f} TB")
print(f"Write servers:    {write_servers}")
print(f"Read  servers:    {read_servers}")
```

### Exercise 2 — Availability Compound Calculator
```python
def combined_availability(services: list) -> float:
    result = 1.0
    for svc in services:
        result *= (svc / 100)
    return result * 100

# 5 microservices at 99.9% each
avail = combined_availability([99.9] * 5)
downtime_mins_year = (100 - avail) / 100 * 365 * 24 * 60
print(f"Combined: {avail:.3f}%")
print(f"Downtime/year: {downtime_mins_year:.0f} minutes")
```

### Exercise 3 — Cache Decision Calculator
```python
db_latency_ms    = 10
cache_latency_ms = 0.1
cache_hit_ratio  = 0.80

avg_no_cache   = db_latency_ms
avg_with_cache = (cache_hit_ratio * cache_latency_ms) + \
                 ((1 - cache_hit_ratio) * db_latency_ms)
speedup = avg_no_cache / avg_with_cache

print(f"Without cache: {avg_no_cache} ms")
print(f"With cache:    {avg_with_cache:.2f} ms")
print(f"Speedup:       {speedup:.1f}x")
# → ~5x speedup at 80% hit rate
```

### Exercise 4 — Food Delivery App Sizing
```python
DAU                  = 500_000
orders_per_user_day  = 0.2
browses_per_user_day = 15
avg_request_time_ms  = 200  # 200ms per request
cpu_cores            = 8
target_utilization   = 0.70

write_rps_avg = (DAU * orders_per_user_day)  / 100_000
read_rps_avg  = (DAU * browses_per_user_day) / 100_000
peak_write    = write_rps_avg * 3
peak_read     = read_rps_avg  * 3

# RPS per server at 200ms avg = 5 req/s per core
rps_per_server = (1000 / avg_request_time_ms) * cpu_cores * target_utilization
total_peak     = peak_write + peak_read
servers_needed = -(-int(total_peak) // int(rps_per_server))

# Storage
order_size_bytes  = 2_000
browse_log_bytes  = 500
storage_per_day   = (DAU * orders_per_user_day  * order_size_bytes) + \
                    (DAU * browses_per_user_day * browse_log_bytes)
storage_year_GB   = storage_per_day * 365 / (1024**3)

print(f"Peak total RPS:  {total_peak:.0f}")
print(f"RPS per server:  {rps_per_server:.0f}")
print(f"Servers needed:  {servers_needed}")
print(f"Storage/year:    {storage_year_GB:.1f} GB")
```

---

## 19. PROS & CONS

### Back-of-Envelope
| Pros | Cons |
|--|--|
| Fast (5 minutes) | Inaccurate — needs real profiling |
| Forces scale thinking early | Assumptions can be wildly off |
| Shared language for team | Can give false confidence |
| Finds order-of-magnitude problems | Misses non-linear behavior (GC, cold start) |

### Vertical vs Horizontal Scaling
| | Vertical | Horizontal |
|--|--|--|
| Pros | Simple, no code changes | Unlimited scale, fault tolerant |
| Cons | Hard ceiling, SPOF, expensive | Stateless design required, more infra |

---

## 20. REFERENCES

### Official Docs & Papers
- [Interactive Latency Numbers — Jeff Dean](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- [Google SRE Book — Embracing Risk (availability math)](https://sre.google/sre-book/embracing-risk/)
- [AWS Availability SLAs](https://aws.amazon.com/compute/sla/)
- [Numbers Every Engineer Should Know](http://highscalability.com/numbers-everyone-should-know)

### Books
- 📘 **"Designing Data-Intensive Applications"** — Martin Kleppmann *(Ch. 1: Reliability, Scalability, Maintainability)*
- 📗 **"System Design Interview Vol 1"** — Alex Xu *(Ch. 2: Back-of-the-envelope estimation — read this chapter)*
- 📙 **"The Art of Capacity Planning"** — John Allspaw *(entire book — real ops math)*
- 📕 **"Google SRE Book"** — Ch. 3, 4 *(availability nines, error budgets)*

### Real Projects
| Project | What to study |
|--|--|
| [Netflix TechBlog](https://netflixtechblog.com) | "Chaos Engineering", capacity planning |
| [Twitter: Timelines at Scale](https://blog.twitter.com/engineering/en_us/a/2013/new-tweets-per-second-record-and-how) | RPS at real Twitter scale |
| [Discord: Billions of Messages](https://discord.com/blog/how-discord-stores-billions-of-messages) | Storage estimation reality |
| [Uber: Real-Time Data Infrastructure](https://eng.uber.com/real-time-data-infrastructure/) | BOTE → architecture decisions |

---

## 21. INTERVIEW CHEAT SHEET

```
Q: How do you estimate servers needed?
A: Peak RPS ÷ RPS per server with safety buffer (30% headroom).
   RPS/server ≈ 1,000–5,000 for typical web API.

Q: What does 99.9% availability mean?
A: ~8.76 hours downtime per year, ~43 minutes per month.

Q: Name 3 important latency numbers.
A: RAM: ~100ns. SSD: ~100µs. Internet roundtrip: ~150ms.

Q: How do you estimate storage for a social media app?
A: (records/day) × (bytes/record) × (retention days).
   Media dominates. Text is usually negligible.

Q: Reliability vs Availability?
A: Availability = % uptime. Reliability = correctness.
   Up ≠ Correct.

Q: How do you achieve fault tolerance?
A: Redundancy (duplicate components) + replication (duplicate data)
   + graceful degradation (serve less, not nothing, on partial failure).
```

---

> ✅ **Module SD-02 Complete.**  
> Next: [SD-03: NodeJS API Development →](sd-03-nodejs-api-development.md)
