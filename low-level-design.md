# Low-Level Design — Real-Time Location Tracking System

## Database Schema

### Table: users
```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(150) UNIQUE,
    phone         VARCHAR(15) UNIQUE NOT NULL,
    role          ENUM('rider', 'driver', 'admin') NOT NULL,
    profile_pic   TEXT,
    rating        DECIMAL(2,1) DEFAULT 5.0,
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    TIMESTAMP DEFAULT NOW(),
    updated_at    TIMESTAMP DEFAULT NOW()
);
```

### Table: drivers
```sql
CREATE TABLE drivers (
    id              UUID PRIMARY KEY REFERENCES users(id),
    license_number  VARCHAR(50) UNIQUE NOT NULL,
    vehicle_id      UUID REFERENCES vehicles(id),
    is_online       BOOLEAN DEFAULT FALSE,
    is_verified     BOOLEAN DEFAULT FALSE,
    total_trips     INT DEFAULT 0,
    total_earnings  DECIMAL(12,2) DEFAULT 0.00
);
```

### Table: vehicles
```sql
CREATE TABLE vehicles (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    driver_id     UUID REFERENCES drivers(id),
    make          VARCHAR(50),
    model         VARCHAR(50),
    year          INT,
    plate_number  VARCHAR(20) UNIQUE NOT NULL,
    category      ENUM('bike', 'auto', 'mini', 'sedan', 'suv') NOT NULL,
    color         VARCHAR(30)
);
```

### Table: trips
```sql
CREATE TABLE trips (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rider_id          UUID REFERENCES users(id),
    driver_id         UUID REFERENCES drivers(id),
    status            ENUM('requested','accepted','driver_arriving',
                           'ongoing','completed','cancelled') NOT NULL,
    pickup_address    TEXT NOT NULL,
    pickup_lat        DECIMAL(9,6) NOT NULL,
    pickup_lng        DECIMAL(9,6) NOT NULL,
    dropoff_address   TEXT NOT NULL,
    dropoff_lat       DECIMAL(9,6) NOT NULL,
    dropoff_lng       DECIMAL(9,6) NOT NULL,
    distance_km       DECIMAL(6,2),
    duration_min      INT,
    base_fare         DECIMAL(8,2),
    surge_multiplier  DECIMAL(3,2) DEFAULT 1.0,
    final_fare        DECIMAL(8,2),
    payment_method    ENUM('cash','card','upi','wallet'),
    payment_status    ENUM('pending','paid','refunded') DEFAULT 'pending',
    requested_at      TIMESTAMP DEFAULT NOW(),
    accepted_at       TIMESTAMP,
    started_at        TIMESTAMP,
    completed_at      TIMESTAMP,
    cancelled_at      TIMESTAMP,
    cancel_reason     TEXT
);
```

### Table: location_history (Cassandra)
```cql
CREATE TABLE location_history (
    driver_id   UUID,
    recorded_at TIMESTAMP,
    lat         DOUBLE,
    lng         DOUBLE,
    speed       FLOAT,
    heading     FLOAT,
    trip_id     UUID,
    PRIMARY KEY ((driver_id), recorded_at)
) WITH CLUSTERING ORDER BY (recorded_at DESC)
  AND default_time_to_live = 604800;  -- 7 days TTL
```

### Table: payments
```sql
CREATE TABLE payments (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id           UUID REFERENCES trips(id),
    user_id           UUID REFERENCES users(id),
    amount            DECIMAL(8,2) NOT NULL,
    currency          VARCHAR(5) DEFAULT 'INR',
    gateway           VARCHAR(30),       -- 'razorpay', 'stripe'
    gateway_txn_id    VARCHAR(100) UNIQUE,
    status            ENUM('initiated','success','failed','refunded'),
    initiated_at      TIMESTAMP DEFAULT NOW(),
    settled_at        TIMESTAMP,
    idempotency_key   VARCHAR(100) UNIQUE NOT NULL
);
```

### Table: ratings
```sql
CREATE TABLE ratings (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id     UUID REFERENCES trips(id),
    from_user   UUID REFERENCES users(id),
    to_user     UUID REFERENCES users(id),
    score       SMALLINT CHECK (score BETWEEN 1 AND 5),
    comment     TEXT,
    created_at  TIMESTAMP DEFAULT NOW()
);
```

---

## Redis Data Structures

### Driver Live Location (Redis GEO)
```
GEOADD drivers:online <longitude> <latitude> <driver_id>
GEOPOS drivers:online <driver_id>
GEORADIUS drivers:online <lng> <lat> 5 km ASC COUNT 10  -- nearest 10 drivers within 5km
```

### Driver Availability
```
HSET driver:<driver_id> status "available" vehicle_type "sedan" last_seen 1713678000
EXPIRE driver:<driver_id> 30  -- auto-expire if driver goes offline
```

### Active Ride State
```
HSET ride:<trip_id> status "ongoing" driver_id "..." rider_id "..." eta_min 8
```

---

## Class / Entity Design

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    User      │──────▷│    Driver    │──────▷│   Vehicle    │
│──────────────│       │──────────────│       │──────────────│
│ id           │       │ id           │       │ id           │
│ name         │       │ licenseNo    │       │ make         │
│ phone        │       │ vehicle      │       │ model        │
│ role         │       │ isOnline     │       │ plateNumber  │
│ rating       │       │ totalTrips   │       │ category     │
└──────────────┘       └──────────────┘       └──────────────┘

┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    Trip      │──────▷│   Payment    │       │   Location   │
│──────────────│       │──────────────│       │──────────────│
│ id           │       │ id           │       │ driverId     │
│ riderId      │       │ tripId       │       │ lat, lng     │
│ driverId     │       │ amount       │       │ speed        │
│ status       │       │ gateway      │       │ heading      │
│ pickup       │       │ status       │       │ recordedAt   │
│ dropoff      │       └──────────────┘       └──────────────┘
│ fare         │
└──────────────┘
```

---

## Key Algorithms

### Driver Matching Algorithm
1. Rider requests a ride with pickup `(lat, lng)`
2. Query Redis GEO: `GEORADIUS` to find all available drivers within 5 km
3. Filter by vehicle category preference
4. Score candidates: `score = 0.7 * distance + 0.3 * (1 / driver_rating)`
5. Send ride request to top 3 drivers (first-accept-wins via distributed lock)
6. If no driver accepts within 30s → expand radius to 10 km and retry

### Surge Pricing
```
demand  = ride_requests_in_zone_last_5min
supply  = available_drivers_in_zone

surge_multiplier = if demand/supply > 2.0 → 1.5x
                   if demand/supply > 3.0 → 2.0x
                   if demand/supply > 5.0 → 2.5x (capped)
```
