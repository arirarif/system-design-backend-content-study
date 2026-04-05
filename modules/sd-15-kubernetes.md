# SD-15: Kubernetes For Application Developers

> **Track:** System Design · **Module:** 15 of 18  
> **Navigation:** ← [SD-14: Database Scaling & Monitoring](sd-14-database-scaling.md) | [SD-16: Fullstack Chat App Project](sd-16-chat-app-project.md) →

---

## 1. WHY KUBERNETES EXISTS

**The container orchestration problem:**

Docker made shipping one container easy. But production systems have dozens to hundreds of services. Questions arise:

```
How do I run 5 replicas of my API and keep them healthy?
What happens when a container crashes? (It just dies — no auto-restart)
How do containers on different hosts find each other?
How do I roll out a new version without downtime?
How do I scale the API to 20 replicas during Black Friday and back to 5 after?
How do I route external traffic to the right containers?
How do I store config/secrets without baking them into images?
```

Docker Compose solves this on one machine. **Kubernetes solves it across a cluster of machines.**

**Mental model:**  
Kubernetes is like an **airline operations center**. You tell it "I need 5 planes (pods) flying this route (running this container)". The ops center handles: scheduling planes to gates (nodes), replacing broken planes, auto-scaling during peak season, routing passengers (traffic) to available planes, and distributing fuel (resources) fairly.

You declare **what you want** (desired state). Kubernetes continuously reconciles actual state to match desired state.

---

## 2. KUBERNETES ARCHITECTURE

```
Control Plane (master nodes — usually 3 for HA)
├── API Server       — all kubectl commands go here; the REST gateway
├── etcd             — distributed key-value store; cluster state source of truth
├── Scheduler        — assigns pending pods to nodes (considering resources, taints, affinity)
└── Controller Manager — runs controllers: ReplicaSet, Deployment, Service, etc.
                         Each controller watches its resources and reconciles

Worker Nodes (your actual workload runs here)
├── kubelet          — node agent; receives pod specs from API server, manages containers
├── kube-proxy       — implements Service networking rules (iptables/IPVS)
└── Container Runtime — containerd / CRI-O (not Docker daemon directly in K8s 1.24+)
```

```
kubectl apply → API Server → validated + stored in etcd
                            ↓
                Scheduler: "Pod pending, assign to node"
                            ↓
                kubelet on node: "New pod assigned, pull image, start container"
                            ↓
                Container running: kubelet reports back to API Server
```

---

## 3. CORE OBJECTS

### 3.1 Pod

The smallest deployable unit. One or more tightly coupled containers sharing network + storage.

```yaml
# pod.yaml — rarely used directly; use Deployment instead
apiVersion: v1
kind: Pod
metadata:
  name: api-pod
  labels:
    app: api
spec:
  containers:
    - name: api
      image: myapp/api:1.0.0
      ports:
        - containerPort: 3000
      resources:
        requests:
          cpu: "100m"      # 0.1 CPU core reserved
          memory: "128Mi"  # 128MB reserved
        limits:
          cpu: "500m"      # can use up to 0.5 CPU
          memory: "256Mi"  # OOM killed if exceeded
      env:
        - name: NODE_ENV
          value: production
      livenessProbe:
        httpGet:
          path: /health
          port: 3000
        initialDelaySeconds: 15
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 3000
        initialDelaySeconds: 5
        periodSeconds: 5
```

**Liveness vs Readiness probes:**
- **`livenessProbe`**: "Is the app alive?" — if it fails, K8s restarts the pod
- **`readinessProbe`**: "Is the app ready to receive traffic?" — if it fails, K8s removes the pod from Service endpoints (stops sending traffic) but doesn't restart it

---

### 3.2 Deployment

Manages ReplicaSets which manage Pods. Provides declarative updates, rollbacks, scaling.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api           # select pods with this label

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1  # at most 1 pod down during rollout
      maxSurge: 1        # at most 1 extra pod during rollout

  template:              # pod template
    metadata:
      labels:
        app: api
        version: "1.0.0"
    spec:
      containers:
        - name: api
          image: myapp/api:1.0.0
          ports:
            - containerPort: 3000
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
          envFrom:
            - configMapRef:
                name: api-config
            - secretRef:
                name: api-secrets
          livenessProbe:
            httpGet: { path: /health, port: 3000 }
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /ready, port: 3000 }
            initialDelaySeconds: 5
            periodSeconds: 5
```

**Operations:**
```bash
# Deploy
kubectl apply -f deployment.yaml

# Scale
kubectl scale deployment api-deployment --replicas=10

# Rolling update (update image)
kubectl set image deployment/api-deployment api=myapp/api:1.1.0

# Watch rollout
kubectl rollout status deployment/api-deployment

# Rollback
kubectl rollout undo deployment/api-deployment

# View history
kubectl rollout history deployment/api-deployment
```

---

### 3.3 Service

Stable network endpoint in front of a group of pods (pods come and go, their IPs change; Service IP is stable).

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api          # routes to all pods with label app=api
  ports:
    - protocol: TCP
      port: 80        # Service port (inside cluster)
      targetPort: 3000 # Pod port
  type: ClusterIP     # Only reachable inside the cluster (default)
```

**Service types:**

| Type | Reach | Use |
|---|---|---|
| `ClusterIP` | Inside cluster only | Service-to-service communication |
| `NodePort` | Outside cluster via `<NodeIP>:<NodePort>` | Dev/testing only (port 30000–32767) |
| `LoadBalancer` | Outside cluster via cloud LB | Expose service to internet in cloud |
| `ExternalName` | DNS alias for external service | Route to external DB, API |

---

### 3.4 Ingress

Layer 7 HTTP routing. One external IP, route by hostname and path to multiple internal Services.

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
        - short.ly
      secretName: tls-secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port: { number: 80 }
    - host: short.ly
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: redirect-service
                port: { number: 80 }
```

---

### 3.5 ConfigMap and Secret

**ConfigMap:** Non-sensitive configuration (env vars, config files)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  NODE_ENV: "production"
  LOG_LEVEL: "info"
  DB_HOST: "postgres-service"
  DB_PORT: "5432"
  REDIS_URL: "redis://redis-service:6379"
```

**Secret:** Sensitive data (passwords, API keys, TLS certs) — base64-encoded in etcd

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
type: Opaque
stringData:            # stringData: auto base64-encoded
  DB_PASSWORD: "supersecret"
  JWT_SECRET: "jwt-signing-key"
  REDIS_PASSWORD: "redis-pass"
```

```bash
# Create secret from file (don't commit secrets to git)
kubectl create secret generic api-secrets \
  --from-literal=DB_PASSWORD=supersecret \
  --from-literal=JWT_SECRET=jwt-signing-key

# View decoded secret (base64 decoded)
kubectl get secret api-secrets -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

**Production secret management:** Don't store secrets in Git even base64-encoded. Use:
- AWS Secrets Manager + External Secrets Operator
- Hashicorp Vault
- Sealed Secrets (asymmetric encryption, safe to commit)

---

### 3.6 PersistentVolume & PersistentVolumeClaim

For stateful applications (databases, Redis persistence) that need storage that survives pod restarts.

```yaml
# pvc.yaml — request 10GB of storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce   # one pod can read+write at a time
  resources:
    requests:
      storage: 10Gi
  storageClassName: gp3  # AWS EBS gp3 storage class
```

```yaml
# Use in a pod
volumes:
  - name: postgres-storage
    persistentVolumeClaim:
      claimName: postgres-pvc
containers:
  - name: postgres
    volumeMounts:
      - mountPath: /var/lib/postgresql/data
        name: postgres-storage
```

---

### 3.7 StatefulSet

Like Deployment but for stateful applications (databases, Redis, Kafka). Provides:
- Stable, ordered pod names: `postgres-0`, `postgres-1`, `postgres-2`
- Stable DNS: `postgres-0.postgres-headless.namespace.svc.cluster.local`
- Ordered startup and shutdown (postgres-0 starts before postgres-1)
- Per-pod PVCs (each pod gets its own persistent storage)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis-headless
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          command: ["redis-server", "--appendonly", "yes"]
          ports:
            - containerPort: 6379
          volumeMounts:
            - name: redis-data
              mountPath: /data
  volumeClaimTemplates:     # PVC created per-pod (redis-data-redis-0, -1, -2)
    - metadata:
        name: redis-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
```

---

## 4. KUBERNETES NETWORKING

### How Pods Find Each Other (Service Discovery)

```
DNS format: <service-name>.<namespace>.svc.cluster.local
Short form: <service-name> (within the same namespace)

Examples:
  api-service.production.svc.cluster.local
  postgres-service.production.svc.cluster.local
  redis-service (from within production namespace)
```

Every Service gets a stable DNS entry. Pods resolve service names to the ClusterIP (virtual IP). kube-proxy implements the load-balancing rules (iptables/IPVS).

### Network Policy (Firewall Rules)

```yaml
# Restrict: only allow api pods to reach postgres
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-access
spec:
  podSelector:
    matchLabels:
      app: postgres        # this policy applies to postgres pods
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api     # only allow traffic from api pods
      ports:
        - protocol: TCP
          port: 5432
```

---

## 5. AUTO SCALING

### Horizontal Pod Autoscaler (HPA)

Scale pod count based on CPU, memory, or custom metrics.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-deployment
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60   # scale out when avg CPU > 60%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 75
```

```bash
# Manually trigger + watch HPA
kubectl autoscale deployment api-deployment --cpu-percent=60 --min=2 --max=20
kubectl get hpa api-hpa --watch
```

### Scaling WebSocket Applications

WebSocket connections are sticky — you can't just scale out. Requires:

1. **HPA based on connection count metric** (expose via Prometheus + custom metrics API)
2. **Redis adapter** so new pods can receive events for sockets on other pods (SD-11)
3. **Session-aware drain** on scale-in — send SIGTERM, wait for clients to reconnect to another pod before shutting down

```yaml
# WebSocket-specific HPA (custom metric)
metrics:
  - type: Pods
    pods:
      metric:
        name: websocket_connections_per_pod  # exposed via Prometheus + custom-metrics-apiserver
      target:
        type: AverageValue
        averageValue: "5000"  # scale out when avg connections > 5000 per pod
```

---

## 6. DEPLOY MICROSERVICES ON K8S — FULL EXAMPLE

### All-in-one URL Shortener on k3s (local)

```bash
# Install k3s (lightweight Kubernetes for local/single-node)
curl -sfL https://get.k3s.io | sh -
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes  # should show 1 Ready node
```

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: urlshortener
```

```yaml
# k8s/postgres.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: urlshortener
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: urlshortener
spec:
  replicas: 1
  selector:
    matchLabels: { app: postgres }
  template:
    metadata:
      labels: { app: postgres }
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          env:
            - { name: POSTGRES_DB, value: urlshortener }
            - { name: POSTGRES_USER, value: app }
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: db-secrets, key: password }
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "app", "-d", "urlshortener"]
            initialDelaySeconds: 5
            periodSeconds: 5
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: urlshortener
spec:
  selector: { app: postgres }
  ports:
    - port: 5432
      targetPort: 5432
```

```yaml
# k8s/api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: urlshortener
spec:
  replicas: 2
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: myapp/url-shortener-api:latest
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef: { name: app-config }
            - secretRef:    { name: app-secrets }
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
          readinessProbe:
            httpGet: { path: /health, port: 3000 }
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: urlshortener
spec:
  selector: { app: api }
  ports:
    - port: 80
      targetPort: 3000
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
  namespace: urlshortener
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

```bash
# Deploy everything
kubectl create secret generic db-secrets --from-literal=password=secret -n urlshortener
kubectl create secret generic app-secrets \
  --from-literal=JWT_SECRET=myjwtsecret \
  --from-literal=DB_PASSWORD=secret \
  -n urlshortener

kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/api.yaml

# Watch pods come up
kubectl get pods -n urlshortener --watch

# Check logs
kubectl logs -n urlshortener deployment/api -f

# Run health check
kubectl exec -n urlshortener deployment/api -- curl localhost:3000/health
```

---

## 7. MONITORING CLUSTER RESOURCES

```bash
# Node CPU/memory usage (requires metrics-server)
kubectl top nodes

# Pod CPU/memory usage
kubectl top pods -n urlshortener

# Describe a pod (events, resource usage, probe status)
kubectl describe pod <pod-name> -n urlshortener

# Live events stream
kubectl get events -n urlshortener --sort-by='.lastTimestamp'

# Port-forward to debug a pod directly
kubectl port-forward service/api-service 8080:80 -n urlshortener
# curl http://localhost:8080/health
```

**Install Prometheus + Grafana:**
```bash
# Using Helm (package manager for K8s manifests)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace

# Access Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# admin / prom-operator
```

---

## 8. 🔑 KEY NOTES / MEMORY ANCHORS

- **Kubernetes = desired state reconciler** — you declare what you want; controllers continuously fix actual state to match. This is the core mental model.
- **Pod is ephemeral; Service is stable** — pods get new IPs when restarted. Services have a stable ClusterIP and DNS name. Always connect via Service, never pod IP.
- **Deployment for stateless apps; StatefulSet for stateful apps** — DB, Redis, Kafka need ordered startup, stable hostnames, and per-pod PVCs.
- **Resources requests vs limits** — `requests` is what Kubernetes reserves on a node for scheduling. `limits` is the cap. CPU throttles at limit; memory OOM kills at limit. Always set both.
- **`readinessProbe` prevents traffic to unready pods** — without it, a pod receives traffic before it's ready and returns errors. Most common cause of brief 503s during rolling deployments.
- **`livenessProbe` auto-restarts crashed/stuck apps** — without it, a deadlocked app sits there returning timeouts forever. K8s will restart it if health check fails N times.
- **ConfigMap for config; Secret for sensitive data** — Secrets are base64-encoded (not encrypted at rest by default). Use External Secrets Operator + AWS Secrets Manager for production.
- **HPA scales pods horizontally** — based on CPU, memory, or custom metrics (queue depth, WebSocket connections). Min and max replica counts are guardrails.
- **Namespaces = logical isolation** — separate dev/staging/prod on the same cluster; each namespace has its own RBAC, resource quotas, and network policies.
- **`kubectl rollout undo` is your emergency lever** — bad deployment? One command rolls back to previous ReplicaSet version.

---

## 9. WHAT'S CHALLENGING

1. **YAML sprawl** — a production-grade service needs: Deployment, Service, Ingress, ConfigMap, Secret, HPA, PodDisruptionBudget, NetworkPolicy, ServiceAccount. That's 8 YAML files per service. Use Helm charts to template and manage.

2. **Debugging CrashLoopBackOff** — common causes: wrong env var, DB connection failing, missing secret, OOM, bad liveness probe too aggressive. Debug with: `kubectl logs <pod> --previous`, `kubectl describe pod <pod>`, check `LAST STATE` section.

3. **Persistent storage in multi-node clusters** — `ReadWriteOnce` PVCs can only attach to one node. If a pod moves to another node, it can't access the old PVC. Solutions: network file systems (NFS, EFS), distributed storage (Rook/Ceph), or design stateful services to stay on specific nodes (node affinity).

4. **WebSocket scaling** — sticky sessions aren't native in Kubernetes Services (IPVS round-robins). Use NGINX Ingress with `nginx.ingress.kubernetes.io/upstream-hash-by` annotation for sticky routing, plus Redis adapter for cross-pod events.

5. **Resource sizing** — setting `requests` too low → pods get OOM killed or throttled; too high → nodes are under-utilized and you over-pay. Start with VPA (Vertical Pod Autoscaler) recommendations in recommendation-mode to learn the right values.

---

## 10. INTERVIEW CHEAT SHEET

**Q: What is the difference between a Deployment and a StatefulSet?**  
A: Deployment manages stateless pods — pod names are random (`api-abc12`), storage is shared or not needed, pods can be replaced in any order. StatefulSet is for stateful apps — pods get stable ordered names (`redis-0`, `redis-1`), each pod gets its own PersistentVolumeClaim, startup and shutdown are ordered. Use StatefulSet for databases, Redis, Kafka, Zookeeper.

**Q: What is the difference between liveness and readiness probes?**  
A: Liveness: "Is the app alive?" — failure triggers pod restart. Use to recover from deadlocks. Readiness: "Is the app ready to receive traffic?" — failure removes the pod from Service endpoints without restarting it. Use during startup (not ready until DB connection is established) and graceful drain. Both are critical in production.

**Q: How does Kubernetes service discovery work?**  
A: CoreDNS (running in the cluster) creates a DNS record for each Service: `<svc-name>.<namespace>.svc.cluster.local`. Pods resolve this to the Service's ClusterIP (virtual IP). kube-proxy programs iptables/IPVS rules on each node to load-balance traffic from ClusterIP to the actual pod IPs. Pods never need to know other pods' IPs.

**Q: How do you do a zero-downtime deployment in Kubernetes?**  
A: Use RollingUpdate strategy. Kubernetes creates new pods with the new image, waits for readiness probes to pass, then terminates old pods. With `maxUnavailable: 0` and `maxSurge: 1`, the old pod is only terminated after the new one is ready. Pre-stop hook + `terminationGracePeriodSeconds` let the old pod finish in-flight requests before dying.

**Q: What is an HPA and when would you use it?**  
A: Horizontal Pod Autoscaler automatically scales the number of pod replicas based on metrics (CPU, memory, or custom). When CPU exceeds the target percentage, it adds replicas; when it drops, it removes them (down to minReplicas). Use for stateless workloads with variable traffic (API servers, workers). Don't use for stateful apps (databases) — scale those manually.

---

## 11. REFERENCES

### Official Documentation
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes Patterns](https://kubernetes.io/blog/2016/06/container-design-patterns/)
- [k3s — Lightweight K8s](https://docs.k3s.io/)

### Books
- 📘 **Kubernetes in Action** — Marko Luksa — the definitive hands-on book
- 📗 **Production Kubernetes** — Josh Rosso et al. — operating K8s in production
- 📙 **Kubernetes Patterns** — Roland Huß & Bilgin Ibryam — design patterns for K8s apps

### Real Projects
| Project | Purpose |
|---|---|
| [k3s](https://github.com/k3s-io/k3s) | Lightweight Kubernetes, great for learning/dev |
| [Helm](https://helm.sh/) | Package manager for Kubernetes |
| [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) | Prometheus + Grafana + AlertManager for K8s |
| [External Secrets Operator](https://external-secrets.io/) | Sync secrets from AWS/Vault into K8s Secrets |
| [cert-manager](https://cert-manager.io/) | Auto-provision TLS certificates (Let's Encrypt) in K8s |

---

*← [SD-14: Database Scaling & Monitoring](sd-14-database-scaling.md) | [SD-16: Fullstack Chat App Project](sd-16-chat-app-project.md) →*
