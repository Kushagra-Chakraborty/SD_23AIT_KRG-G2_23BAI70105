# Scaling Strategy — Real-Time Location Tracking System

## 1. Load Balancing

### Global Traffic Distribution
- **GeoDNS** routes users to the nearest data center (e.g., India → Mumbai/Hyderabad region)
- Multiple regional clusters: South Asia, Southeast Asia, Europe, Americas

### Application-Layer Load Balancing
- **AWS ALB (Application Load Balancer)** in front of each microservice cluster
- Algorithm: **Least Connections** for stateful services (WebSocket), **Round Robin** for stateless REST services
- Sticky sessions for WebSocket connections (rider tracking a live ride)
- Health checks every 10 seconds; unhealthy instances removed from rotation automatically

### Service Mesh
- **Istio** / **AWS App Mesh** for service-to-service load balancing and traffic management
- Circuit breaker pattern (via Istio) prevents cascade failures
- Retry logic with exponential backoff for transient failures

---

## 2. Caching Strategy

### L1 — In-Process Cache (each service)
- Very short-lived (< 1 min) hot data: fare multipliers, city-level surge config
- Implemented with: Caffeine (Java) / node-cache (Node.js)

### L2 — Distributed Cache (Redis Cluster)

| Cached Data | TTL | Strategy |
|---|---|---|
| Driver live location (GEO) | 30 sec | Write-through on every location push |
| Active ride state | Trip duration | Write-through; invalidate on status change |
| Surge multiplier per zone | 1 min | Background recompute every 60 seconds |
| Fare estimate for route | 5 min | Cache-aside; key = `{pickup_geohash}:{drop_geohash}:{category}` |
| User session / JWT | 1 hour | Set on login, delete on logout |
| Routing / ETA results | 5 min | Cache-aside; avoid redundant Maps API calls |
| Driver profile (verified) | 10 min | Read-through; invalidate on profile update |

### L3 — CDN (CloudFront)
- Static assets (app JS/CSS, map tiles, profile images from S3)
- TTL: 24 hours for versioned assets, 5 min for profile images

### Cache Invalidation
- **Event-driven**: Kafka events trigger cache invalidation (e.g., trip completed → clear active ride from Redis)
- **TTL-based** for data that can tolerate slight staleness (surge prices, ETAs)

---

## 3. Database Scaling

### PostgreSQL (Users, Trips, Payments)

**Vertical Scaling (initial)**
- Start with a large RDS instance (db.r6g.2xlarge)

**Read Replicas**
- 2–3 read replicas for read-heavy queries (trip history, search)
- Application routes read queries to replicas, writes to primary

**Horizontal Sharding (at scale)**
- Shard `trips` table by `rider_id % N` (N = number of shards)
- Users and drivers: consistent hashing on user ID
- Use **Citus** (PostgreSQL extension) for distributed SQL

**Partitioning**
- `trips` table: range-partitioned by `requested_at` (monthly partitions)
- Old partitions archived to cold storage (S3 + Athena for analytics)

---

### Redis (Location + Cache)

- **Redis Cluster** with 6 nodes (3 primaries + 3 replicas)
- Location GEO data sharded across primaries automatically
- Eviction policy: `allkeys-lru` for cache namespaces; `noeviction` for session data
- Persistence: `RDB snapshots` every 5 min + `AOF` for session store

---

### Apache Cassandra (Location History)

Location updates = ~10M drivers × 1 update/4 sec = **2.5M writes/sec** at global peak

- Cassandra natively designed for write-heavy, time-series workloads
- Partition key = `driver_id` → data for a driver co-located on same nodes
- Clustering key = `recorded_at DESC` → latest records retrieved fastest
- Replication factor = 3 across availability zones
- Compaction: **TWCS (TimeWindowCompactionStrategy)** — ideal for time-series
- TTL = 7 days; older data evicted automatically

---

### Kafka (Message Broker)

- **Topic partitioning**: `location-updates` topic with 100 partitions (parallel consumers)
- Partition key = `driver_id` → all location events for one driver go to same partition (ordered)
- Replication factor = 3
- Retention: 24 hours for location events; 7 days for ride/payment events
- Consumer groups: Location Service, Notification Service, Analytics each have independent groups

---

## 4. Auto-Scaling

- **Kubernetes HPA (Horizontal Pod Autoscaler)** scales pods based on CPU / custom metrics (e.g., Kafka consumer lag)
- Location Service scales up when Kafka `location-updates` consumer lag > 10,000 messages
- **AWS Auto Scaling Groups** for underlying node pools
- Cold-start mitigation: minimum 2 replicas per service at all times

---

## 5. Fault Tolerance

- **Multi-AZ deployments** for all databases and services
- **Circuit Breakers** (Hystrix / Resilience4j): if Routing Service is down, serve cached ETA; don't fail the entire ride
- **Idempotency keys** on payment API — safe to retry without double-charging
- **Dead Letter Queue** (DLQ) on Kafka — failed notification events retried up to 5 times, then sent to DLQ for manual inspection
- **Distributed tracing** via Jaeger / AWS X-Ray for debugging latency issues

---

## 6. Estimated Scale Numbers

| Metric | Value |
|---|---|
| Daily Active Users | 5 million |
| Peak concurrent riders requesting rides | 500,000 |
| Active drivers sending location | 1,000,000 |
| Location updates/sec (peak) | ~250,000 |
| Rides completed per day | 3 million |
| API requests/sec (peak) | ~100,000 |
| Data written per day (location) | ~500 GB |
