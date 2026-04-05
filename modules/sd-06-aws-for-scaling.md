# SD-06: AWS For Scaling

> **Track:** System Design · **Module:** 06 of 18  
> **Navigation:** ← [SD-05: Load Balancer](sd-05-load-balancer.md) | [SD-07: Docker For Backend Engineers](sd-07-docker-for-backend-engineers.md) →

---

## 1. WHY AWS For Scaling

**The problem with self-hosted infrastructure:**  
You buy a server for peak load. It sits idle 90% of the time. When Black Friday hits and load spikes 10×, it falls over. You've over-provisioned AND under-provisioned simultaneously.

**What AWS enables:**
- **Elasticity** — add capacity in seconds (not months of hardware procurement)
- **Pay-per-use** — pay only for what you consume, not what you reserved
- **Global reach** — 30+ regions, deploy in Tokyo in 5 minutes
- **Managed services** — AWS operates RDS, ElastiCache, SQS so you don't have to
- **Reliability primitives** — Multi-AZ failover, S3 durability (11 nines), built-in redundancy

**Mental model:**  
AWS is an infinitely large data center that you rent by the second. Instead of thinking in "servers," think in **services** — each one solving one infrastructure concern (compute, storage, networking, messaging, etc.).

---

## 2. THE CORE AWS SCALING PRIMITIVES

### 2.1 Regions, Availability Zones, and Edge Locations

```
AWS Global Infrastructure:

Region: us-east-1 (N. Virginia)
├── AZ: us-east-1a  (physically separate data center)
├── AZ: us-east-1b  (different power grid, different flood zone)
└── AZ: us-east-1c

Region: ap-southeast-1 (Singapore)
├── AZ: ap-southeast-1a
├── AZ: ap-southeast-1b
└── AZ: ap-southeast-1c

Edge Locations (200+ globally) ← CloudFront CDN caches here
```

**Key rule:** Deploy in at least **2 AZs** within a region. AZ failure (rare but real) takes down everything in it. Two AZs = you survive one AZ failure.

**Region selection factors:**
1. **Latency** — closest to your users
2. **Data residency laws** — GDPR requires EU data to stay in EU (eu-west-1, eu-central-1)
3. **Service availability** — not all services launch in all regions simultaneously
4. **Cost** — us-east-1 is typically the cheapest (first region, most competition)

---

### 2.2 EC2 — Elastic Compute Cloud

Your virtual servers. The building block of AWS compute.

**Instance families (what matters for system design):**

| Family | Purpose | Example | When to Use |
|---|---|---|---|
| `t4g`, `t3` | Burstable general purpose | Web servers | Variable traffic, dev/staging |
| `m6i`, `m7g` | Balanced CPU+RAM | APIs, app servers | Steady production workloads |
| `c6i`, `c7g` | Compute optimized | CPU-heavy (ML inference, encoding) | High CPU, low RAM needs |
| `r6i`, `r7g` | Memory optimized | Caches, in-memory DBs | Redis, large JVM apps |
| `x2idn` | Extra memory | SAP HANA, large Redis | Massive in-memory datasets |
| `i3`, `i4i` | Storage optimized (NVMe) | Elasticsearch, Cassandra | High IOPS local storage |
| `p4d`, `g5` | GPU | ML training/inference | Neural network workloads |

**Purchasing models:**
- **On-Demand** — pay per second, no commitment. Most expensive. Use for spiky/unpredictable workloads.
- **Reserved Instances (1yr/3yr)** — up to 72% discount. Use for stable baseline load.
- **Spot Instances** — bid on unused capacity. Up to 90% discount. Can be reclaimed with 2-minute notice. Use for fault-tolerant batch jobs, stateless workers.
- **Savings Plans** — commit to $/hour spend, flexible on instance type. The modern alternative to Reserved Instances.

**EC2 Scaling strategy:**
```
Baseline: 2× Reserved Instances (always running, cheapest per-hour)
Normal traffic spike: On-Demand instances (Auto Scaling adds them)
Batch/background jobs: Spot Instances (tolerates interruption)
```

---

### 2.3 Auto Scaling Groups (ASG)

The core horizontal scaling mechanism on EC2.

**How it works:**
```
CloudWatch alarm: "CPU > 70% for 2 min"
        │
        ▼
Auto Scaling Group: "launch 2 more instances"
        │
        ▼
New EC2 instances → register with ALB → start receiving traffic
        │
CloudWatch alarm: "CPU < 30% for 10 min"
        │
        ▼
Auto Scaling Group: "terminate 2 instances" (connection draining first)
```

**ASG configuration (Terraform-style for clarity):**
```hcl
resource "aws_autoscaling_group" "api" {
  name                = "api-asg"
  min_size            = 2          # never go below 2 (HA baseline)
  max_size            = 20         # never exceed 20 (cost cap)
  desired_capacity    = 2          # start with 2

  launch_template {
    id      = aws_launch_template.api.id
    version = "$Latest"
  }

  # Attach to ALB target group
  target_group_arns = [aws_lb_target_group.api.arn]

  # Health check: use ALB health check (not just EC2 status)
  health_check_type         = "ELB"
  health_check_grace_period = 60  # wait 60s after launch before checking

  # Connection draining on scale-in
  default_cooldown = 300  # seconds between scale actions (prevent thrashing)
}

# Scale out policy
resource "aws_autoscaling_policy" "scale_out" {
  name                   = "scale-out"
  scaling_adjustment     = 2
  adjustment_type        = "ChangeInCapacity"
  cooldown               = 300
  autoscaling_group_name = aws_autoscaling_group.api.name
}

# Target tracking: maintain 60% average CPU
resource "aws_autoscaling_policy" "cpu_target" {
  name                   = "cpu-target-tracking"
  policy_type            = "TargetTrackingScaling"
  autoscaling_group_name = aws_autoscaling_group.api.name

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 60.0  # keep average CPU at 60%
  }
}
```

**Scaling policies types:**
1. **Simple** — trigger one action: "CPU > 70% → add 1 instance"
2. **Step** — proportional: "CPU 70-80% → add 1, 80-90% → add 2, 90%+ → add 4"
3. **Target Tracking** — set a target metric value; AWS manages scale up/down automatically. Recommended.
4. **Scheduled** — "every weekday at 8am, scale to 10; at 10pm, scale to 2" (predictable traffic patterns)
5. **Predictive** — ML-based: AWS analyzes historical patterns and pre-warms capacity

---

### 2.4 RDS — Relational Database Service

Managed PostgreSQL/MySQL/Aurora. AWS handles backups, patching, failover.

**Multi-AZ deployment (Synchronous replication — High Availability):**
```
AZ-A                          AZ-B
┌──────────────┐              ┌──────────────┐
│  Primary RDS │──sync write──│ Standby RDS  │
│  (read+write)│              │  (no reads!) │
└──────────────┘              └──────────────┘

On primary failure: standby promoted, DNS CNAME updated (~60 seconds)
```
Multi-AZ is for **HA/failover** (not for scaling reads — the standby does NOT serve reads).

**Read Replicas (Asynchronous replication — Read Scaling):**
```
Primary RDS ──async──▶ Read Replica 1 (AZ-A)
            ──async──▶ Read Replica 2 (AZ-B)
            ──async──▶ Read Replica 3 (different region!)

App write: → Primary
App reads: → round-robin across read replicas
```
Read Replicas are for **scaling reads**. They lag slightly behind primary (eventual consistency, typically <1s).

**Aurora vs RDS PostgreSQL:**
- Aurora is AWS's proprietary MySQL/PostgreSQL-compatible engine
- **6 copies of data across 3 AZs** (built-in, not replicas)
- **15 read replicas** (vs 5 for standard RDS)
- **Aurora Serverless v2** — database capacity scales in/out per ACU (Aurora Capacity Units) — pay per second, scales to zero
- **Storage auto-scales** from 10GB to 128TB automatically
- Roughly 2× the cost of RDS, but handles failure and scaling dramatically better

**When to use what:**
- **RDS PostgreSQL Multi-AZ + Read Replicas**: standard web apps, cost-sensitive
- **Aurora (Provisioned)**: high-traffic apps that need 15 replicas and fast failover
- **Aurora Serverless v2**: highly variable workloads, dev/staging, infrequent access

---

### 2.5 ElastiCache — Managed Redis/Memcached

Managed caching layer. Most teams use Redis here.

**ElastiCache Redis Cluster Mode:**

```
Cluster Mode Disabled (single shard):
  Primary ──async──▶ Replica 1
          ──async──▶ Replica 2
  
  Max data: size of one node (e.g., r6g.xlarge = 26GB RAM)

Cluster Mode Enabled (multi-shard):
  Shard 1: Primary + 2 Replicas  → keys 0–5460
  Shard 2: Primary + 2 Replicas  → keys 5461–10922
  Shard 3: Primary + 2 Replicas  → keys 10923–16383

  Max data: N_shards × node_size (no single-node limit)
```

**Key config decisions:**
- Cluster mode disabled + multi-AZ replicas: <25GB data, simple setup
- Cluster mode enabled: >25GB, need to scale data horizontally
- Always enable **automatic failover** (replica promoted if primary dies)

**Node app connecting to ElastiCache:**
```javascript
const redis = require('ioredis');

// For Cluster Mode Enabled, use ioredis Cluster client
const cluster = new redis.Cluster([
  { host: 'my-cluster.abc123.clustercfg.use1.cache.amazonaws.com', port: 6379 }
], {
  redisOptions: {
    tls: {},  // ElastiCache requires TLS in transit
    // ElastiCache does NOT support AUTH in older versions; use VPC security groups
  }
});

// For single shard (cluster mode disabled), use regular client
const client = new redis.Redis({
  host: 'my-cluster.abc123.ng.0001.use1.cache.amazonaws.com',
  port: 6379,
  tls: {}
});
```

---

### 2.6 S3 — Simple Storage Service

**Capabilities:**
- Object storage (not a file system — no directory hierarchy, just keys)
- 99.999999999% (11 nines) durability — data replicated across 3+ AZs automatically
- Effectively unlimited storage (no capacity planning needed)
- Direct HTTPS access to objects (can serve static assets without a server)

**S3 for scalable architecture patterns:**

```
Pattern 1: Static assets offloaded from servers
  User → CloudFront (CDN) → S3 (origin)
  (No server involved for images, JS, CSS)

Pattern 2: Server-side file uploads bypass your API
  Client                  API Server            S3
    │                         │                  │
    │── "I need to upload" ──▶│                  │
    │                         │── presign URL ──▶│
    │◀── presigned URL ───────│◀─ return URL ────│
    │                         │                  │
    │── PUT directly to S3 ──────────────────────▶│
    │                         │                  │
  (Large uploads never hit your API servers)

Pattern 3: Event-driven processing
  Upload to S3 → S3 triggers Lambda → Lambda processes (resize, transcode, index)
```

**S3 presigned URL (Node.js):**
```javascript
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const { getSignedUrl } = require('@aws-sdk/s3-request-presigner');

const s3 = new S3Client({ region: 'us-east-1' });

async function getUploadUrl(key, contentType) {
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
  });

  // URL valid for 15 minutes — client uploads directly
  const url = await getSignedUrl(s3, command, { expiresIn: 900 });
  return url;
}

// API endpoint: client asks for upload URL
app.post('/api/upload-url', async (req, res) => {
  const { filename, contentType } = req.body;
  const key = `uploads/${req.user.id}/${Date.now()}-${filename}`;
  const url = await getUploadUrl(key, contentType);
  res.json({ url, key });
});
```

---

### 2.7 CloudFront — CDN

CDN with 400+ edge locations. Caches your content close to users.

```
Without CloudFront:
  User in Tokyo → us-east-1 (Virginia): ~180ms round trip

With CloudFront:
  User in Tokyo → Tokyo Edge Location: ~5ms
  (Tokyo edge serves cached content; only cache misses hit Virginia)
```

**What to cache:**
- Static assets: JS, CSS, images, fonts (cache for 1 year with content-hash filenames)
- API responses: GET requests with short TTL (60s) — reduces backend load dramatically
- Never cache: auth endpoints, POST/PUT/DELETE, personalized responses without vary headers

**CloudFront + S3 + ALB (common architecture):**
```
CloudFront Distribution
├── Origin 1: S3 bucket (for /static/*, /*.js, /*.css)
│     Cache TTL: 86400s (1 day)
└── Origin 2: ALB (for /api/*)
      Cache TTL: 0 (no cache) or 60s for public GETs
      Forward headers: Authorization, Cookie (to disable caching of auth'd responses)
```

---

### 2.8 SQS — Simple Queue Service

Fully managed message queue. Decouples producers from consumers.

```
Without queue:
  API → directly calls Image Processor
  If Image Processor is slow/down → API request fails/times out

With SQS:
  API → SQS queue ← Image Processor workers poll at their own pace
  If Image Processor is down → messages accumulate in queue → processed when it recovers
```

**Key SQS concepts:**
- **Standard Queue** — at-least-once delivery, best-effort ordering. Throughput: nearly unlimited.
- **FIFO Queue** — exactly-once processing, strict ordering. Throughput: 3,000 messages/sec with batching.
- **Visibility Timeout** — when a consumer reads a message, it becomes invisible for N seconds. If consumer doesn't delete it in time, it becomes visible again (retry).
- **Dead Letter Queue (DLQ)** — after N failed processing attempts, message moved here for inspection.
- **Long Polling** — consumer waits up to 20s for a message instead of returning empty immediately. Reduces API calls and cost.

**Node.js SQS consumer:**
```javascript
const { SQSClient, ReceiveMessageCommand, DeleteMessageCommand } = require('@aws-sdk/client-sqs');

const sqs = new SQSClient({ region: 'us-east-1' });
const QUEUE_URL = process.env.SQS_QUEUE_URL;

async function processMessages() {
  while (true) {
    const { Messages } = await sqs.send(new ReceiveMessageCommand({
      QueueUrl: QUEUE_URL,
      MaxNumberOfMessages: 10,    // batch up to 10
      WaitTimeSeconds: 20,        // long polling
      VisibilityTimeout: 30,      // processing must complete in 30s
    }));

    if (!Messages?.length) continue;

    await Promise.all(Messages.map(async (msg) => {
      try {
        const body = JSON.parse(msg.Body);
        await processJob(body);           // your actual work

        // Delete on success
        await sqs.send(new DeleteMessageCommand({
          QueueUrl: QUEUE_URL,
          ReceiptHandle: msg.ReceiptHandle,
        }));
      } catch (err) {
        console.error('Processing failed:', err);
        // Don't delete — message becomes visible again after VisibilityTimeout
        // After maxReceiveCount retries, SQS moves it to DLQ
      }
    }));
  }
}

processMessages();
```

---

### 2.9 Lambda — Serverless Compute

Run code without managing servers. Scales from 0 to 10,000 concurrent executions automatically.

**Billing:** Pay per invocation + GB-seconds of execution. Zero cost at zero traffic.

**Cold start:** First invocation (or after idle period) initializes the execution environment (~100ms–1s). Subsequent calls reuse the warm environment (<10ms overhead).

**Lambda use cases in scaling architectures:**
```
1. Event-driven processing:
   S3 upload → Lambda (resize image) → store in S3

2. Scheduled jobs:
   CloudWatch Events (cron) → Lambda (cleanup old records)

3. API backends (Lambda + API Gateway):
   HTTP request → API Gateway → Lambda → response
   (scales to 10,000 concurrent requests with no config)

4. Stream processing:
   DynamoDB Streams → Lambda (replicate to Elasticsearch)
   Kinesis → Lambda (real-time analytics)
```

**Lambda function (Node.js):**
```javascript
// handler.js
exports.handler = async (event) => {
  // event.Records for S3/SQS/Kinesis triggers
  // event for API Gateway HTTP event

  if (event.Records) {
    // SQS trigger
    for (const record of event.Records) {
      const body = JSON.parse(record.body);
      await processJob(body);
    }
    return { statusCode: 200 };
  }

  // API Gateway trigger
  const { httpMethod, path, body } = event;
  const data = JSON.parse(body || '{}');

  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ result: 'processed', data }),
  };
};
```

**Lambda limits to know:**
- Max execution time: 15 minutes
- Max memory: 10GB (CPU scales proportionally with memory)
- Max deployment package: 50MB zipped, 250MB unzipped
- Concurrent executions per account: 1,000 (soft limit, can be raised)

---

## 3. REFERENCE ARCHITECTURES

### 3.1 Three-Tier Web Application

```
Internet
    │
Route 53 (DNS)
    │
CloudFront (CDN)
    ├── /static/* → S3 bucket
    └── /api/* → ALB
              │
              └── Auto Scaling Group (EC2 t3.medium)
                  ├── Instance 1 (AZ-a) — Node.js API
                  ├── Instance 2 (AZ-b) — Node.js API
                  └── ... (scales 2–20)
                        │
              ┌─────────┴────────┐
              │                  │
         RDS Aurora         ElastiCache
         (Multi-AZ)         Redis Cluster
         Primary + Replica  (session, cache)
         AZ-a    AZ-b
```

### 3.2 Event-Driven Async Architecture

```
API Server
    │
    ├── POST /orders → SQS (order-queue)
    │                       │
    │                  Lambda/Worker (order-processor)
    │                       ├── writes to RDS
    │                       ├── sends email (SES)
    │                       └── on failure → DLQ
    │
    └── POST /images → S3 presigned URL
                           │
                      S3 Event → Lambda (image-processor)
                                      ├── resize image
                                      └── store thumbnail in S3
```

### 3.3 Auto-Scaling Cost Optimization

```
Time:  00:00   06:00   09:00   18:00   24:00
Load:   low     low     HIGH    MED     low

ASG config:
  Scheduled: 09:00 → min=4, desired=6  (pre-warm before traffic)
  Scheduled: 20:00 → min=2, desired=2  (scale down after peak)
  Target Tracking: CPU 60% → scale in/out dynamically between those boundaries

Spot instances for non-critical workers:
  Order processing workers: 100% Spot (if interrupted, SQS re-delivers messages)
  API servers: 70% On-Demand + 30% Spot (spot interruption causes ~30% capacity loss, still serving)
```

---

## 4. 🔑 KEY NOTES / MEMORY ANCHORS

- **AZ = independent failure domain.** Deploy in 2+ AZs in every region. One AZ dies → you survive.
- **Multi-AZ RDS ≠ Read Replicas.** Multi-AZ is for failover (standby does NOT serve reads). Read Replicas are for read scaling.
- **S3 is eventually consistent for overwrites** — a PUT then immediate GET might return the old object (in practice this is now milliseconds, but it's not synchronous).
- **ASG + ALB = the horizontal scaling combo.** ASG adds/removes EC2; ALB distributes traffic automatically.
- **Target Tracking scaling is the easiest to get right** — set target CPU %, AWS figures out the math.
- **Presigned URLs** let clients upload directly to S3, bypassing your API server entirely. Critical for file upload architectures.
- **SQS visibility timeout must be longer than your processing time** — otherwise you'll process the same message twice.
- **Lambda cold starts matter for latency-sensitive APIs** — use Provisioned Concurrency for low-latency Lambda, or use EC2 + ALB instead.
- **CloudFront is not just for static assets** — you can put APIs behind it too. URL path-based routing selects between S3 and ALB origins.
- **ElastiCache is in your VPC** — no public internet access. Connect from EC2/Lambda in the same VPC.
- **Reserved Instances for baseline + Spot for burst** = the cost-optimal EC2 strategy for most workloads.

---

## 5. WHAT'S CHALLENGING

1. **IAM permissions are complex** — every AWS service interaction requires IAM roles and policies. Getting least-privilege right without breaking things is genuinely hard. Use `aws:RequestedRegion` conditions, resource-level policies, and IAM Access Analyzer.

2. **VPC networking** — subnets, route tables, security groups, NACLs, NAT gateways, VPC peering, PrivateLink. Easy to misconfigure and hard to debug.

3. **Cold starts in Lambda** — for Node.js, cold start is ~200ms. For Java with Spring Boot, it can be 5-10 seconds. Mitigation: keep functions warm with scheduled pings, use Provisioned Concurrency, or switch to lighter runtimes.

4. **ASG scaling lag** — it takes 2–5 minutes to launch, bootstrap, and health-check a new EC2 instance. Your servers might be overloaded for 3 minutes during a spike before new capacity arrives. Mitigation: pre-warm with Scheduled Scaling before known traffic spikes.

5. **Data transfer costs** — AWS charges for data leaving a region (egress). Cross-AZ data transfer also has costs. Large-scale systems can spend significantly on data transfer. Use VPC endpoints for services like S3 to avoid NAT gateway costs.

6. **RDS connection limits** — RDS has max connection limits (e.g., db.t3.medium supports ~170 max connections). With 20 EC2 instances × 10 connection pool size = 200 connections → you exceed the limit. Solution: **RDS Proxy** (connection pooler as a managed service).

7. **SQS at-least-once delivery** — Standard SQS can deliver a message more than once. Your processing code must be **idempotent** — running twice must produce the same result.

---

## 6. USE CASES (Real Companies)

| Company | AWS Scaling Approach |
|---|---|
| **Netflix** | All-in on AWS. Multi-region active-active. Uses Chaos Engineering (Chaos Monkey) to test failure. Their Hystrix circuit breaker handles region failures. |
| **Airbnb** | Heavily uses RDS Aurora, ElastiCache, and SQS. Their data platform runs on EMR (Hadoop/Spark on EC2). |
| **Slack** | Multi-region on AWS. WebSocket connections via their own servers on EC2, real-time data on Vitess (MySQL sharding) with ElastiCache for hot data. |
| **Lyft** | AWS with Kubernetes (EKS). uses DynamoDB for ride matching, SQS for async driver dispatch. |
| **NASA JPL** | Used AWS to stream Mars Perseverance rover landing to millions simultaneously. Scaled to thousands of CloudFront nodes and Lambda-backed APIs in hours. |

---

## 7. BEST PRACTICES

1. **Deploy in at least 2 AZs** always. No exceptions for production.

2. **Use IAM roles, never IAM access keys on EC2** — EC2 instance profiles let your code call AWS APIs without credentials in code or environment variables.

3. **Never hardcode secrets** — use AWS Secrets Manager or Parameter Store. Rotate automatically.

4. **Set up WAF on your ALB** — AWS WAF rules can block SQLi, XSS, and rate-limit at the CDN layer before traffic hits your servers.

5. **Use RDS Proxy for connection pooling** — prevents connection exhaustion when you have many EC2 instances or Lambda functions talking to RDS.

6. **Enable VPC Flow Logs and CloudTrail** — for security auditing and incident response.

7. **Tag everything** — `Environment=prod`, `Team=backend`, `CostCenter=123`. AWS Cost Explorer needs tags to break down bills.

8. **Use S3 Lifecycle policies** — automatically move old objects to S3-IA (Infrequent Access) after 30 days, Glacier after 90 days. Reduces storage costs dramatically.

9. **Set billing alarms** — CloudWatch billing alarm at 80% of your budget. AWS bills can surprise you.

10. **Use Terraform or CDK for infrastructure** — never click-ops in production. Infrastructure as Code enables reproducibility, review, and rollback.

---

## 8. HANDS-ON EXERCISES

### Exercise 1 — Deploy a Node.js API with ALB + ASG (AWS CLI)

```bash
# 1. Create a launch template
aws ec2 create-launch-template \
  --launch-template-name api-template \
  --version-description "v1" \
  --launch-template-data '{
    "ImageId": "ami-0c02fb55956c7d316",
    "InstanceType": "t3.micro",
    "IamInstanceProfile": { "Name": "ec2-api-role" },
    "UserData": "'$(base64 -w0 <<'EOF'
#!/bin/bash
yum update -y
curl -fsSL https://rpm.nodesource.com/setup_18.x | bash -
yum install -y nodejs
npm install -g pm2
git clone https://github.com/yourrepo/api.git /app
cd /app && npm install
pm2 start app.js --name api
pm2 startup systemd -u ec2-user --hp /home/ec2-user
EOF
)'"
  }'

# 2. Create target group
aws elbv2 create-target-group \
  --name api-tg \
  --protocol HTTP \
  --port 3000 \
  --vpc-id vpc-xxxxxxxx \
  --health-check-path /health \
  --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# 3. Create ALB
aws elbv2 create-load-balancer \
  --name api-alb \
  --subnets subnet-aaaa subnet-bbbb \
  --security-groups sg-xxxxxxxx

# 4. Create Auto Scaling Group
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name api-asg \
  --launch-template LaunchTemplateName=api-template,Version='$Latest' \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 2 \
  --target-group-arns arn:aws:elasticloadbalancing:... \
  --health-check-type ELB \
  --health-check-grace-period 120 \
  --availability-zones us-east-1a us-east-1b

# 5. Attach target tracking scaling policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name api-asg \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 60.0
  }'
```

---

### Exercise 2 — S3 Presigned URL Upload + Lambda Processing

```javascript
// api/upload.js — generates presigned URL
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const { getSignedUrl } = require('@aws-sdk/s3-request-presigner');
const { v4: uuidv4 } = require('uuid');

const s3 = new S3Client({ region: process.env.AWS_REGION });

app.post('/api/files/upload-url', async (req, res) => {
  const { filename, contentType, size } = req.body;

  // Validate
  if (size > 100 * 1024 * 1024) {
    return res.status(400).json({ error: 'Max file size is 100MB' });
  }

  const key = `uploads/${req.user.id}/${uuidv4()}/${filename}`;

  const url = await getSignedUrl(s3, new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
    ContentLength: size,
    // Server-side encrypt with AWS KMS
    ServerSideEncryption: 'aws:kms',
  }), { expiresIn: 300 }); // 5 min to complete upload

  // Record the pending upload in DB
  await db.query(
    'INSERT INTO uploads (user_id, s3_key, status) VALUES ($1, $2, $3)',
    [req.user.id, key, 'pending']
  );

  res.json({ uploadUrl: url, key });
});
```

```javascript
// lambda/processUpload.js — triggered by S3 event
exports.handler = async (event) => {
  const { Records } = event;

  for (const record of Records) {
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, ' '));
    const size = record.s3.object.size;

    console.log(`Processing upload: ${key} (${size} bytes)`);

    // 1. Update DB status
    await db.query(
      "UPDATE uploads SET status='processing' WHERE s3_key=$1",
      [key]
    );

    // 2. Generate a thumbnail (example)
    await sharp(/* download from S3 */)
      .resize(200, 200)
      .toBuffer();

    // 3. Upload thumbnail
    await s3.send(new PutObjectCommand({
      Bucket: process.env.S3_BUCKET,
      Key: key.replace('uploads/', 'thumbnails/'),
      Body: thumbnailBuffer,
      ContentType: 'image/jpeg',
    }));

    // 4. Mark complete
    await db.query(
      "UPDATE uploads SET status='done' WHERE s3_key=$1",
      [key]
    );
  }
};
```

---

### Exercise 3 — SQS Worker Pattern (Local Simulation)

```javascript
// sqs-worker-sim.js
// Simulates the SQS producer+consumer pattern locally without real AWS

class MockSQS {
  constructor() {
    this.queue = [];
    this.dlq = [];
    this.visibleAt = new Map(); // receiptHandle -> visible-at timestamp
  }

  sendMessage(body) {
    const handle = `receipt_${Date.now()}_${Math.random()}`;
    this.queue.push({ Body: JSON.stringify(body), ReceiptHandle: handle, attempts: 0 });
    console.log(`[SQS] Enqueued: ${JSON.stringify(body)}`);
  }

  receiveMessages(maxMessages = 5, visibilityTimeoutMs = 5000) {
    const now = Date.now();
    const available = this.queue.filter(m => {
      const visAt = this.visibleAt.get(m.ReceiptHandle) || 0;
      return now >= visAt;
    });

    const batch = available.slice(0, maxMessages);
    batch.forEach(m => this.visibleAt.set(m.ReceiptHandle, now + visibilityTimeoutMs));
    return batch;
  }

  deleteMessage(handle) {
    const idx = this.queue.findIndex(m => m.ReceiptHandle === handle);
    if (idx >= 0) this.queue.splice(idx, 1);
  }

  requeueOrDead(msg, maxRetries = 3) {
    msg.attempts++;
    if (msg.attempts >= maxRetries) {
      this.dlq.push(msg);
      this.queue.splice(this.queue.indexOf(msg), 1);
      console.log(`[DLQ] Moved to dead-letter after ${maxRetries} attempts`);
    } else {
      this.visibleAt.set(msg.ReceiptHandle, Date.now() + 1000); // visible again in 1s
    }
  }
}

// Producer
const sqs = new MockSQS();
for (let i = 1; i <= 5; i++) {
  sqs.sendMessage({ jobId: i, type: 'image-resize', payload: `file_${i}.jpg` });
}

// Consumer
async function runWorker() {
  let processed = 0;
  while (processed < 5) {
    const msgs = sqs.receiveMessages(2, 2000);
    if (!msgs.length) { await new Promise(r => setTimeout(r, 100)); continue; }

    for (const msg of msgs) {
      const job = JSON.parse(msg.Body);
      console.log(`[Worker] Processing job ${job.jobId}...`);

      try {
        // Simulate occasional failure
        if (job.jobId === 3) throw new Error('Processing failed for job 3');
        await new Promise(r => setTimeout(r, 200)); // simulate work
        sqs.deleteMessage(msg.ReceiptHandle);
        console.log(`[Worker] ✅ Job ${job.jobId} done`);
        processed++;
      } catch (err) {
        console.log(`[Worker] ❌ Job ${job.jobId} failed: ${err.message}`);
        sqs.requeueOrDead(msg);
      }
    }
  }
  console.log('\n[DLQ] Messages:', sqs.dlq.map(m => JSON.parse(m.Body).jobId));
}

runWorker();
```

---

## 9. PROS & CONS

| Pros | Cons |
|---|---|
| Instant elasticity — scale in minutes, not months | Vendor lock-in — migrating off AWS is painful |
| Managed services reduce operational burden | Costs can spiral without budget controls and tagging |
| Global reach — deploy in any of 30+ regions quickly | IAM and VPC complexity has a steep learning curve |
| Pay-per-use — zero cost at zero traffic (Lambda, Aurora Serverless) | Data egress charges can surprise at scale |
| Built-in HA primitives — Multi-AZ, replication, failover | Some managed services (RDS, ElastiCache) still require sizing/capacity decisions |
| Ecosystem — everything integrates natively | Cold starts in Lambda can affect latency-critical paths |

---

## 10. INTERVIEW CHEAT SHEET

**Q: How do you handle a 10× traffic spike on AWS?**  
A: ASG with Target Tracking (CPU %) auto-adds EC2 instances. For predictable spikes (Black Friday), add Scheduled Scaling to pre-warm. Stateless backends behind ALB + stateful data in RDS + ElastiCache means any new instance is immediately useful.

**Q: Difference between RDS Multi-AZ and Read Replicas?**  
A: Multi-AZ = synchronous standby in another AZ for automatic failover (HA). The standby does NOT serve reads. Read Replicas = async copies that serve read traffic (scaling). You often use both together: Multi-AZ primary + multiple read replicas.

**Q: How would you design file upload handling for a large API?**  
A: Client requests a presigned URL from your API. Client uploads directly to S3 (bypassing your servers). S3 event triggers Lambda to process the file. This scales infinitely without any server handling file bytes.

**Q: How do you avoid Lambda cold starts in a latency-sensitive path?**  
A: Option 1 — Provisioned Concurrency (keep N Lambda instances warm, costs money). Option 2 — keep functions lightweight (no heavy dependencies in cold path). Option 3 — use EC2 + ALB instead for <10ms latency requirements.

**Q: What is SQS visibility timeout and why does it matter?**  
A: When a consumer reads a message, it becomes invisible to other consumers for the visibility timeout duration. If processing completes, the consumer deletes it. If processing fails or the consumer crashes, the message becomes visible again after the timeout and another consumer retries it. The timeout must be longer than your max processing time, otherwise you'll double-process messages.

---

## 11. REFERENCES

### Official Documentation
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/)
- [RDS Multi-AZ vs Read Replicas](https://aws.amazon.com/rds/features/multi-az/)
- [S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

### Books
- 📘 **AWS Certified Solutions Architect Study Guide** — Ben Piper & David Clinton — comprehensive service coverage
- 📗 **Cloud Native Patterns** — Cornelia Davis — designing systems for elasticity
- 📙 **System Design Interview Vol. 2** — Alex Xu — Chapter on designing for scale with cloud services

### Real Projects / Tools
| Tool | Purpose |
|---|---|
| [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws) | Infrastructure as Code for all AWS resources |
| [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/) | Define AWS infra in TypeScript/Python |
| [LocalStack](https://github.com/localstack/localstack) | Run AWS services locally (S3, SQS, Lambda, DynamoDB) — invaluable for dev |
| [aws-sdk-js-v3](https://github.com/aws/aws-sdk-js-v3) | Official Node.js/TypeScript SDK, modular (tree-shakeable) |
| [aws-nuke](https://github.com/rebuy-de/aws-nuke) | Delete all resources in an AWS account (dev cleanup) |

---

*← [SD-05: Load Balancer](sd-05-load-balancer.md) | [SD-07: Docker For Backend Engineers](sd-07-docker-for-backend-engineers.md) →*
