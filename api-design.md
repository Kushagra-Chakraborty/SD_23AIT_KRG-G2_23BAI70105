# API Design — Real-Time Location Tracking System

Base URL: `https://api.ridelive.in/v1`
Auth: Bearer JWT token in `Authorization` header

---

## Authentication APIs

### POST /auth/register
Register a new user (rider or driver).

**Request:**
```json
{
  "name": "Tushar Sharma",
  "phone": "+919876543210",
  "role": "rider"
}
```
**Response `201 Created`:**
```json
{
  "message": "OTP sent to +919876543210"
}
```

---

### POST /auth/verify-otp
Verify OTP and receive JWT tokens.

**Request:**
```json
{
  "phone": "+919876543210",
  "otp": "483920"
}
```
**Response `200 OK`:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "dGhpcyBpcyBhIHJlZn...",
  "expires_in": 3600,
  "user": {
    "id": "uuid-...",
    "name": "Tushar Sharma",
    "role": "rider"
  }
}
```

---

## Ride APIs

### POST /rides/estimate
Get fare estimate before booking.

**Request:**
```json
{
  "pickup": { "lat": 28.6139, "lng": 77.2090, "address": "Connaught Place, Delhi" },
  "dropoff": { "lat": 28.5355, "lng": 77.3910, "address": "Noida Sector 18" }
}
```
**Response `200 OK`:**
```json
{
  "distance_km": 22.4,
  "duration_min": 35,
  "estimates": [
    { "category": "bike",  "fare": 85,  "surge": 1.0 },
    { "category": "mini",  "fare": 210, "surge": 1.2 },
    { "category": "sedan", "fare": 310, "surge": 1.2 }
  ]
}
```

---

### POST /rides/request
Request a new ride.

**Request:**
```json
{
  "pickup":   { "lat": 28.6139, "lng": 77.2090, "address": "Connaught Place" },
  "dropoff":  { "lat": 28.5355, "lng": 77.3910, "address": "Noida Sector 18" },
  "category": "sedan",
  "payment_method": "upi"
}
```
**Response `201 Created`:**
```json
{
  "trip_id": "trip-uuid-abc",
  "status": "requested",
  "estimated_fare": 310,
  "surge_multiplier": 1.2,
  "message": "Looking for nearby drivers..."
}
```

---

### GET /rides/:trip_id
Get current trip status and live details.

**Response `200 OK`:**
```json
{
  "trip_id": "trip-uuid-abc",
  "status": "driver_arriving",
  "driver": {
    "id": "driver-uuid",
    "name": "Rahul Kumar",
    "rating": 4.8,
    "phone": "+91XXXXXXXXXX",
    "vehicle": { "make": "Maruti", "model": "Swift", "plate": "DL 4C AB 1234", "color": "White" }
  },
  "eta_min": 4,
  "driver_location": { "lat": 28.617, "lng": 77.205 }
}
```

---

### PATCH /rides/:trip_id/cancel
Cancel a ride.

**Request:**
```json
{ "reason": "Changed my plans" }
```
**Response `200 OK`:**
```json
{
  "trip_id": "trip-uuid-abc",
  "status": "cancelled",
  "cancellation_fee": 0
}
```

---

## Driver APIs

### PATCH /drivers/status
Toggle driver online/offline.

**Request:**
```json
{ "is_online": true }
```
**Response `200 OK`:**
```json
{ "is_online": true, "message": "You are now online and accepting rides" }
```

---

### POST /drivers/location
Driver app pushes GPS location (called every 3–5 seconds).

**Request:**
```json
{
  "lat": 28.619,
  "lng": 77.208,
  "speed": 35.5,
  "heading": 120.0,
  "trip_id": "trip-uuid-abc"
}
```
**Response `200 OK`:**
```json
{ "received": true }
```

---

### POST /rides/:trip_id/accept
Driver accepts a ride request.

**Response `200 OK`:**
```json
{
  "trip_id": "trip-uuid-abc",
  "status": "accepted",
  "pickup": { "lat": 28.6139, "lng": 77.2090, "address": "Connaught Place" },
  "rider": { "name": "Tushar", "phone": "+91XXXXXXXXXX" }
}
```

---

### POST /rides/:trip_id/start
Driver marks ride as started (at pickup location).

**Response `200 OK`:**
```json
{ "status": "ongoing", "started_at": "2026-04-21T10:30:00Z" }
```

---

### POST /rides/:trip_id/complete
Driver marks ride as completed (at destination).

**Response `200 OK`:**
```json
{
  "status": "completed",
  "distance_km": 22.4,
  "duration_min": 38,
  "final_fare": 372,
  "payment_status": "pending"
}
```

---

## Rating API

### POST /rides/:trip_id/rate
**Request:**
```json
{ "score": 5, "comment": "Very smooth ride!" }
```
**Response `201 Created`:**
```json
{ "message": "Rating submitted. Thank you!" }
```

---

## WebSocket — Live Location Updates

**Endpoint:** `wss://api.ridelive.in/v1/ws/rides/:trip_id`

**Server → Client message (every 3s):**
```json
{
  "event": "location_update",
  "driver_location": { "lat": 28.618, "lng": 77.207 },
  "eta_min": 3,
  "distance_remaining_km": 1.2
}
```

**Server → Client event on status change:**
```json
{
  "event": "ride_status_changed",
  "status": "driver_arriving",
  "message": "Your driver is on the way!"
}
```

---

## HTTP Status Codes Reference

| Code | Meaning |
|---|---|
| 200 | OK — successful GET / PATCH |
| 201 | Created — successful POST |
| 400 | Bad Request — invalid input |
| 401 | Unauthorized — missing or invalid token |
| 403 | Forbidden — insufficient permissions |
| 404 | Not Found — resource doesn't exist |
| 409 | Conflict — e.g., ride already accepted |
| 422 | Unprocessable Entity — business logic error |
| 429 | Too Many Requests — rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable — downstream failure |
