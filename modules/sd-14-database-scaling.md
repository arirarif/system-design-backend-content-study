# SD-14: Database Scaling & Monitoring

> **Track:** System Design · **Module:** 14 of 18  
> **Navigation:** ← [SD-13: Tracing & Instrumentation — OpenTelemetry](sd-13-opentelemetry.md) | [SD-15: Kubernetes For Application Developers](sd-15-kubernetes.md) →

---

## 1. WHY DATABASE SCALING EXISTS

**The single database bottleneck:**

```
All services → one PostgreSQL server
              ↑ CPU: 100% at 5,000 queries/sec
              ↑ Disk I/O: saturated
              ↑ RAM: out of memory (no buffer cache)
              ↑ Connections: 200 max, all exhausted
              Result: queries queue, latency climbs, timeouts begin
```

**What scaling solves:**
- Read replicas: route SELECT queries to replicas → primary handles only writes
- Connection pooling: share 200 DB connections across 10,000 app connections
- Replication: copies of data for HA and read scale
- Sharding: split data across nodes for write scale beyond a single machine

---

## 2. ACID — THE FOUNDATION

Every scaling decision involves trading off one or more ACID properties. You must know what you're giving up.

### Atomicity (All or Nothing)

A transaction either fully commits or fully rolls back. No partial state.

```sql
-- Atomicity: both must succeed or both must fail
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- debit
  UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- credit
COMMIT;
-- If credit fails, debit is rolled back. Balance is never in a partial state.
```

**How PostgreSQL achieves it:** Write-Ahead Log (WAL). Every change is written to WAL before modifying the actual data page. On crash, incomplete WAL entries are never applied.

### Consistency (Valid State to Valid State)

Only valid data can be written. Constraints (UNIQUE, FK, CHECK) are enforced. Business rules enforced in transactions.

```sql
ALTER TABLE accounts ADD CONSTRAINT positive_balance CHECK (balance >= 0);
-- A debit that would make balance negative is rejected — database stays consistent
```

### Isolation (Transactions Don't Interfere)

Concurrent transactions behave as if run sequentially. Four isolation levels (strongest first):

```
SERIALIZABLE:
  Transactions behave as if run one at a time.
  Prevents: dirty reads, non-repeatable reads, phantom reads
  Cost: highest contention, potential serialization failures

REPEATABLE READ:
  Same row read twice in same transaction returns same data.
  Prevents: dirty reads, non-repeatable reads
  Allows: phantom reads (new rows can appear from other transactions)
  PostgreSQL default for REPEATABLE READ: actually prevents phantoms too (MVCC)

READ COMMITTED (default in PostgreSQL):
  Only reads committed data.
  Prevents: dirty reads
  Allows: non-repeatable reads, phantom reads

READ UNCOMMITTED:
  Can read uncommitted data from other transactions (dirty reads).
  Rarely used. Not supported by PostgreSQL (treated as READ COMMITTED).
```

**Common problems isolation levels prevent:**

| Problem | Description | Example |
|---|---|---|
| Dirty Read | Read uncommitted data from another transaction | T1 writes then aborts; T2 already read the uncommitted value |
| Non-Repeatable Read | Same row returns different value when read twice | T1 reads row; T2 updates it; T1 reads again — different value |
| Phantom Read | Same query returns different rows when run twice | T1 runs COUNT(*); T2 inserts; T1 runs COUNT(*) again — different count |
| Lost Update | Two transactions both read then update a row | T1 and T2 both read balance=100, both subtract 10, both write 90 → lost one debit |

### Durability (Committed Data Survives Crashes)

Once committed, data survives power loss, crashes, and restarts.

**How PostgreSQL achieves it:** `fsync()` flushes WAL to disk on commit. Data page changes are written to disk asynchronously, but WAL is the guarantee. On restart, PostgreSQL replays the WAL to restore committed state.

---

## 3. CONCURRENCY PATTERNS AND LOCKING

### Optimistic Locking (High-Read, Low-Conflict Scenarios)

```javascript
// Application-level optimistic lock using version column
// No DB lock held — assume no conflict, check on update

// 1. Read with version
const { rows: [product] } = await pool.query(
  'SELECT id, stock, version FROM products WHERE id = $1',
  [productId]
);

// 2. Attempt update only if version hasn't changed
const result = await pool.query(
  `UPDATE products 
   SET stock = stock - $1, version = version + 1 
   WHERE id = $2 AND version = $3
   RETURNING *`,
  [quantity, productId, product.version]
);

if (result.rowCount === 0) {
  // Someone else updated between our read and write — retry
  throw new ConflictError('Product was updated by another transaction, please retry');
}
```

**Use when:** Low conflict rate (most updates don't collide). High-read, occasional-write workloads.  
**Downside:** Retry logic required. Under high contention, many retries → worse performance than pessimistic locking.

### Pessimistic Locking (SELECT FOR UPDATE)

```javascript
// Row-level lock: blocks other transactions from modifying the row
const client = await pool.connect();
try {
  await client.query('BEGIN');
  
  // Lock the row for the duration of this transaction
  const { rows: [account] } = await client.query(
    'SELECT id, balance FROM accounts WHERE id = $1 FOR UPDATE',
    [accountId]
  );
  // Other transactions trying SELECT FOR UPDATE on this row will WAIT here
  
  if (account.balance < amount) {
    throw new Error('Insufficient funds');
  }
  
  await client.query(
    'UPDATE accounts SET balance = balance - $1 WHERE id = $2',
    [amount, accountId]
  );
  
  await client.query('COMMIT');
} catch (err) {
  await client.query('ROLLBACK');
  throw err;
} finally {
  client.release();
}
```

**`FOR UPDATE` variants:**
- `FOR UPDATE` — exclusive lock (no reads or writes from other transactions)
- `FOR SHARE` — shared lock (other readers OK, writers block)
- `FOR UPDATE SKIP LOCKED` — skip locked rows instead of waiting (great for job queues)
- `FOR UPDATE NOWAIT` — fail immediately if row is locked (no waiting)

**`SKIP LOCKED` for job queues:**
```sql
-- Multiple workers compete for jobs without blocking each other
BEGIN;
SELECT id, payload FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;  -- each worker grabs a different unclaimed job

UPDATE jobs SET status = 'processing' WHERE id = $1;
COMMIT;
```

---

## 4. REPLICATION

### Master-Slave (Primary-Replica) Replication

```
Write path:    Application → Primary (read + write)
Read path:     Application → Replica 1, Replica 2 (read only)

Primary:  WAL segments → streamed to replicas continuously
Replica:  applies WAL → eventually consistent with primary
          (read lag: typically 1–100ms)
```

**PostgreSQL streaming replication setup (conceptual):**

```bash
# On primary: postgresql.conf
wal_level = replica
max_wal_senders = 5
wal_keep_size = 256MB

# On primary: pg_hba.conf
host replication replication_user replica_ip/32 md5

# On replica: recovery.conf / postgresql.conf (PG12+)
primary_conninfo = 'host=primary_ip user=replication_user password=secret'
hot_standby = on   # allow read queries on replica
```

**Application-level routing:**
```javascript
// Connection pool routing: writes to primary, reads to replica
const primaryPool = new Pool({ host: process.env.DB_PRIMARY_HOST });
const replicaPool = new Pool({ host: process.env.DB_REPLICA_HOST });

async function query(sql, params, options = {}) {
  const pool = options.write ? primaryPool : replicaPool;
  return pool.query(sql, params);
}

// Usage
await query('INSERT INTO orders ...', [...], { write: true });
await query('SELECT * FROM orders WHERE ...', [...]);  // reads go to replica
```

### Synchronous vs Asynchronous Replication

| | Asynchronous (default) | Synchronous |
|---|---|---|
| How | Primary commits, then streams WAL to replica | Primary waits for replica to confirm WAL receipt before committing |
| RPO (data loss on failure) | Up to replication lag (~100ms) can be lost | Zero data loss |
| Write latency | +0ms (no replica wait) | +network RTT to replica (adds 1–5ms) |
| Availability | Primary can continue if replica is down | If replica goes down, all writes block |
| Use for | Performance-sensitive, tolerate tiny RPO | Financial systems, audit logs |

**PostgreSQL synchronous replication:**
```sql
-- postgresql.conf on primary
synchronous_standby_names = 'replica1'  -- wait for this replica to confirm
synchronous_commit = on

-- Now every COMMIT waits for replica1 to confirm WAL receipt
-- Trade: +network RTT latency per commit, zero data loss
```

### Master-Master (Multi-Primary) Replication

```
App Server 1 → Primary A (write)    Primary B (write) ← App Server 2
               ↕ bidirectional replication ↕
               
Conflict: App 1 sets user.email = 'a@a.com'
          App 2 sets user.email = 'b@b.com' (same row, same time)
          → conflict resolution required (last-write-wins, custom logic, or error)
```

**Pros:** Write scalability, geographic distribution (write to nearest node)  
**Cons:** Conflict resolution complexity, eventual (not strong) consistency  
**Tools:** PostgreSQL + BDR (Bi-Directional Replication), CockroachDB, PlanetScale

---

## 5. REPLICATION ARCHITECTURE PATTERNS

### Snapshot Replication

Full copy of the dataset at a point in time. Good for analytics, reporting, and DR cold standby.

```bash
# PostgreSQL base backup
pg_basebackup -h primary -U replication_user -D /var/lib/postgresql/data -Fp -Xs -P
# Creates a complete copy that can start as a replica
```

### Transactional Replication (Log Shipping)

Every committed transaction's WAL is sent to replicas. The default PostgreSQL streaming replication.

### Logical Replication (Table-Level)

Replicates specific tables or operations. Useful for:
- Replicating only some tables to a reporting DB
- Zero-downtime schema migrations (replicate to new schema, cut over)
- Cross-version replication (PG 14 → PG 15)

```sql
-- On source: create a publication
CREATE PUBLICATION orders_pub FOR TABLE orders, order_items;

-- On destination: subscribe
CREATE SUBSCRIPTION orders_sub 
  CONNECTION 'host=source_primary user=replicator password=secret dbname=mydb'
  PUBLICATION orders_pub;
```

---

## 6. CONNECTION POOLING — PgBouncer

PostgreSQL allows ~100–200 max connections. Each connection uses ~5–10MB RAM. At 10,000 application connections → 50–100GB RAM wasted.

**PgBouncer** sits between your apps and PostgreSQL, multiplexing thousands of client connections into a small pool of actual DB connections.

```
10,000 App Connections → PgBouncer → 100 PostgreSQL Connections
                        ↑ pools and reuses connections
```

```ini
# pgbouncer.ini
[databases]
mydb = host=postgres port=5432 dbname=mydb

[pgbouncer]
listen_port = 6432
listen_addr = *
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

pool_mode = transaction  # release connection after each transaction (not session)
max_client_conn = 10000  # max app connections
default_pool_size = 100  # actual DB connections
min_pool_size = 10
reserve_pool_size = 5    # emergency reserve for timeout connections
```

**Pool modes:**
- `session` — one DB connection per app session (like no pooling)
- `transaction` — release connection after each transaction (most common)
- `statement` — release after each statement (can't use multi-statement transactions)

**Docker Compose with PgBouncer:**
```yaml
pgbouncer:
  image: bitnami/pgbouncer:latest
  environment:
    POSTGRESQL_HOST: postgres
    POSTGRESQL_PORT: 5432
    PGBOUNCER_DATABASE: mydb
    PGBOUNCER_POOL_MODE: transaction
    PGBOUNCER_MAX_CLIENT_CONN: 10000
    PGBOUNCER_DEFAULT_POOL_SIZE: 100
  ports:
    - "6432:6432"
```

---

## 7. CONCURRENCY IN MULTIPLE SERVER ENVIRONMENTS

### The Lost Update Problem at Scale

```
Time  | App Server 1              | App Server 2
------|---------------------------|---------------------------
T1    | READ inventory = 10       | READ inventory = 10
T2    |                           | WRITE inventory = 10 - 1 = 9
T3    | WRITE inventory = 10 - 1 = 9  ← overwrites App 2's update!
Result: inventory = 9, but 2 items were sold. Off by 1.
```

**Solution 1: Database-level atomic update:**
```sql
-- Don't read then write — update atomically
UPDATE inventory SET stock = stock - 1 WHERE product_id = $1 AND stock > 0;
-- rowCount = 0 means out of stock (or concurrent update took the last one)
```

**Solution 2: SELECT FOR UPDATE (pessimistic lock):**
```sql
BEGIN;
SELECT stock FROM inventory WHERE product_id = $1 FOR UPDATE;
-- blocks other transactions until we commit
UPDATE inventory SET stock = stock - 1 WHERE product_id = $1;
COMMIT;
```

**Solution 3: Optimistic lock with version (shown in §3 above)**

---

## 8. DATABASE MONITORING — KEY METRICS

### Metrics to Track

```sql
-- Active connections per state
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;
-- idle: waiting for query
-- active: executing query
-- idle in transaction: transaction open but idle (BUG — don't leave transactions open)

-- Long-running queries (> 5 seconds)
SELECT pid, now() - query_start AS duration, query, state
FROM pg_stat_activity
WHERE state != 'idle' AND now() - query_start > interval '5 seconds'
ORDER BY duration DESC;

-- Table bloat / dead rows (need VACUUM)
SELECT relname, n_live_tup, n_dead_tup,
       round(n_dead_tup * 100.0 / NULLIF(n_live_tup + n_dead_tup, 0), 1) AS dead_pct
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- Index usage (find unused indexes)
SELECT relname AS table, indexrelname AS index, idx_scan AS scans
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;

-- Cache hit ratio (should be > 99% in production)
SELECT round(
  100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2
) AS cache_hit_ratio
FROM pg_stat_database
WHERE datname = current_database();

-- Replication lag
SELECT client_addr, 
       pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn) AS send_lag_bytes,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replay_lag_bytes
FROM pg_stat_replication;
```

### Key Metric Thresholds

| Metric | Healthy | Warning | Critical |
|---|---|---|---|
| Active connections | < 50% of max_connections | 70–80% | > 80% |
| Cache hit ratio | > 99% | 95–99% | < 95% (add RAM) |
| Query p99 latency | < 50ms | 50–200ms | > 200ms |
| Dead row % per table | < 5% | 5–10% (schedule VACUUM) | > 10% |
| Replication lag | < 100ms | 100ms–1s | > 1s |
| Disk usage | < 70% | 70–85% | > 85% |

---

## 9. SCALING PATTERNS

### Vertical Scaling (Scale Up)

Upgrade the DB server: more RAM, faster CPU, faster NVMe disks, more IOPS.

```
t3.small (2 vCPU, 2GB) → r6g.2xlarge (8 vCPU, 64GB RAM)
```

**RAM is the single biggest lever** — PostgreSQL caches data in shared_buffers. If your working set fits in RAM, most reads never touch disk. Rule of thumb: `shared_buffers` = 25% of RAM.

```
# postgresql.conf tuning
shared_buffers = 16GB           # 25% of 64GB RAM
effective_cache_size = 48GB     # estimate of OS + PG cache (guides planner)
work_mem = 64MB                 # per-operation sort/hash memory (careful: per query, multiplicative)
maintenance_work_mem = 2GB      # for VACUUM, CREATE INDEX
wal_compression = on            # reduce WAL volume
checkpoint_completion_target = 0.9
```

### Horizontal Read Scaling (Read Replicas)

Route SELECTs to replicas. Add more replicas until reads are satisfied.

```
Primary: writes only (~20% of load)
Replica 1: reads (~40% of load)  
Replica 2: reads (~40% of load)

Scale: add Replica 3, 4... as read load grows
```

### Horizontal Write Scaling (Sharding)

Split data across multiple primary databases by a shard key.

```
Strategy: shard by user_id

Shard 1 (users 0–499,999):     Primary A + Replica A
Shard 2 (users 500k–999,999):  Primary B + Replica B
Shard 3 (users 1M–1.499M):     Primary C + Replica C

Query for user 750,000:
  hash(750000) % 3 → shard 2 → Primary B
```

**Challenges:**
- Cross-shard queries (JOINs across different databases) are hard
- Shard rebalancing when adding nodes is complex
- Hotspots (some shards busier than others)

**PostgreSQL sharding tools:** Citus (extension), pg_partman (time/range partitioning), application-level routing.

---

## 10. HANDS-ON EXERCISES

### Exercise 1 — Observe Isolation Levels in PostgreSQL

```bash
# Two psql sessions showing isolation behavior
```

```sql
-- SESSION 1: Terminal 1
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE id = 1;  -- shows 1000

-- SESSION 2: Terminal 2 (in a separate psql window)
BEGIN;
UPDATE accounts SET balance = 900 WHERE id = 1;
-- NOT COMMITTED YET

-- SESSION 1: Read again (READ COMMITTED — won't see uncommitted data)
SELECT balance FROM accounts WHERE id = 1;  -- still 1000 (dirty read prevented)

-- SESSION 2: Commit
COMMIT;

-- SESSION 1: Read again
SELECT balance FROM accounts WHERE id = 1;  -- now 900 (non-repeatable read!)
COMMIT;
```

```sql
-- Repeat with REPEATABLE READ
-- SESSION 1:
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1;  -- 900

-- SESSION 2:
UPDATE accounts SET balance = 800 WHERE id = 1;
COMMIT;

-- SESSION 1 (same transaction):
SELECT balance FROM accounts WHERE id = 1;  -- still 900! (non-repeatable read prevented)
COMMIT;
```

---

### Exercise 2 — SELECT FOR UPDATE SKIP LOCKED (Job Queue)

```sql
-- Create job queue table
CREATE TABLE jobs (
  id SERIAL PRIMARY KEY,
  payload JSONB,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

INSERT INTO jobs (payload) VALUES 
  ('{"task": "send_email", "to": "a@a.com"}'),
  ('{"task": "resize_image", "url": "img1.jpg"}'),
  ('{"task": "send_email", "to": "b@b.com"}');
```

```javascript
// worker.js — multiple workers compete without blocking
async function claimJob(workerId) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    
    const { rows } = await client.query(`
      SELECT id, payload FROM jobs
      WHERE status = 'pending'
      ORDER BY created_at
      LIMIT 1
      FOR UPDATE SKIP LOCKED
    `);
    
    if (rows.length === 0) {
      await client.query('ROLLBACK');
      return null;
    }
    
    const job = rows[0];
    await client.query(
      "UPDATE jobs SET status = 'processing' WHERE id = $1",
      [job.id]
    );
    
    await client.query('COMMIT');
    
    console.log(`Worker ${workerId} claimed job ${job.id}: ${JSON.stringify(job.payload)}`);
    return job;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

// Run 3 workers in parallel — each claims a different job (SKIP LOCKED prevents contention)
await Promise.all([claimJob('W1'), claimJob('W2'), claimJob('W3')]);
```

---

### Exercise 3 — Monitoring Query with pg_stat_activity

```javascript
// db-monitor.js
const { Pool } = require('pg');
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function getDatabaseStats() {
  const [connections, slowQueries, cacheHit, replication] = await Promise.all([
    pool.query(`
      SELECT state, count(*) as count
      FROM pg_stat_activity
      WHERE datname = current_database()
      GROUP BY state ORDER BY count DESC
    `),
    pool.query(`
      SELECT pid, round(extract(epoch from (now() - query_start))::numeric, 1) AS seconds,
             left(query, 100) AS query_snippet, state
      FROM pg_stat_activity
      WHERE state != 'idle' 
        AND now() - query_start > interval '1 second'
        AND datname = current_database()
      ORDER BY seconds DESC LIMIT 10
    `),
    pool.query(`
      SELECT round(100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2) AS cache_hit_ratio
      FROM pg_stat_database WHERE datname = current_database()
    `),
    pool.query(`
      SELECT client_addr,
             pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
      FROM pg_stat_replication
    `).catch(() => ({ rows: [] })) // not available on replicas
  ]);
  
  console.log('\n=== DB Health Stats ===');
  console.log('Connections by state:', connections.rows);
  console.log('Cache hit ratio:', cacheHit.rows[0]?.cache_hit_ratio + '%');
  console.log('Slow queries:', slowQueries.rows);
  if (replication.rows.length > 0) {
    console.log('Replication lag:', replication.rows);
  }
}

setInterval(getDatabaseStats, 5000);
```

---

## 11. 🔑 KEY NOTES / MEMORY ANCHORS

- **ACID = Atomicity, Consistency, Isolation, Durability** — know what each means. Distributed systems often trade one of these away.
- **READ COMMITTED is PostgreSQL's default isolation** — prevents dirty reads but allows non-repeatable reads and phantom reads.
- **SELECT FOR UPDATE SKIP LOCKED = distributed job queue pattern** — multiple workers claim different rows without blocking each other. Built-in to PostgreSQL.
- **Optimistic lock = version column; Pessimistic lock = SELECT FOR UPDATE** — use optimistic for low-contention, pessimistic for high-contention.
- **idle in transaction is a bug warning** — an open transaction holding locks. Find with `pg_stat_activity`. Set `idle_in_transaction_session_timeout = 30s`.
- **shared_buffers = 25% RAM** — the single biggest PostgreSQL performance lever. Most queries should be served from buffer cache (cache hit ratio > 99%).
- **Async replication = possible RPO > 0** — a few milliseconds of committed data can be lost on primary failure. Use synchronous replication for zero RPO.
- **PgBouncer in transaction mode** = 10,000 app connections → 100 actual DB connections. Required at scale.
- **Logical replication enables zero-downtime migrations** — replicate to new schema while old schema serves traffic, cut over when caught up.
- **Vacuuming matters** — PostgreSQL uses MVCC, leaving dead row versions. `autovacuum` removes them. Monitor `n_dead_tup`. Table bloat with dead rows > 10% → slow queries, wasted storage.

---

## 12. WHAT'S CHALLENGING

1. **Replication lag** — read replicas are eventually consistent. Reading your own write from a replica may return stale data. Solution: route "read your own writes" (user viewing their own profile after update) to the primary, or use `synchronous_commit`.

2. **N+1 query problem** — ORM fetches 100 orders then makes 100 separate queries for related users. Never noticed in dev but catastrophic in production. Use `JOIN` or `IN (...)` batch fetches. Find with `pg_stat_statements` or slow query log.

3. **Connection exhaustion** — your app servers each have a pool of 10 connections × 50 servers = 500 connections. PostgreSQL max = 200. Without PgBouncer, connections are refused. This is the most common prod incident for growing systems.

4. **Shard hotspots** — if you shard by user_id but 10 celebrity accounts generate 80% of your traffic, shards 1–2 are overwhelmed while 3–10 are idle. Choose shard keys carefully or use consistent hashing.

5. **Schema migrations on large tables** — `ALTER TABLE` on a 500GB table takes hours and holds an exclusive lock (no reads or writes during migration). Use `pg_repack`, `pglogical`, or online schema migration tools (pt-online-schema-change).

6. **`work_mem` tuning** — high `work_mem` allows sorts to happen in memory (fast) but is allocated per-sort-per-query. With 200 connections × 5 sorts per query × 64MB = 64GB RAM just for sort buffers. Tune carefully.

---

## 13. PROS & CONS OF REPLICATION STRATEGIES

| Strategy | Pros | Cons |
|---|---|---|
| **Single Primary** | Simple, ACID compliant | Single write bottleneck, SPOF |
| **Primary + Read Replicas** | Scales reads horizontally | Replication lag, read stale data |
| **Synchronous Replication** | Zero RPO | Higher write latency, primary blocked if replica fails |
| **Master-Master** | Write scale across nodes, geo distribution | Conflict resolution required, eventual consistency |
| **Sharding** | Scales writes to any size | Cross-shard queries hard, rebalancing complex |

---

## 14. INTERVIEW CHEAT SHEET

**Q: Explain ACID and give an example of what breaks without each property.**  
A: **Atomicity**: a money transfer deducting from one account without crediting another — partial failure leaves inconsistent state. **Consistency**: inserting a row that violates a `CHECK (balance >= 0)` — invalid data enters the DB. **Isolation**: two concurrent transactions both reading balance=100 and both subtracting 10 result in balance=90 instead of 80 (lost update / dirty read). **Durability**: a crash after `COMMIT` but before disk sync causes data loss — WAL prevents this.

**Q: What is the difference between optimistic and pessimistic locking?**  
A: Pessimistic: acquire a lock before reading (SELECT FOR UPDATE), block all others. Use when conflicts are frequent. Optimistic: read without locking, include a version check in the UPDATE condition. If version doesn't match (someone else updated), retry. Use when conflicts are rare.

**Q: How do read replicas scale your database?**  
A: By routing SELECT queries to replicas (which are copies of the primary), you distribute read load across multiple servers. Each replica has a full copy of the data. Writes still go to the primary, which streams changes to replicas via WAL. The tradeoff: replicas are eventually consistent — reads may see slightly stale data (typically 1–100ms lag).

**Q: What is PgBouncer and why is it needed?**  
A: PostgreSQL has a hard limit on simultaneous connections (~200 by default). Each idle connection wastes ~5–10MB RAM. PgBouncer is a connection pooler that sits between applications and PostgreSQL. It maintains a small pool of actual connections to PostgreSQL and multiplexes thousands of application connections onto them, releasing connections back to the pool after each transaction.

**Q: What does `SELECT FOR UPDATE SKIP LOCKED` do?**  
A: It acquires a row-level lock for update, but skips rows that are already locked by another transaction (instead of waiting). This is perfect for worker queues: multiple workers can each claim a different job without blocking each other. Worker 1 locks row 1, Workers 2 and 3 each claim different unlocked rows — natural concurrent job distribution.

---

## 15. REFERENCES

### Official Documentation
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL Replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [PgBouncer Documentation](https://www.pgbouncer.org/usage.html)
- [pg_stat_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)

### Books
- 📘 **Designing Data-Intensive Applications** — Kleppmann — Chapters 5 (Replication), 7 (Transactions), 9 (Consistency), 10–11 (distributed systems) — essential reading
- 📗 **High Performance PostgreSQL** — Gregory Smith — tuning shared_buffers, work_mem, VACUUM, indexes
- 📙 **Database Internals** — Alex Petrov — WAL, B-Trees, MVCC internals

### Real Projects
| Project | Purpose |
|---|---|
| [PgBouncer](https://github.com/pgbouncer/pgbouncer) | PostgreSQL connection pooler |
| [pg_repack](https://github.com/reorg/pg_repack) | Online table reorganization (remove bloat without locks) |
| [Patroni](https://github.com/zalando/patroni) | HA PostgreSQL with automatic failover |
| [Citus](https://github.com/citusdata/citus) | PostgreSQL sharding extension — horizontal write scale |

---

*← [SD-13: Tracing & Instrumentation — OpenTelemetry](sd-13-opentelemetry.md) | [SD-15: Kubernetes For Application Developers](sd-15-kubernetes.md) →*
