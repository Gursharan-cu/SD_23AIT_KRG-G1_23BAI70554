# Scaling Strategy
**Load Balancing, Caching & Database Scaling**
E-Commerce Platform Case Study
_Prepared: April 2026_

---

## 1. Load Balancing

### 1.1 Architecture Layers

Traffic is distributed across three layers, each targeting a different scope:

| **Layer** | **Technology** | **Responsibility** |
|-----------|---------------|-------------------|
| **L1 — Global** | AWS Route 53 (latency routing) | Routes users to nearest AWS region; health-check failover to DR region. |
| **L2 — Edge** | CloudFront CDN | Caches static assets & product images at 400+ edge locations; offloads 70%+ of origin requests. |
| **L3 — Origin** | AWS ALB (Application LB) | Terminates TLS; routes `/api/*` to Kong API Gateway; `/static/*` directly to S3. |
| **L4 — Service** | Kubernetes (kube-proxy + Envoy) | Round-robin within each service pod; Envoy sidecar handles service-mesh retries. |

### 1.2 Load Balancing Algorithms

- **Stateless microservices** — Round-Robin (default; equally distributes requests).
- **Search Service** — Least Connections (Elasticsearch nodes vary in load per query cost).
- **gRPC inter-service traffic** — Pick First (within a pod, gRPC multiplexes on a single connection).

### 1.3 Health Checks & Circuit Breaking

- ALB health checks: `HTTP GET /healthz` every 10 s; 3 failures remove pod from rotation.
- Kubernetes Liveness + Readiness probes; pods not ready receive zero traffic.
- Envoy circuit breaker: open after 50% error rate over 10 s; half-open probe every 30 s.
- Retry policy: up to 2 retries for 503/504 with 50 ms exponential back-off.

### 1.4 Auto-Scaling

```yaml
# Horizontal Pod Autoscaler (HPA) — Product Service example
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 3
  maxReplicas: 50
  metrics:
    - type: Resource
      resource: { name: cpu, target: { averageUtilization: 60 } }
    - type: Pods
      pods: { metric: { name: http_requests_per_second }, target: { averageValue: 500 } }
```

---

## 2. Caching Strategy

### 2.1 Cache Layers

| **Layer** | **Technology** | **TTL** | **Cached Data** |
|-----------|---------------|---------|-----------------|
| **Browser** | HTTP Cache-Control | 7 days (assets) | JS, CSS, fonts; versioned filenames for cache busting. |
| **CDN** | CloudFront | 24 h (images) | Product images, static pages; purge on product update. |
| **Application** | Redis (ElastiCache) | 60 s – 1 h | Product details, category trees, user sessions, cart data, rate-limit counters. |
| **Search** | Elasticsearch | Query cache 30 s | Repeated search queries; shard-level request cache. |
| **DB Query** | PostgreSQL | Session-scoped | `shared_buffers` (25% RAM); frequently accessed rows stay in memory. |

### 2.2 Redis Key Design

```
# Product detail cache (60 s TTL)
product:{uuid}   → JSON(product + variants + images)

# Category tree (1 h TTL)
categories:tree  → JSON(nested category list)

# Cart (sliding TTL 24 h)
cart:{userId}    → JSON(cart items + coupon)

# Rate limit counters (1 min window)
ratelimit:{ip}:{minute}  → INT (INCR + EXPIRE)

# Session token (TTL = token expiry)
session:{jti}    → JSON(userId + role + deviceId)
```

### 2.3 Cache Invalidation

- **Write-through:** product updates call `SET` on the Redis key immediately after DB write.
- **Event-driven:** Kafka consumer listens on `product-updated` events; deletes stale CDN objects via CloudFront API.
- **TTL-based:** All Redis keys have a TTL as a safety net even if invalidation events are missed.
- **Stampede prevention:** Probabilistic early expiration (PER) — cache refreshes at 90% of TTL to avoid thundering herd.

---

## 3. Database Scaling

### 3.1 Read Replicas

PostgreSQL on Amazon RDS is configured with 2 read replicas per service (Product, Order). The application data source routes:

- All writes and strongly-consistent reads → **Primary** (writer endpoint).
- Reports, analytics, search-index sync → **Replicas** (reader endpoint).
- Replica lag alerting: alert fires if replica lag > 5 s; read fallback to primary automatically.

### 3.2 Connection Pooling

```ini
# PgBouncer (transaction-mode pooling) per service
pool_mode = transaction
default_pool_size = 50       # connections to PostgreSQL
max_client_conn = 1000       # connections from application pods
server_idle_timeout = 60     # release idle server connections
```

### 3.3 Database Sharding _(Future — > 500 M rows)_

When the orders table exceeds ~500 M rows, horizontal sharding by `user_id` hash (consistent hashing ring, 128 virtual nodes) will be introduced. Until then, table partitioning by range on `created_at` is used:

```sql
-- Range partitioning on orders by month
CREATE TABLE orders_2026_04 PARTITION OF orders
  FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');

-- Automatic partition creation via pg_partman
SELECT partman.create_parent('public.orders', 'created_at', 'native', 'monthly');
```

### 3.4 Elasticsearch Scaling (Search)

- **Cluster:** 3 master-eligible nodes + 6 data nodes across 3 AZs.
- **Product index:** 5 primary shards, 1 replica shard each (10 shards total).
- **Index rollover:** alias pattern `products-write` always points to the active index; old indices are read-only.
- **Warm/cold tiering:** data > 30 days moves to S3-backed frozen tier via ILM policy.

### 3.5 Event Sourcing & CQRS for Orders

The Order Service uses CQRS: commands mutate a PostgreSQL write model; an async projector publishes read-optimised views to Redis and Elasticsearch for fast query access. This decouples write throughput from read scalability.

---

## 4. Capacity & SLO Summary

| **Metric** | **Target** | **Mechanism** |
|------------|-----------|---------------|
| **Concurrent users** | 50,000 | HPA; ALB; Redis session caching |
| **API p95 latency** | < 200 ms | CDN + Redis; DB read replicas; connection pooling |
| **Peak RPS (product API)** | 5,000 rps | 30 pod replicas; Redis cache hit ~80% |
| **Search latency** | < 100 ms p95 | Elasticsearch shard routing; query cache |
| **Uptime SLA** | 99.9% / month | Multi-AZ; ALB health checks; circuit breakers |
| **DB write throughput** | 2,000 TPS | PgBouncer pooling; partitioned tables; CQRS |
