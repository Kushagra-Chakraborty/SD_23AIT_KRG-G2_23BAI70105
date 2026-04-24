# High-Level Design — Real-Time Location Tracking System

## System Architecture Diagram

```
                        ┌─────────────────────────────────────────────────────┐
                        │                    CLIENTS                          │
                        │   [Rider App (iOS/Android)]  [Driver App (iOS/Android)] │
                        └─────────────────┬───────────────────┬───────────────┘
                                          │ HTTPS / WebSocket │
                        ┌─────────────────▼───────────────────▼───────────────┐
                        │                 API GATEWAY                         │
                        │       (Rate Limiting, Auth, SSL Termination)        │
                        └──┬──────────┬──────────┬──────────┬─────────────────┘
                           │          │          │          │
              ┌────────────▼─┐ ┌──────▼───┐ ┌───▼──────┐ ┌▼──────────────┐
              │  Auth Service│ │ Ride Svc │ │Location  │ │Notification   │
              │  (JWT/OAuth) │ │(Matching)│ │ Service  │ │   Service     │
              └────────────┬─┘ └──────┬───┘ └───┬──────┘ └┬──────────────┘
                           │          │          │         │
              ┌────────────▼──────────▼──────────▼─────────▼────────────────┐
              │                    MESSAGE BROKER (Kafka)                    │
              │    Topics: location-updates, ride-events, notifications      │
              └──────────────────────────────────────────────────────────────┘
                    │                    │                    │
          ┌─────────▼──────┐  ┌──────────▼──────┐  ┌────────▼──────────────┐
          │  Payment Svc   │  │  Routing / ETA  │  │   Analytics / Logging │
          │(Stripe/Razorpay│  │(Google Maps API)│  │ (Kafka → ClickHouse)  │
          └────────────────┘  └─────────────────┘  └───────────────────────┘

DATABASES
──────────
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐
  │  PostgreSQL  │  │    Redis     │  │  Cassandra   │  │  Elasticsearch│
  │(Users, Trips │  │(Sessions,    │  │(Location     │  │(Search, Logs) │
  │  Payments)   │  │Driver Cache) │  │  History)    │  │               │
  └──────────────┘  └──────────────┘  └──────────────┘  └───────────────┘
```

---

## Components

### 1. API Gateway
- Single entry point for all client requests
- Responsibilities: SSL termination, rate limiting, request routing, auth token validation
- Technology: **AWS API Gateway** / **Kong** / **NGINX**

### 2. Auth Service
- Handles signup, login, JWT token issuance and refresh
- Phone OTP verification via Twilio / Firebase Auth
- Technology: **Node.js**, Redis for session store

### 3. Ride Service (Core)
- Manages the full ride lifecycle: REQUEST → MATCHING → ACCEPTED → ONGOING → COMPLETED
- Implements **matching algorithm**: finds nearest available driver using geospatial queries
- Calculates surge pricing based on demand/supply ratio in a region
- Technology: **Go** (low latency), PostgreSQL (trip records), Redis (driver availability)

### 4. Location Service
- Receives GPS coordinates from driver apps every 3–5 seconds via WebSocket
- Stores latest driver location in **Redis Geo** (fast geospatial queries)
- Publishes location events to **Kafka** for consumers (Ride Service, Rider App)
- Technology: **Go**, Redis Geo, Kafka

### 5. Notification Service
- Sends push notifications (FCM for Android, APNs for iOS), SMS, and in-app alerts
- Subscribes to Kafka topics for ride events
- Technology: **Node.js**, Firebase Cloud Messaging, Twilio

### 6. Payment Service
- Processes payments post-trip
- Integrates with **Razorpay / Stripe** for cards, UPI, and wallets
- Stores transaction records with idempotency keys to avoid double charges
- Technology: **Java / Spring Boot**, PostgreSQL

### 7. Routing / ETA Service
- Calls Google Maps Distance Matrix API or OSRM (open-source)
- Returns ETA, route polyline, and distance for fare calculation
- Cached results for common routes in Redis

### 8. Message Broker — Kafka
- Decouples services; handles high-throughput location stream
- Key topics: `location-updates`, `ride-events`, `payment-events`, `notifications`

### 9. Databases
| DB | Purpose |
|---|---|
| **PostgreSQL** | Users, drivers, trips, payments — structured relational data |
| **Redis** | Driver sessions, live location (GeoHash), fare cache, rate limits |
| **Apache Cassandra** | Location history time-series (write-heavy, high volume) |
| **Elasticsearch** | Full-text search, log analysis, geospatial search fallback |

### 10. CDN & Object Storage
- Driver/rider profile photos stored in **AWS S3**
- Static assets served via **CloudFront CDN**
