# SD-17: Design a Proximity Service / Yelp (DIY)

> **Track:** System Design · **Module:** 17 of 18  
> **Navigation:** ← [SD-16: Fullstack Chat App Project](sd-16-chat-app-project.md) | [SD-18: Project Discussion](sd-18-project-discussion.md) →

---

## 1. WHY THIS PROBLEM

Proximity services power everything around you:

- **Yelp** — "Find restaurants within 5km of me"
- **Uber/Lyft** — "Find drivers within 2km"
- **Google Maps** — "Find gas stations near this location"
- **Tinder** — "Find people within 50km"
- **Airbnb** — "Find homes near this city center"

The core question is always the same:  
> **"Given a location (lat, lng) and a radius R, find all entities within R kilometers."**

This sounds simple. It is **not** simple at scale.

**Why naive SQL fails:**
```sql
-- Naive approach: compute distance for EVERY row
SELECT *, (
  6371 * acos(
    cos(radians(37.7749)) * cos(radians(lat)) *
    cos(radians(lng) - radians(-122.4194)) +
    sin(radians(37.7749)) * sin(radians(lat))
  )
) AS distance
FROM businesses
HAVING distance < 5
ORDER BY distance;
```
This is O(n) — it scans every business in the table and computes the Haversine distance. With 10M businesses, this is a full table scan every request. Unusable.

**The solution: spatial indexing** — pre-partition the globe into cells so you only compute distances for a small candidate set.

---

## 2. HOW LOCATION INDEXING WORKS

### 2.1 Geohashing

Geohashing encodes a (lat, lng) pair into a **short alphanumeric string** where longer strings = more precise location, and nearby locations share a common prefix.

```
San Francisco (37.7749, -122.4194)
Precision 1: 9              (bounding box: 5009km × 4992km)
Precision 4: 9q8y           (bounding box: 39km × 20km)
Precision 6: 9q8yyz         (bounding box: 1.2km × 0.6km)  ← useful radius
Precision 8: 9q8yyzjq       (bounding box: 19m × 19m)
```

**Algorithm (simplified):**
1. Divide the world into 2 halves (left/right by longitude); encode as bit 0 or 1
2. Divide again (top/bottom by latitude); encode as bit 0 or 1
3. Alternate lat/lng bits, group into 5-bit chunks, encode each as base-32 character

```javascript
// Geohash lookup (using ngeohash library)
const ngeohash = require('ngeohash');

const hash = ngeohash.encode(37.7749, -122.4194, 6);
// '9q8yyz'

const { latitude, longitude } = ngeohash.decode('9q8yyz');
// { latitude: 37.7749, longitude: -122.419 }

const bbox = ngeohash.decode_bbox('9q8yyz');
// [minLat, minLng, maxLat, maxLng]

// Get all 9 neighboring cells (to avoid edge-of-cell misses)
const neighbors = ngeohash.neighbors('9q8yyz');
// ['9q8yy8', '9q8yye', '9q8yys', '9q8yyu', '9q8yyy', ...]
```

**The neighbor problem:** A business 10 meters from you might have a different geohash prefix if you're near a cell boundary. Always query the target cell + its 8 neighbors (3×3 grid).

---

### 2.2 Quadtree

A quadtree **recursively subdivides** the 2D plane into 4 quadrants until each leaf node has at most N points.

```
World (root)
├── NW quadrant
│   ├── NW-NW (dense city area → subdivide again)
│   │   ├── NW-NW-NW (leaf: 3 businesses)
│   │   └── NW-NW-NE (leaf: 7 businesses)
│   └── NW-NE (leaf: 2 businesses — rural area, no need to subdivide)
├── NE quadrant ...
├── SW quadrant ...
└── SE quadrant ...
```

**Build time:** O(n log n)  
**Search time:** O(log n) — traverse tree to target cells, then distance-filter leaf contents

**Quadtree vs Geohash:**

| | Geohash | Quadtree |
|---|---|---|
| Structure | Grid (uniform cells) | Adaptive subdivision |
| Hot spots | Fixed-size cells flood in dense areas | Cells shrink until each has ≤ N points |
| Storage | String in DB column + B-tree index | In-memory tree or specialized DB |
| Use case | PostgreSQL + Redis (simple), large scale | Google S2, geospatial DBs (PostGIS) |
| Industry | Yelp, GitHub (location search) | Uber H3, Lyft |

**In practice:** Most systems start with geohash + PostgreSQL index (simple, fast for 99% of cases), then move to S2 geometry (Google) or H3 hexagonal grid (Uber) for extreme scale.

---

### 2.3 Redis GEOADD / GEORADIUS

Redis has a built-in geospatial index using a sorted set with encoded geohash scores:

```javascript
const redis = require('redis');
const client = redis.createClient();

// Add businesses to the geospatial index
await client.geoAdd('businesses', [
  { longitude: -122.4194, latitude: 37.7749, member: 'business:1' },
  { longitude: -122.4200, latitude: 37.7751, member: 'business:2' },
  { longitude: -122.4100, latitude: 37.7800, member: 'business:3' },
]);

// Search: find all businesses within 5km of a point
const nearby = await client.geoRadius(
  'businesses',
  -122.4194,   // longitude
  37.7749,     // latitude
  5,           // radius
  'km',
  { ASC: true, COUNT: 20, WITHCOORD: true, WITHDIST: true }
);

/*
[
  { member: 'business:1', distance: '0.00', coord: { longitude, latitude } },
  { member: 'business:2', distance: '0.07', coord: { ... } },
  { member: 'business:3', distance: '1.24', coord: { ... } },
]
*/
```

**How it works internally:**  
`GEOADD` converts (lat, lng) → 52-bit geohash → stored as sorted set score. `GEORADIUS` hashes the center point, finds the bounding geohash range that covers the search radius, returns all members in that range, then filters by exact distance.

Redis GEOADD is **O(log n)** per item added, **O(n+log m)** for radius queries (n = results, m = total entries). Very fast in practice.

---

## 3. SYSTEM DESIGN: PROXIMITY SERVICE (YELP)

### Requirements

**Functional:**
1. Add/update business (name, address, lat/lng, category, hours)
2. Search businesses by location (lat, lng, radius, optional category filter)
3. Get business details (single business page)
4. User reviews (create, read)

**Non-functional:**
- 100M businesses across all cities
- Read-heavy: 100:1 read/write ratio
- Search latency < 100ms P99
- Business updates don't need to be immediately reflected in search (acceptable 10-minute lag)

### Back-of-Envelope

```
100M businesses worldwide
100:1 read ratio → 
If 10M requests/day on businesses (search):
  10M / 86,400 = ~115 RPS average, ~1,150 RPS peak (10×)

If 1M business updates/day:
  1M / 86,400 = ~12 writes/sec

Data size per business: 1KB → 100M × 1KB = 100GB primary data
Search index: geohash column + B-tree → ~20GB

Redis geospatial: 
  100M businesses × ~100 bytes/entry ≈ 10GB RAM
  Fits in a large Redis instance ($500/mo ElastiCache r6g.2xl)
```

### Architecture

```
Client
  │ HTTPS
  ▼
[API Gateway / ALB]
  │                    │
  ▼                    ▼
[Business API]    [Search API]
  │                    │
  ▼                    ▼
[PostgreSQL       [Redis Geospatial]
 (source of        ← synced via
  truth)]           CDC pipeline
  │
  ▼
[ElasticSearch]  ← optional: full-text search by name/category
```

### Data Flow

```
1. Business creation:
   POST /businesses → Business API → PostgreSQL (write)
                                   → Publish event to RabbitMQ/Kafka
                                   → Consumer: update Redis GEOADD + Elasticsearch

2. Search (hot path — 99% of requests):
   GET /search?lat=37.77&lng=-122.41&radius=5&category=restaurant
       → Search API → Redis GEORADIUS + filter by category (in post-processing)
                   → Return business IDs
                   → Fetch business details from Redis Cache (L1) or PostgreSQL (L2)

3. Business details:
   GET /businesses/:id → Cache-Aside from Redis → PostgreSQL fallback
```

---

## 4. IMPLEMENTATION

### 4.1 PostgreSQL Schema

```sql
CREATE TABLE businesses (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name         TEXT NOT NULL,
  address      TEXT NOT NULL,
  category     TEXT NOT NULL,    -- 'restaurant', 'cafe', 'bar', etc.
  lat          DOUBLE PRECISION NOT NULL,
  lng          DOUBLE PRECISION NOT NULL,
  phone        TEXT,
  website      TEXT,
  hours        JSONB,             -- { mon: "9-21", tue: "9-21", ... }
  avg_rating   NUMERIC(2,1) DEFAULT 0,
  review_count INT DEFAULT 0,
  is_open      BOOLEAN DEFAULT true,
  created_at   TIMESTAMPTZ DEFAULT NOW(),
  updated_at   TIMESTAMPTZ DEFAULT NOW()
);

-- PostGIS geography for accurate distance queries
CREATE EXTENSION IF NOT EXISTS postgis;
ALTER TABLE businesses ADD COLUMN location GEOGRAPHY(POINT, 4326);
UPDATE businesses SET location = ST_SetSRID(ST_MakePoint(lng, lat), 4326);

-- Spatial index for PostGIS queries
CREATE INDEX idx_businesses_location ON businesses USING GIST(location);
CREATE INDEX idx_businesses_category ON businesses(category);

CREATE TABLE reviews (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
  user_id     UUID NOT NULL,
  rating      INT CHECK (rating BETWEEN 1 AND 5),
  content     TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

---

### 4.2 Search API (Redis Geospatial Primary, PostGIS Fallback)

```javascript
// services/search/src/index.js
const express = require('express');
const redis = require('redis');
const { Pool } = require('pg');

const app = express();
const db = new Pool({ connectionString: process.env.DATABASE_URL });
const cache = redis.createClient({ url: process.env.REDIS_URL });
cache.connect();

// GET /search?lat=37.77&lng=-122.41&radius=5&category=restaurant&limit=20
app.get('/search', async (req, res) => {
  const lat = parseFloat(req.query.lat);
  const lng = parseFloat(req.query.lng);
  const radius = Math.min(parseFloat(req.query.radius) || 5, 50); // max 50km
  const category = req.query.category;
  const limit = Math.min(parseInt(req.query.limit) || 20, 100);

  if (isNaN(lat) || isNaN(lng)) {
    return res.status(400).json({ error: 'lat and lng are required' });
  }

  let results;

  // Primary: Redis GEORADIUS (fast, sub-millisecond)
  try {
    const geoKey = category ? `businesses:${category}` : 'businesses:all';
    const nearby = await cache.sendCommand([
      'GEORADIUS', geoKey,
      lng.toString(), lat.toString(),
      radius.toString(), 'km',
      'ASC', 'COUNT', limit.toString(),
      'WITHDIST', 'WITHCOORD'
    ]);

    // nearby = [['business:uuid1', '0.12', [lng, lat]], ...]
    const ids = nearby.map(([member]) => member.replace('business:', ''));
    
    if (ids.length > 0) {
      // Batch fetch full business data from cache or DB
      results = await getBatchBusinesses(ids);
    } else {
      results = [];
    }
  } catch (redisErr) {
    console.error('Redis geo error, falling back to PostGIS:', redisErr.message);

    // Fallback: PostGIS query
    const categoryFilter = category ? 'AND category = $4' : '';
    const params = [lng, lat, radius * 1000, ...(category ? [category] : [])];
    const { rows } = await db.query(
      `SELECT *,
        ST_Distance(location, ST_SetSRID(ST_MakePoint($1, $2), 4326)) AS distance_m
       FROM businesses
       WHERE ST_DWithin(
         location,
         ST_SetSRID(ST_MakePoint($1, $2), 4326),
         $3
       )
       ${categoryFilter}
       ORDER BY distance_m
       LIMIT ${limit}`,
      params
    );
    results = rows;
  }

  res.json({ results, count: results.length });
});

async function getBatchBusinesses(ids) {
  // Try Redis first (individual business cache)
  const cacheKeys = ids.map(id => `business:${id}`);
  const cached = await cache.mGet(cacheKeys);

  const results = [];
  const missedIds = [];

  cached.forEach((val, i) => {
    if (val) results.push(JSON.parse(val));
    else missedIds.push(ids[i]);
  });

  if (missedIds.length > 0) {
    const { rows } = await db.query(
      `SELECT * FROM businesses WHERE id = ANY($1::uuid[])`,
      [missedIds]
    );
    // Populate cache
    for (const row of rows) {
      await cache.setEx(`business:${row.id}`, 3600, JSON.stringify(row));
      results.push(row);
    }
  }

  return results;
}

// POST /businesses — create + sync to Redis geospatial index
app.post('/businesses', express.json(), async (req, res) => {
  const { name, address, category, lat, lng, phone, website, hours } = req.body;

  const { rows } = await db.query(
    `INSERT INTO businesses (name, address, category, lat, lng, phone, website, hours, location)
     VALUES ($1, $2, $3, $4, $5, $6, $7, $8, ST_SetSRID(ST_MakePoint($5, $4), 4326))
     RETURNING *`,
    [name, address, category, lat, lng, phone, website, JSON.stringify(hours)]
  );
  const biz = rows[0];

  // Sync to Redis geospatial (both all-businesses + category-specific index)
  await Promise.all([
    cache.geoAdd('businesses:all', { longitude: lng, latitude: lat, member: `business:${biz.id}` }),
    cache.geoAdd(`businesses:${category}`, { longitude: lng, latitude: lat, member: `business:${biz.id}` }),
    cache.setEx(`business:${biz.id}`, 3600, JSON.stringify(biz)),
  ]);

  res.status(201).json(biz);
});

app.get('/health', (req, res) => res.json({ status: 'ok' }));
app.listen(3000, () => console.log('Search API on :3000'));
```

---

### 4.3 Geohash Alternative (PostgreSQL pure, no Redis)

```javascript
// Alternative: pure PostgreSQL with geohash prefix index
// Good for smaller scale where Redis isn't warranted

const PRECISION = 6; // ~1.2km cells

app.get('/search/geohash', async (req, res) => {
  const { lat, lng, radius, category } = req.query;
  const ngeohash = require('ngeohash');
  
  const center = ngeohash.encode(parseFloat(lat), parseFloat(lng), PRECISION);
  // Get center + all 8 neighbors = 9 cells, covers edge cases
  const cells = [center, ...ngeohash.neighbors(center)];

  const rows = await db.query(
    `SELECT *,
      (6371 * acos(
        cos(radians($1)) * cos(radians(lat)) *
        cos(radians(lng) - radians($2)) +
        sin(radians($1)) * sin(radians(lat))
      )) as distance_km
     FROM businesses
     WHERE geohash LIKE ANY($3::text[])
       AND ($4::text IS NULL OR category = $4)
     HAVING distance_km <= $5
     ORDER BY distance_km
     LIMIT 20`,
    [lat, lng, cells.map(c => c + '%'), category || null, parseFloat(radius)]
  );
  
  res.json(rows.rows);
});
```

```sql
-- Add geohash column for this approach
ALTER TABLE businesses ADD COLUMN geohash TEXT GENERATED ALWAYS AS (
  -- Use pggeohash extension or pre-compute on insert
  encode_geohash(lat, lng, 6)
) STORED;

CREATE INDEX idx_businesses_geohash ON businesses(geohash text_pattern_ops);
-- text_pattern_ops allows LIKE 'prefix%' to use the B-tree index
```

---

## 5. SCALING CONSIDERATIONS

### Hot Spots

Dense cities (Manhattan, Tokyo city center) have millions of businesses in a small geohash cell. Strategies:

1. **Adaptive precision** — use precision-8 cells in dense areas, precision-5 in sparse areas
2. **Redis cluster sharding** — shard by geohash prefix across multiple Redis nodes
3. **CDN caching for search results** — "restaurants in SF" is the same query for thousands of users; cache the response with a short TTL (30s)

### Write-Through vs CDC Pipeline

For Yelp scale (new businesses, updates), prefer **Change Data Capture**:

```
PostgreSQL → Debezium CDC → Kafka → Consumer → Redis + Elasticsearch update
```

Why: decouples the write path from cache maintenance. Business API writes only to PostgreSQL; CDC detects changes and propagates to search indexes asynchronously. The 10-minute eventual consistency is acceptable (new businesses don't need to appear instantly in search).

### Read Replicas for Business Details

```
GET /businesses/:id → Cache → PostgreSQL Read Replica (not primary)
```

Business details are read-heavy (100:1). Route GET queries to replica. Write (POST/PATCH) goes to primary. Redis cache hit ratio should be > 90% for business details (businesses have long TTLs — they don't change often).

---

## 6. 🔑 KEY NOTES / MEMORY ANCHORS

- **Geohash = string you can index with LIKE 'prefix%'** — enables fast candidate lookup in PostgreSQL without a specialized spatial extension. Always query 9 cells (center + 8 neighbors) to avoid boundary misses.
- **Redis GEOADD stores a sorted set with encoded geohash score** — internally it's just a sorted set; you can still use `ZRANGE`, `ZCARD`, etc. `GEORADIUS` uses the score encoding to efficiently find range candidates.
- **Two-stage search is the pattern** — (1) Spatial index finds candidates quickly in a bounding box. (2) Haversine/PostGIS computes exact distances and filters. Never skip stage 2 or you'll return results outside the actual radius.
- **Category-specific Redis geo indexes beat post-filtering** — storing `businesses:restaurant` and `businesses:cafe` separately means search for restaurants only scans a fraction of all businesses. Tradeoff: more memory, but faster and simpler at query time.
- **Eventual consistency is fine for search** — you never need a new business to show up in search immediately. Use async CDC pipeline (Debezium → Kafka) to update search indexes. Don't couple write latency to index update cost.
- **ST_DWithin uses the spatial index; ST_Distance doesn't** — always use `ST_DWithin` for candidate filtering in PostGIS (uses the GiST index), then `ST_Distance` only in the SELECT list for sorting. Never filter with `ST_Distance < X`.

---

## 7. INTERVIEW CHEAT SHEET

**Q: How do you efficiently find all businesses within 5km of a user?**  
A: Two approaches: (1) Geohash — encode user's location to a precision-6 hash, query the target cell and its 8 neighbors using LIKE prefix search (text_pattern_ops index), then Haversine-filter exact distance. (2) PostGIS ST_DWithin — uses a GiST spatial index to find candidates in a bounding box, then computes exact geographic distance. For a hot read path, put a Redis GEORADIUS index in front of PostgreSQL.

**Q: What is a quadtree and when would you prefer it over geohashing?**  
A: A quadtree recursively subdivides the 2D plane into 4 quads, splitting until each leaf has ≤ N points. Unlike geohash, cells adapt to data density — urban areas get smaller cells. Prefer quadtree (or S2/H3) when you need to handle wildly uneven density (Times Square vs rural Montana). Geohash is simpler to implement with standard B-tree indexes and is fine for the majority of cases.

**Q: How do you handle the edge-of-cell problem in geohashing?**  
A: Always query 9 cells — the target cell and all 8 surrounding neighbors. A point a few meters from the cell boundary will have a different geohash prefix but is still within your search radius. The neighbor cells cover this case. After retrieving candidates, apply the precise distance filter to eliminate false positives.

**Q: How would you design Uber's driver location system?**  
A: Different problem — drivers move continuously (write-heavy vs Yelp's read-heavy). Use Redis geospatial as the primary store (drivers write location every 4 seconds — `GEOADD`). Shard Redis by city/geohash prefix. For dispatch, `GEORADIUS` finds nearby drivers. Persist driver history to Cassandra (append-only, write-heavy). The key insight is that Uber's write pattern (location updates) is the opposite of Yelp's (business updates are rare).

---

## 8. REFERENCES

### Official Documentation
- [PostGIS Documentation](https://postgis.net/documentation/)
- [Redis Geospatial Commands](https://redis.io/docs/manual/data-types/geospatial/)
- [Geohash Explorer](http://geohash.gofreerange.com/)

### Books & Papers
- 📘 **System Design Interview Vol. 2** — Chapter 4 (Proximity Service) — Alex Xu
- 📗 **Designing Data-Intensive Applications** — Chapter 3 (B-Trees and LSM-Trees)
- 📄 [Google S2 Geometry Library](https://s2geometry.io/)
- 📄 [Uber H3 Hexagonal Grid](https://h3geo.org/)

### Real Engineering Blogs
| Company | Article |
|---|---|
| Yelp | [Yelp Geographic Data](https://engineeringblog.yelp.com/) |
| Uber | [H3: Uber's Hexagonal Hierarchical Spatial Index](https://www.uber.com/en-US/blog/h3/) |
| Lyft | [How Lyft Creates Hyper-Accurate Maps](https://eng.lyft.com/how-lyft-creates-hyper-accurate-maps-from-open-source-maps-and-real-time-data-8dcf9abdd46b) |

---

*← [SD-16: Fullstack Chat App Project](sd-16-chat-app-project.md) | [SD-18: Project Discussion](sd-18-project-discussion.md) →*
