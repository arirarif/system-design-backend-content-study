# SD-12: Mapping System Design Components with AWS & Docker

> **Track:** System Design · **Module:** 12 of 18  
> **Navigation:** ← [SD-11: Sockets](sd-11-sockets.md) | [SD-13: Tracing & Instrumentation — OpenTelemetry](sd-13-opentelemetry.md) →

---

## 1. WHY THIS MODULE EXISTS

Modules SD-01 through SD-11 taught individual components in isolation:
- Rate limiting, Load balancers, Docker, AWS, Redis, RabbitMQ, Sockets...

This module **connects those dots**. You'll design a real system end-to-end — a **URL Shortener** — and map each system design concept to its concrete AWS and Docker implementation.

**Mental model:**  
Theory → Architecture diagram → Docker Compose (local dev) → AWS production deployment

---

## 2. THE SYSTEM: URL SHORTENER

### Functional Requirements
- Given a long URL, return a short code (e.g., `short.ly/abc123`)
- Given a short code, redirect to the original URL
- Track click count per short URL
- URLs expire after 30 days (configurable)

### Non-Functional Requirements
- Read-heavy: 100:1 read-write ratio (most requests are redirects)
- Availability: 99.99% (4 nines)
- Latency: <100ms p99 for redirects
- Scale: 100M URLs shortened total, 1,000 redirects/sec peak

### Back-of-the-Envelope (SD-02 applied)

```
Writes (shorten):
  1,000,000 new URLs/day = 12 writes/sec

Reads (redirect):
  100:1 ratio → 100,000,000 redirects/day = 1,157 reads/sec ≈ 1,200 RPS

Storage (5 years):
  1M URLs/day × 365 × 5 = 1.825B URLs
  Each URL entry: ~500 bytes → 1.825B × 500B ≈ 912 GB (manage with DB + archive)

Cache hit rate:
  80/20 rule: 20% of URLs get 80% of traffic
  Cache top 20% of daily active URLs: 1M/day × 20% × 500B ≈ 100 MB (tiny!)
```

---

## 3. SYSTEM DESIGN — COMPONENT MAP

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         INTERNET (Client Browser)                         │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │ HTTPS
                               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       CloudFront (CDN) / Route 53                         │
│   - DNS: short.ly → CloudFront distribution                               │
│   - Cache redirect responses at edge (Cache-Control: 301 with max-age)   │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│              Application Load Balancer (Layer 7)                          │
│   - SSL termination                                                        │
│   - Route /api/* → API servers                                             │
│   - Route /:code → Redirect servers (read-only, stateless)                │
└────────────────┬──────────────────────────────┬───────────────────────────┘
                 │                              │
    ┌────────────▼────────────┐   ┌────────────▼────────────┐
    │    API Server (ECS)     │   │  Redirect Server (ECS)  │
    │  POST /shorten          │   │  GET /:code             │
    │  Analytics endpoints    │   │  → 301 redirect         │
    │  Runs in Auto Scaling   │   │  Runs in Auto Scaling   │
    └────────────┬────────────┘   └────────────┬────────────┘
                 │                              │
    ┌────────────▼──────────────────────────────▼────────────┐
    │              ElastiCache Redis (Cluster)                │
    │  Key: url:{code} → {longUrl, expiry, clicks}           │
    │  Cache-aside (TTL = URL expiry time)                    │
    │  Rate limiting counters (INCR per IP/user)              │
    └────────────────────────────┬────────────────────────────┘
                                 │ (cache miss / writes)
                    ┌────────────▼────────────┐
                    │     RDS PostgreSQL       │
                    │     Multi-AZ (HA)        │
                    │   Read Replica for       │
                    │   analytics queries      │
                    └────────────┬────────────┘
                                 │ (click events)
                    ┌────────────▼────────────┐
                    │   SQS + Lambda           │
                    │  Click events queued,    │
                    │  batch-written to        │
                    │  analytics DB             │
                    └─────────────────────────┘
```

### Component → AWS Service → Docker Equivalent

| System Design Concept | AWS Service | Docker (Local) |
|---|---|---|
| Load Balancer | Application Load Balancer (ALB) | Nginx container |
| Application Server | ECS Fargate (containers) | Node.js container |
| Cache | ElastiCache Redis | Redis container |
| Relational DB | RDS PostgreSQL Multi-AZ | PostgreSQL container |
| CDN | CloudFront | Nginx with cache headers |
| DNS | Route 53 | `/etc/hosts` or no equivalent |
| Message Queue | SQS | RabbitMQ or Redis container |
| Object Storage | S3 | MinIO container |
| Auto Scaling | ECS Auto Scaling + ALB | Docker Compose `scale` |
| Secrets | AWS Secrets Manager | `.env` file (dev only) |
| Monitoring | CloudWatch + X-Ray | Prometheus + Grafana containers |

---

## 4. URL SHORTENER — APPLICATION CODE

### Short Code Generation

```javascript
// shortener.js
const crypto = require('crypto');

// Strategy: hash the long URL, take first 7 chars of base62-encoded result
const BASE62 = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz';

function toBase62(num) {
  let result = '';
  while (num > 0) {
    result = BASE62[num % 62] + result;
    num = Math.floor(num / 62);
  }
  return result.padStart(7, '0');
}

function generateShortCode(longUrl) {
  const hash = crypto.createHash('md5').update(longUrl).digest('hex');
  const num = parseInt(hash.slice(0, 8), 16); // first 8 hex chars → integer
  return toBase62(num);
}

// 62^7 = 3.5 trillion possible codes — enough for billions of URLs
console.log(generateShortCode('https://example.com/very/long/url?param=value'));
// → "3mKj9aB" (7-char code)
```

### API Server

```javascript
// api/routes/shorten.js
const express = require('express');
const router = express.Router();
const crypto = require('crypto');
const { pool } = require('../db'); // PostgreSQL pool
const redis = require('../redis'); // Redis client

function generateCode(url) {
  const hash = crypto.createHash('md5').update(url + Date.now()).digest('hex');
  return hash.slice(0, 7);
}

// POST /api/shorten
router.post('/shorten', async (req, res) => {
  const { longUrl, ttlDays = 30 } = req.body;
  
  if (!longUrl || !longUrl.startsWith('http')) {
    return res.status(400).json({ error: 'Invalid URL' });
  }
  
  // Check if already shortened (idempotent)
  const existing = await pool.query(
    'SELECT code FROM urls WHERE long_url = $1 AND expires_at > NOW()',
    [longUrl]
  );
  if (existing.rows.length > 0) {
    return res.json({ shortUrl: `${process.env.BASE_URL}/${existing.rows[0].code}` });
  }
  
  // Generate unique code (retry on collision)
  let code, inserted = false;
  for (let i = 0; i < 5 && !inserted; i++) {
    code = generateCode(longUrl + i);
    try {
      await pool.query(
        `INSERT INTO urls (code, long_url, created_at, expires_at)
         VALUES ($1, $2, NOW(), NOW() + INTERVAL '${ttlDays} days')`,
        [code, longUrl]
      );
      inserted = true;
    } catch (err) {
      if (err.code !== '23505') throw err; // 23505 = unique violation, retry
    }
  }
  
  if (!inserted) return res.status(500).json({ error: 'Could not generate unique code' });
  
  // Warm cache immediately
  await redis.setEx(`url:${code}`, ttlDays * 86400, longUrl);
  
  res.status(201).json({ shortUrl: `${process.env.BASE_URL}/${code}`, code });
});

module.exports = router;
```

### Redirect Server

```javascript
// redirect/routes/redirect.js
const express = require('express');
const router = express.Router();
const { pool } = require('../db');
const redis = require('../redis');
const { sendClickEvent } = require('../queue'); // SQS or RabbitMQ

// GET /:code
router.get('/:code', async (req, res) => {
  const { code } = req.params;
  
  if (!/^[0-9A-Za-z]{7}$/.test(code)) {
    return res.status(400).send('Invalid code');
  }
  
  // 1. Cache-aside: check Redis first
  const cached = await redis.get(`url:${code}`);
  if (cached) {
    sendClickEvent(code); // async, non-blocking
    return res.redirect(301, cached);
  }
  
  // 2. Cache miss: check DB
  const result = await pool.query(
    'SELECT long_url FROM urls WHERE code = $1 AND expires_at > NOW()',
    [code]
  );
  
  if (result.rows.length === 0) {
    return res.status(404).send('URL not found or expired');
  }
  
  const longUrl = result.rows[0].long_url;
  
  // 3. Repopulate cache (TTL from remaining expiry)
  const ttl = await pool.query(
    'SELECT EXTRACT(EPOCH FROM (expires_at - NOW()))::int AS ttl FROM urls WHERE code = $1',
    [code]
  );
  const remainingTtl = ttl.rows[0]?.ttl || 86400;
  await redis.setEx(`url:${code}`, remainingTtl, longUrl);
  
  sendClickEvent(code);
  res.redirect(301, longUrl);
});

module.exports = router;
```

---

## 5. DOCKER COMPOSE — LOCAL ENVIRONMENT

```yaml
# docker-compose.yml
version: '3.9'

services:
  # ── Nginx Layer 7 Load Balancer ──────────────────────────────
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
      - redirect
    networks:
      - app

  # ── API Service (shorten endpoint) ──────────────────────────
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      NODE_ENV: development
      DB_HOST: postgres
      REDIS_URL: redis://redis:6379
      BASE_URL: http://localhost
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - app
    deploy:
      replicas: 2    # competing instances behind nginx

  # ── Redirect Service (read-optimized) ────────────────────────
  redirect:
    build:
      context: ./redirect
      dockerfile: Dockerfile
    environment:
      NODE_ENV: development
      DB_HOST: postgres
      REDIS_URL: redis://redis:6379
      BASE_URL: http://localhost
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - app
    deploy:
      replicas: 3    # more replicas — read-heavy

  # ── PostgreSQL ───────────────────────────────────────────────
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: urlshortener
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./sql/schema.sql:/docker-entrypoint-initdb.d/schema.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d urlshortener"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks:
      - app

  # ── Redis ────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - app

volumes:
  postgres_data:
  redis_data:

networks:
  app:
    driver: bridge
```

### Nginx Config for URL Shortener

```nginx
# nginx/nginx.conf
events { worker_connections 1024; }

http {
  # ── Upstream pools ───────────────────────────────────────────
  upstream api_servers {
    least_conn;             # send to server with fewest active connections
    server api:3000;
  }

  upstream redirect_servers {
    ip_hash;                # sticky sessions for consistency (cache warmup)
    server redirect:3001;
  }

  # ── Rate limiting ────────────────────────────────────────────
  limit_req_zone $binary_remote_addr zone=shorten:10m rate=10r/m;
  limit_req_zone $binary_remote_addr zone=redirect:10m rate=100r/s;

  server {
    listen 80;

    # API: POST /api/shorten, GET /api/analytics
    location /api/ {
      limit_req zone=shorten burst=5 nodelay;
      proxy_pass http://api_servers;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Redirect: GET /:code (7 alphanumeric chars)
    location ~* ^/([0-9A-Za-z]{7})$ {
      limit_req zone=redirect burst=50;
      proxy_pass http://redirect_servers;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;

      # Cache 301 redirects at Nginx level for popular URLs
      proxy_cache_valid 301 5m;
    }

    # Health check endpoint
    location /health {
      return 200 'ok';
      add_header Content-Type text/plain;
    }
  }
}
```

### Database Schema

```sql
-- sql/schema.sql
CREATE TABLE urls (
  id         BIGSERIAL PRIMARY KEY,
  code       VARCHAR(10) UNIQUE NOT NULL,
  long_url   TEXT NOT NULL,
  user_id    VARCHAR(64),                         -- nullable for anonymous
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ NOT NULL,
  click_count BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_urls_code       ON urls(code);
CREATE INDEX idx_urls_expires_at ON urls(expires_at);  -- for cleanup job
CREATE INDEX idx_urls_user_id    ON urls(user_id);     -- for user's URL list

-- Separate click events table (high-write, analytics-only)
CREATE TABLE url_clicks (
  id         BIGSERIAL PRIMARY KEY,
  code       VARCHAR(10) NOT NULL,
  clicked_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  ip_hash    VARCHAR(64),   -- hashed for privacy
  referrer   TEXT
);

CREATE INDEX idx_url_clicks_code ON url_clicks(code);
```

---

## 6. AWS PRODUCTION — INFRASTRUCTURE MAP

### Terraform Resource Map

```hcl
# Key AWS resources (conceptual — not runnable as-is)

# ── Networking ──────────────────────────────────────────────────
resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16" }

resource "aws_subnet" "private" {
  # Private subnets for ECS tasks, RDS, ElastiCache
  count             = 3
  availability_zone = data.aws_availability_zones.available.names[count.index]
  cidr_block        = "10.0.${count.index + 1}.0/24"
}

resource "aws_subnet" "public" {
  # Public subnets for ALB only
  count             = 3
  map_public_ip_on_launch = true
}

# ── Load Balancer ───────────────────────────────────────────────
resource "aws_lb" "main" {
  name               = "url-shortener-alb"
  load_balancer_type = "application"
  subnets            = aws_subnet.public[*].id
}

resource "aws_lb_listener_rule" "api" {
  condition { path_pattern { values = ["/api/*"] } }
  action { type = "forward"; target_group_arn = aws_lb_target_group.api.arn }
}

resource "aws_lb_listener_rule" "redirect" {
  condition { path_pattern { values = ["/*"] } }
  action { type = "forward"; target_group_arn = aws_lb_target_group.redirect.arn }
}

# ── ECS Services ────────────────────────────────────────────────
resource "aws_ecs_service" "api" {
  name            = "url-shortener-api"
  desired_count   = 2
  launch_type     = "FARGATE"
  # Task definition specifies Docker image, CPU/memory, env vars
}

resource "aws_ecs_service" "redirect" {
  name            = "url-shortener-redirect"
  desired_count   = 3    # more instances for read-heavy redirect
  launch_type     = "FARGATE"
}

# ── Auto Scaling for ECS ────────────────────────────────────────
resource "aws_appautoscaling_policy" "redirect_cpu" {
  policy_type = "TargetTrackingScaling"
  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 60.0
  }
}

# ── RDS PostgreSQL ──────────────────────────────────────────────
resource "aws_db_instance" "main" {
  engine                 = "postgres"
  instance_class         = "db.t3.medium"
  multi_az               = true     # HA: automatic failover
  storage_encrypted      = true
  backup_retention_period = 7
}

# ── ElastiCache Redis ────────────────────────────────────────────
resource "aws_elasticache_replication_group" "main" {
  automatic_failover_enabled = true
  num_cache_clusters         = 2     # primary + 1 replica
  node_type                  = "cache.t3.small"
}

# ── CloudFront CDN ───────────────────────────────────────────────
resource "aws_cloudfront_distribution" "main" {
  origin {
    domain_name = aws_lb.main.dns_name
    custom_origin_config { origin_protocol_policy = "http-only" }
  }
  # Cache redirect responses at edge (reduces latency from 50ms → 5ms globally)
  default_cache_behavior {
    viewer_protocol_policy = "redirect-to-https"
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = "CachingOptimized"
  }
}

# ── Route 53 DNS ─────────────────────────────────────────────────
resource "aws_route53_record" "main" {
  name = "short.ly"
  type = "A"
  alias {
    name    = aws_cloudfront_distribution.main.domain_name
    zone_id = aws_cloudfront_distribution.main.hosted_zone_id
  }
}
```

---

## 7. REQUEST FLOW — TRACING A REDIRECT

```
User types: short.ly/abc1234
│
├─ 1. DNS query → Route 53 → resolves to CloudFront distribution
│
├─ 2. CloudFront checks its edge cache
│     HIT: serve 301 redirect directly from edge (~5ms) ← 80% of popular URLs
│     MISS: forward to ALB origin
│
├─ 3. ALB receives request
│     Routes GET /abc1234 → Redirect target group
│     Selects a healthy ECS Fargate task
│
├─ 4. Redirect Service (inside ECS task)
│     Check Redis: GET url:abc1234
│     HIT: return longUrl → send 301 redirect (~10ms total)
│     MISS: query RDS PostgreSQL
│     DB returns longUrl → cache in Redis (setEx) → send 301 redirect (~50ms total)
│
└─ 5. Click event
      Send to SQS queue (async, non-blocking — don't slow down redirect)
      Lambda consumer batch-writes to url_clicks table
```

---

## 8. 🔑 KEY NOTES / MEMORY ANCHORS

- **Design → Local Docker → AWS** is the workflow. Docker Compose mirrors the AWS topology: Nginx=ALB, containers=ECS tasks, Redis container=ElastiCache, Postgres container=RDS.
- **Separate read and write paths** — redirect (read) and shorten (write) are separate services. You can scale redirect to 10× without touching the write service.
- **Cache-aside is the default caching pattern** — check Redis, miss → DB, write to Redis. The redirect service does exactly this.
- **301 vs 302 redirect** — 301 (permanent) gets cached by browsers and CDN. 302 (temporary) is not cached. For URL shorteners, 301 is standard but means you lose click tracking from cached redirects. Use 302 if analytics are critical.
- **Nginx routes by path pattern** — `/api/*` → API cluster, `~* ^/([0-9A-Za-z]{7})$` → redirect cluster. Same pattern maps to ALB listener rules in AWS.
- **Short codes: base62 > base64** — base64 uses `+` and `/` which require URL encoding. Base62 uses only alphanumeric characters — safe in URLs without encoding.
- **Async click tracking** — never let analytics writes slow down the redirect response. Queue the event (SQS/RabbitMQ), process asynchronously.
- **CloudFront reduces global latency dramatically** — a redirect from Sydney to US-East would take 150ms without CDN. CloudFront edge serves cached 301s in ~5ms.

---

## 9. WHAT'S CHALLENGING

1. **Code collision** — MD5 hash truncation can collide. Handle with retry loop + unique constraint in DB + UPSERT logic.

2. **Custom domain mapping** — offering `user.short.ly` or bringing your own domain requires multi-tenant DNS and TLS certificate management (AWS ACM per domain).

3. **301 vs 302 tradeoff** — 301 permanent redirects get cached in browsers forever. If a URL gets deleted or updated, cached browsers still use the old destination. 302 avoids this but loses browser/CDN caching benefits.

4. **Analytics at scale** — `click_count` updates on every redirect would lock the row. Batch updates via queue (SQS → Lambda → periodic UPDATE) is the right pattern.

5. **Abuse prevention** — URL shorteners are used to obscure malicious links. Need: domain blacklisting, safe browsing API checks, rate limiting on shortening, and CAPTCHA for anonymous users.

---

## 10. INTERVIEW CHEAT SHEET

**Q: Design a URL shortener. What are the key components?**  
A: (1) Code generation service: hash long URL → take 7-char base62 code (62^7 = 3.5T combinations). (2) Write service: store code→longUrl in PostgreSQL, warm Redis cache. (3) Redirect service: cache-aside on Redis, fall back to DB, return 301. (4) Click analytics: async via queue. (5) CDN + edge caching for popular redirects. Scale: write-heavy → more DB write capacity; read-heavy → more Redis + CDN.

**Q: Why 301 vs 302 redirect?**  
A: 301 (permanent) is cached by browsers, CDNs, and search engines — best for performance. But it means click tracking is lost after the first visit (browser redirects directly without hitting your server). 302 (temporary) ensures every click goes through your server (trackable) but sacrifices caching. Choice depends on whether analytics or performance is more important.

**Q: How do you handle collision in short code generation?**  
A: Hash the URL, take first N characters of base62 encoding. On DB insert, catch unique constraint violation (pg error 23505), vary the seed (add counter or timestamp), regenerate, retry up to N times. In practice, collision rate with 7-char base62 codes over 1B entries is < 0.001%.

---

## 11. REFERENCES

- [System Design Interview Vol. 1 — Alex Xu, Chapter 8: Design a URL Shortener](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [AWS ECS + Fargate getting started](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html)
- [Nginx upstream load balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

*← [SD-11: Sockets](sd-11-sockets.md) | [SD-13: Tracing & Instrumentation — OpenTelemetry](sd-13-opentelemetry.md) →*
