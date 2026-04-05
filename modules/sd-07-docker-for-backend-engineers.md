# SD-07: Docker For Backend Engineers

> **Track:** System Design · **Module:** 07 of 18  
> **Navigation:** ← [SD-06: AWS For Scaling](sd-06-aws-for-scaling.md) | [SD-08: Microservice Networking](sd-08-microservice-networking.md) →

---

## 1. WHY Docker Exists

**The problem it solves — "It works on my machine":**  
Your Node.js API works locally. On the coworker's machine it fails because they have Node 16 vs your Node 20. On the server it fails because the OS is CentOS vs your macOS. Each environment has different library versions, PATH variables, and OS behaviors.

**What Docker does:**  
Packages your application together with its **entire runtime environment** — OS libraries, runtime, dependencies, config — into a single portable unit called a **container**. The container runs identically everywhere Docker is installed.

**Mental model:**  
A container is like a **shipping container** on a cargo ship. You pack everything you need inside the standardized box. The ship (host OS) doesn't care what's inside — it just moves the box. The destination port (server) receives the same box.

**Without Docker:**
```
Dev machine: Node 20.x, Ubuntu 22.04, pg 15
Staging:     Node 18.x, CentOS 7,  pg 14   ← different!
Production:  Node 16.x, Amazon Linux, pg 13 ← different again!
```

**With Docker:**
```
All environments run: node:20-alpine + pg client 15 (locked in Dockerfile)
Same image → same behavior everywhere
```

---

## 2. HOW DOCKER ACTUALLY WORKS

### The Core Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Host OS (Linux kernel)                                 │
│                                                         │
│   Docker Engine (daemon)                                │
│    ├── Container 1 (your API)     ← isolated process   │
│    │    └── uses: namespaces + cgroups                  │
│    ├── Container 2 (postgres)     ← isolated process   │
│    └── Container 3 (redis)        ← isolated process   │
└─────────────────────────────────────────────────────────┘
```

**Containers are NOT VMs:**
| | VM | Container |
|---|---|---|
| Isolation | Full hardware emulation | OS-level process isolation |
| Boot time | 30s – 3min | < 1 second |
| Size | GB (full OS) | MB (just app + libs) |
| Overhead | High (hypervisor) | Near-zero (native Linux) |
| Kernel | Own kernel | Shares host kernel |

Docker uses two Linux kernel features:
- **Namespaces** — give each container its own isolated view of: PID tree, network stack, filesystem, user IDs
- **cgroups** (control groups) — limit how much CPU, memory, and IO a container can use

### Images vs Containers

```
Dockerfile ──build──▶ Image ──run──▶ Container(s)
                (like a class)       (like instances)

One image → many containers running simultaneously
```

- **Image** = read-only blueprint (snapshot of filesystem + metadata). Stored in a registry (Docker Hub, ECR).
- **Container** = a running instance of an image. Has its own writable layer on top.

### The Union Filesystem (Layers)

```
Docker Image Layers (read-only):
┌────────────────────────────────┐ ← Layer 4: COPY . .
├────────────────────────────────┤ ← Layer 3: RUN npm install
├────────────────────────────────┤ ← Layer 2: COPY package*.json .
├────────────────────────────────┤ ← Layer 1: FROM node:20-alpine
└────────────────────────────────┘

Container adds:
┌────────────────────────────────┐ ← Writable layer (lost on stop!)
```

**Why layers matter:**
- Layers are **cached**. If `package.json` doesn't change, `RUN npm install` is not re-run on rebuild.
- Layers are **shared**. If 10 containers use `node:20-alpine`, that base layer is stored once on disk.
- **Order matters** — put slow, rarely-changing steps first; fast, frequently-changing steps last.

---

## 3. DOCKERFILE — DEEP DIVE

### The Basic Dockerfile

```dockerfile
# Start from an official base image
FROM node:20-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy package files FIRST (triggers cache invalidation only if they change)
COPY package*.json ./

# Install dependencies (cached layer — only re-runs when package*.json changes)
RUN npm ci --only=production

# Copy application source code (frequently changes — put last)
COPY . .

# Expose the port the app listens on (documentation only — doesn't actually open port)
EXPOSE 3000

# The command to run when the container starts
CMD ["node", "src/index.js"]
```

### Production Dockerfile — Multi-Stage Build

Multi-stage builds solve the problem of build tools (TypeScript compiler, webpack) polluting your production image.

```dockerfile
# ─── Stage 1: BUILD ───────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

# Install ALL deps (including devDependencies for build tools)
COPY package*.json ./
RUN npm ci

# Copy source and build
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build    # compiles TypeScript → dist/

# ─── Stage 2: PRODUCTION ──────────────────────────────────────────
FROM node:20-alpine AS production

# Security: run as non-root user
RUN addgroup -g 1001 -S nodejs && adduser -S nodeuser -u 1001 -G nodejs

WORKDIR /app

# Only copy production dependencies
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copy only the compiled output from the builder stage
COPY --from=builder /app/dist ./dist

# Don't run as root
USER nodeuser

EXPOSE 3000

# Use exec form (not shell form) — ensures signals reach Node.js process
CMD ["node", "dist/index.js"]
```

**Result:** Build stage might be 800MB. Production stage is ~150MB. All build tooling is discarded.

### Dockerfile Best Practices

```dockerfile
# ✅ Specific version — not "node:latest" (breaking changes)
FROM node:20.11.0-alpine3.19

# ✅ Set NODE_ENV — affects npm install, Express behavior, many libraries
ENV NODE_ENV=production

# ✅ Use .dockerignore to avoid copying junk into image
# (see .dockerignore section below)

# ✅ Combine RUN steps to reduce layers
RUN apk add --no-cache curl && \
    apk add --no-cache git

# ❌ Don't do this (creates 2 layers instead of 1)
RUN apk add --no-cache curl
RUN apk add --no-cache git

# ✅ Copy package files before source code (layer cache optimization)
COPY package*.json ./
RUN npm ci --only=production
COPY . .    ← source changes often; npm install only re-runs when package.json changes

# ✅ Use HEALTHCHECK
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1
```

### .dockerignore

```
# .dockerignore — like .gitignore but for Docker build context
node_modules/      # ALWAYS exclude — you run npm install inside container
.git/
*.log
.env               # NEVER copy secrets into image
dist/              # if using multi-stage, don't copy build output into build stage
coverage/
.nyc_output/
*.test.js
*.spec.ts
README.md
docker-compose*.yml
```

---

## 4. DOCKER COMPOSE — MULTI-SERVICE LOCAL DEVELOPMENT

Docker Compose lets you define and run multi-container applications with a single YAML file.

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: production    # use the "production" stage
    ports:
      - "3000:3000"         # host:container
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://user:pass@postgres:5432/mydb
      REDIS_URL: redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy   # wait until postgres is healthy
      redis:
        condition: service_started
    volumes:
      - ./src:/app/src      # live reload: mount source code
    networks:
      - backend

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data  # persist data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql  # seed on first start
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --requirepass secretpass
    volumes:
      - redis_data:/data
    networks:
      - backend

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/ssl:ro
    depends_on:
      - api
    networks:
      - backend

volumes:
  postgres_data:
  redis_data:

networks:
  backend:
    driver: bridge
```

**Common docker compose commands:**
```bash
docker compose up -d          # start all services in background
docker compose up --build     # rebuild images before starting
docker compose down           # stop and remove containers
docker compose down -v        # also remove volumes (wipes DB data!)
docker compose logs -f api    # follow logs for the api service
docker compose exec api sh    # open shell in running api container
docker compose ps             # list running services
docker compose restart api    # restart one service
docker compose scale api=3    # run 3 instances of api
```

---

## 5. CONTAINER NETWORKING

### Docker Network Types

```
bridge (default): containers on same host communicate by service name
  api → postgres  (by hostname "postgres")
  api → redis     (by hostname "redis")
  
  External access requires port mapping: -p 3000:3000

host: container shares host network stack
  No network isolation. Only on Linux. Not recommended for production.

none: no network. Container is completely isolated.
  Use for security-sensitive batch jobs.

overlay: multihost — containers across different Docker hosts communicate
  Required for Docker Swarm. Kubernetes uses its own CNI plugins.
```

**Service discovery in Docker Compose:**
```
When containers are on the same Docker network, they resolve each other by
service name as defined in docker-compose.yml.

In your Node.js code:
  process.env.DATABASE_URL = 'postgres://user:pass@postgres:5432/db'
                                                    ↑
                                    This is the docker-compose service name
                                    Docker DNS resolves it to the container IP
```

### Exposing Services

```
Host Port Mapping:          Container Port Only (internal):
-p 3000:3000                expose: ["3000"]   (or EXPOSE in Dockerfile)
     │    │
     │    └── container port
     └──── host port (what you access from your browser)

With Nginx in front:
Browser → localhost:80 (nginx) → api:3000 (internal, no host mapping needed)
Only nginx needs a host port mapping.
```

---

## 6. VOLUMES — DATA PERSISTENCE

```
Types of mounts:

1. Named Volume (managed by Docker):
   volumes:
     - postgres_data:/var/lib/postgresql/data
   
   Data lives in /var/lib/docker/volumes/postgres_data/_data
   Survives docker compose down (removed only with -v flag)
   Best for: database data, persistent state

2. Bind Mount (maps host directory):
   volumes:
     - ./src:/app/src
   
   Changes on host immediately visible in container
   Best for: development hot-reload

3. tmpfs Mount (in-memory, lost on stop):
   tmpfs:
     - /tmp
   Best for: secrets, temp files, test data
```

---

## 7. PRODUCTION DOCKER PATTERNS

### Pattern 1 — Environment Variables and Secrets

```dockerfile
# ❌ NEVER bake secrets into the image
ENV DATABASE_PASSWORD=supersecret

# ✅ Pass at runtime via environment
docker run -e DATABASE_URL=postgres://... myapp

# ✅ Use secrets management in production
# AWS ECS: pull from Secrets Manager at container start
# Kubernetes: mount as secret volume or env from Secret object
```

### Pattern 2 — Health Checks

```dockerfile
# Dockerfile HEALTHCHECK
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1
```

```yaml
# docker-compose.yml health check
healthcheck:
  test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 30s    # grace period on startup before checking
```

### Pattern 3 — Graceful Shutdown

Docker sends `SIGTERM` when stopping a container, then `SIGKILL` after a timeout. Your app must handle `SIGTERM` gracefully.

```javascript
// src/index.js
const server = app.listen(3000);

// Handle graceful shutdown
process.on('SIGTERM', () => {
  console.log('SIGTERM received — shutting down gracefully');
  
  server.close(() => {
    // Stop accepting new connections
    // Existing connections finish processing
    console.log('HTTP server closed');
    
    // Close DB connection pool
    pool.end(() => {
      console.log('DB pool closed');
      process.exit(0);
    });
  });

  // Force exit after 30 seconds if not done
  setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 30000);
});
```

### Pattern 4 — Image Scanning and Security

```bash
# Scan image for vulnerabilities (uses Snyk / Trivy)
docker scout cves myapp:latest

# Or use Trivy (open source, excellent)
trivy image myapp:latest

# Run container with restricted capabilities
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --read-only \
  --tmpfs /tmp \
  --security-opt no-new-privileges \
  myapp:latest
```

---

## 8. DOCKER IN CI/CD PIPELINE

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push image to ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            --target production \
            --cache-from $ECR_REGISTRY/myapp:latest \
            --build-arg BUILDKIT_INLINE_CACHE=1 \
            -t $ECR_REGISTRY/myapp:$IMAGE_TAG \
            -t $ECR_REGISTRY/myapp:latest \
            .
          docker push $ECR_REGISTRY/myapp:$IMAGE_TAG
          docker push $ECR_REGISTRY/myapp:latest

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster production \
            --service api \
            --force-new-deployment
```

---

## 9. 🔑 KEY NOTES / MEMORY ANCHORS

- **Containers share the host kernel** — NOT separate kernels like VMs. Launch time is <1s.
- **Images are immutable and layered** — each Dockerfile instruction is a layer. Layers are cached. Order matters.
- **COPY package.json before COPY . .** — this is the most important cache optimization. npm install only re-runs when package.json changes.
- **Multi-stage builds** = small production images by discarding build tooling. Builder → Production.
- **Never store secrets in images** — once in an image layer, the secret is there forever even if you "delete" it in a later layer.
- **SIGTERM handling is required** — Docker stops containers with SIGTERM. Without a handler, your app exits mid-request.
- **Named volumes persist; bind mounts are for dev hot-reload** — don't accidentally bind-mount in production.
- **Docker Compose service names are DNS names** — `postgres` in compose → `postgres:5432` in your app's DATABASE_URL.
- **`--only=production` in npm ci** — only install runtime deps in the production stage. DevDependencies (TypeScript, jest, webpack) don't belong in a running container.
- **`.dockerignore` is mandatory** — without it, `node_modules/` (potentially GBs) gets copied into the build context.
- **`CMD ["node", "app.js"]` (exec form) vs `CMD node app.js` (shell form)** — exec form: PID 1 is node, receives signals. Shell form: PID 1 is /bin/sh, node is a child process that may NOT receive SIGTERM.

---

## 10. WHAT'S CHALLENGING

1. **Layer cache invalidation** — accidentally placing `COPY . .` before `RUN npm install` means every code change triggers a full reinstall. Understand the cache rules.

2. **Non-root users in containers** — running as root inside a container is a security risk. But switching to a non-root user can break file permissions (the files were owned by root, the new user can't read them). The pattern: `RUN chown -R nodeuser:nodejs /app` before switching user.

3. **Signal propagation (PID 1 problem)** — if your app is not PID 1 (e.g., it's started by a shell script), SIGTERM from Docker doesn't reach it. Use `exec node app.js` in shell scripts, or use the exec form of CMD.

4. **Image bloat** — accidentally including node_modules, .git, test files, or keeping multiple build stages in one. Use multi-stage builds and .dockerignore.

5. **Secrets in image layers** — a developer `RUN echo $SECRET > /tmp/key` in an earlier layer: even if you `RUN rm /tmp/key` in a later layer, the secret still exists in the earlier layer and can be extracted with `docker history`.

6. **Networking between Compose and the host** — containers can't reach `localhost` to access services running directly on the host. Use `host.docker.internal` (Mac/Windows) or `172.17.0.1` (Linux) to reach host services.

7. **Volume permissions** — data volumes mounted from a Linux host may have UID/GID mismatches with the container user.

---

## 11. USE CASES (Real Companies)

| Company | How They Use Docker |
|---|---|
| **Spotify** | All microservices containerized. Uses Helios (their own container orchestrator before K8s). ~800 microservices. |
| **PayPal** | Docker for local dev parity; containers deployed on Kubernetes (EKS). Reduced dev onboarding from days to hours. |
| **ADP** | Migrated hundreds of legacy apps to containers. Used multi-stage builds to reduce image sizes 60–70%. |
| **Shopify** | Dockerized Rails apps. Uses Layer caching aggressively in CI — build times reduced from 25min to 6min. |
| **The New York Times** | Video encoding pipelines run in containers on Spot EC2 instances, scaling to hundreds of workers on demand. |

---

## 12. BEST PRACTICES

1. **Pin base image versions** — `node:20.11.0-alpine3.19` not `node:latest`. Breaking changes won't surprise you.

2. **Use Alpine or Distroless base images** — Alpine: ~5MB. Distroless: no shell, minimal attack surface for production.

3. **Multi-stage builds always in production** — separate build deps from runtime. Production image should be as small as possible.

4. **Copy package*.json before source code** — maximizes layer caching for npm install.

5. **Run as non-root user** — `USER nodeuser` in Dockerfile. Creates user in build stage.

6. **Add `HEALTHCHECK` to every production image** — orchestrators (ECS, K8s) use it to know when your container is ready.

7. **Handle `SIGTERM` for graceful shutdown** — otherwise in-flight requests get dropped on deploy.

8. **Use `.dockerignore`** — always exclude `node_modules/`, `.git/`, `.env`, log files.

9. **Use `CMD` exec form, not shell form** — `CMD ["node", "app.js"]` not `CMD node app.js`.

10. **Never hardcode secrets in Dockerfiles or images** — use runtime env vars, secrets managers, or mounted secrets.

11. **Scan images for vulnerabilities in CI** — `trivy image myapp:latest` before pushing to production registry.

12. **Use `npm ci` not `npm install`** — `ci` is faster, deterministic (uses package-lock.json exactly), and fails on lock file discrepancies.

---

## 13. HANDS-ON EXERCISES

### Exercise 1 — Observe Layer Caching

```bash
# Create a small Node.js app
mkdir docker-lab && cd docker-lab
echo '{"name":"lab","version":"1.0.0"}' > package.json
echo 'console.log("Hello from container!")' > index.js

cat > Dockerfile << 'EOF'
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["node", "index.js"]
EOF

# First build — all layers built fresh
docker build -t lab:v1 .

# Change only index.js (not package.json)
echo 'console.log("Changed!")' > index.js

# Second build — watch: npm install is CACHED, only COPY . . re-runs
docker build -t lab:v2 .

# Now change package.json
echo '{"name":"lab","version":"1.0.1","dependencies":{"lodash":"^4"}}' > package.json

# Third build — npm install re-runs (cache invalidated)
docker build -t lab:v3 .
```

---

### Exercise 2 — Multi-Stage Build

```bash
mkdir typescript-app && cd typescript-app

cat > package.json << 'EOF'
{
  "name": "ts-app",
  "scripts": { "build": "tsc" },
  "devDependencies": { "typescript": "^5" }
}
EOF

cat > tsconfig.json << 'EOF'
{ "compilerOptions": { "outDir": "dist", "target": "ES2020", "module": "commonjs" } }
EOF

mkdir src && cat > src/index.ts << 'EOF'
const msg: string = "Hello from TypeScript!";
console.log(msg);
EOF

cat > Dockerfile << 'EOF'
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
EOF

docker build -t tsapp .
docker run tsapp

# Compare sizes — builder would be ~200MB, production is ~120MB
# The TypeScript compiler never ends up in the production image
docker images tsapp
```

---

### Exercise 3 — Full Stack with Docker Compose

```bash
mkdir fullstack && cd fullstack

# Express API
cat > app.js << 'EOF'
const express = require('express');
const { Pool } = require('pg');

const app = express();
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

app.get('/health', (req, res) => res.json({ status: 'ok' }));

app.get('/users', async (req, res) => {
  const { rows } = await pool.query('SELECT * FROM users LIMIT 10');
  res.json(rows);
});

process.on('SIGTERM', () => {
  console.log('Shutting down...');
  pool.end(() => process.exit(0));
});

app.listen(3000, () => console.log('API on :3000'));
EOF

cat > package.json << 'EOF'
{ "name": "api", "dependencies": { "express": "^4", "pg": "^8" } }
EOF

cat > Dockerfile << 'EOF'
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
HEALTHCHECK --interval=15s --timeout=3s CMD wget -q --spider http://localhost:3000/health || exit 1
CMD ["node", "app.js"]
EOF

cat > init.sql << 'EOF'
CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT, email TEXT);
INSERT INTO users (name, email) VALUES
  ('Alice', 'alice@example.com'),
  ('Bob', 'bob@example.com');
EOF

cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://user:pass@postgres:5432/db
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: db
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d db"]
      interval: 5s
      retries: 5

volumes:
  pgdata:
EOF

docker compose up --build
# Test: curl http://localhost:3000/users
# Stop: docker compose down
```

---

### Exercise 4 — Signal Handling and Graceful Shutdown

```javascript
// graceful-shutdown.js
const http = require('http');

let requestCount = 0;

const server = http.createServer((req, res) => {
  requestCount++;
  console.log(`Request ${requestCount} started`);
  // Simulate a slow request
  setTimeout(() => {
    res.end(`Request ${requestCount} completed\n`);
    console.log(`Request ${requestCount} completed`);
  }, 3000);
});

server.listen(3000, () => console.log('Server on :3000 (send SIGTERM to test graceful shutdown)'));

process.on('SIGTERM', () => {
  console.log('\nSIGTERM received — closing HTTP server...');
  server.close(() => {
    console.log('All existing requests finished. Exiting cleanly.');
    process.exit(0);
  });
  
  setTimeout(() => {
    console.error('Forced exit after 10s');
    process.exit(1);
  }, 10000);
});
```

```bash
# Run it
node graceful-shutdown.js &
SERVER_PID=$!

# Start a slow request
curl http://localhost:3000 &

# Send SIGTERM immediately (like Docker does on stop)
kill -SIGTERM $SERVER_PID

# Observe: server closes, but in-flight request completes before exit
```

---

## 14. PROS & CONS

| Pros | Cons |
|---|---|
| Consistent environments — dev/staging/prod parity | Learning curve: networking, volumes, security concepts |
| Fast startup (<1s) vs VMs (minutes) | Not a VM — shared kernel means container escape vulnerabilities can affect host |
| Efficient resource use — many containers on one host | Data persistence requires deliberate volume management |
| Immutable, versioned images — easy rollback | Image build pipelines add CI/CD complexity |
| Ecosystem — Docker Hub, ECR, hundreds of official images | Debugging running containers requires familiarity with `exec`, logs, inspect |
| Enables microservices — each service in its own container | Stateful containers (DBs) are more complex than stateless app containers |

---

## 15. INTERVIEW CHEAT SHEET

**Q: What's the difference between a Docker image and a container?**  
A: An image is a read-only blueprint (like a class). A container is a running instance of an image (like an object). Multiple containers can run from the same image simultaneously.

**Q: How do Docker containers differ from VMs?**  
A: Containers share the host OS kernel (using namespaces + cgroups for isolation) and start in <1 second. VMs run a full separate kernel on a hypervisor and take minutes to boot. Containers are lighter but share the kernel (less isolation than VMs).

**Q: Why does Dockerfile instruction order matter?**  
A: Docker builds images in layers, one per instruction, and caches each layer. If a layer changes, all subsequent layers are invalidated. Putting frequently-changing instructions (COPY source code) after rarely-changing ones (RUN npm install) maximizes cache hits and dramatically speeds up builds.

**Q: What is a multi-stage build and why use it?**  
A: Multiple `FROM` stages in one Dockerfile. You use heavy build tools (TypeScript compiler, webpack) in earlier stages and then copy only the compiled output to a minimal final image. Result: production images are smaller and don't contain build tooling (attack surface reduction + faster deploys).

**Q: How do you handle secrets in Docker?**  
A: Never bake them into images. Pass via environment variables at runtime (`docker run -e`), use Docker secrets (Swarm) or Kubernetes secrets, or pull from AWS Secrets Manager / HashiCorp Vault at container startup.

**Q: Why does PID 1 matter in containers?**  
A: PID 1 in a container receives OS signals (SIGTERM). If your Node.js process is PID 1 (using exec form CMD), it handles shutdown gracefully. If it's started by a shell (shell form CMD), the shell is PID 1 and may not forward SIGTERM to Node, causing unclean shutdowns.

---

## 16. REFERENCES

### Official Documentation
- [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Compose file reference](https://docs.docker.com/compose/compose-file/)
- [Docker security best practices](https://docs.docker.com/develop/security-best-practices/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

### Books
- 📘 **Docker Deep Dive** — Nigel Poulton — best concise intro, updated regularly
- 📗 **Docker in Practice** — Ian Miell & Aidan Hobson Sayers — practical patterns
- 📙 **Container Security** — Liz Rice — internals, namespaces, cgroups, security

### Tools
| Tool | Purpose |
|---|---|
| [Dive](https://github.com/wagoodman/dive) | Explore Docker image layers, find bloat |
| [Trivy](https://github.com/aquasecurity/trivy) | Container vulnerability scanner |
| [Hadolint](https://github.com/hadolint/hadolint) | Dockerfile linter |
| [LocalStack](https://github.com/localstack/localstack) | AWS services in a Docker container for local dev |
| [ctop](https://github.com/bcicen/ctop) | Top-like monitoring for containers |

---

*← [SD-06: AWS For Scaling](sd-06-aws-for-scaling.md) | [SD-08: Microservice Networking](sd-08-microservice-networking.md) →*
