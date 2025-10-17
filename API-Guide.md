Base URL (dev): https://{api-id}.execute-api.us-east-1.amazonaws.com/dev
Media type: application/json
Charset: UTF-8
Date/time: ISO-8601 UTC (YYYY-MM-DDTHH:mm:ssZ)
IDs: ULID strings (preferred) or UUIDv4
Idempotency: Idempotency-Key header on mutating requests (PUT/POST/PATCH/DELETE)
Correlation: X-Request-Id (echoed back in responses)
Pagination: cursor-based via ?limit={int}&cursor={string}; response includes nextCursor
Sorting/Filtering: where noted; multi-value query params repeatable
Errors: consistent error envelope (see §5)
CORS: allow origins configured; required headers include content-type and x-admin-token (dev only)
Versioning: URI prefix /v1 inside stage path: /dev/v1/...
Health/Meta (no auth): /dev/health, /dev/version (already implemented)

# Data Model (high-level)
Tenant: org boundary for all data.
User: admin, dispatcher, driver (drivers may be “users” plus a driver profile).
Vehicle: belongs to tenant.
Job: pickup/delivery task with status lifecycle.
Route: ordered list of stops/jobs.
Shift: driver availability window.
Assignment: linkage between driver, route, job.
Location Ping: telemetry from driver app.

# Endpoint Catalog

## Admin Service (/v1/admin/...)
Tenants
POST /v1/admin/tenants — create tenant
Request:
`{`
  `"name": "Acme Logistics",`
  `"contactEmail": "ops@acme.com",`
  `"plan": "standard" `
`}`


Response 201:
`{`
  `"tenantId": "01J9ZKZ1Y5X2R8S2M4W3G8XQ1N",`
  `"name": "Acme Logistics",`
  `"plan": "standard",`
  `"seats": { "drivers": 3, "dispatchers": 2, "extraDrivers": 0, "extraDispatchers": 0 },`
  `"createdAt": "2025-10-14T20:15:22Z"`
`}`


GET /v1/admin/tenants?limit&cursor&name= — list tenants (filter by name contains)
GET /v1/admin/tenants/{tenantId} — get tenant
PATCH /v1/admin/tenants/{tenantId} — update plan/profile

Request (partial):
`{ "plan": "enterprise", "name": "Acme Logistics LLC" }`

### Seats & Billing (logical admin controls)
POST /v1/admin/tenants/{tenantId}/seats/dispatchers/increment
POST /v1/admin/tenants/{tenantId}/seats/dispatchers/decrement
POST /v1/admin/tenants/{tenantId}/seats/drivers/increment
POST /v1/admin/tenants/{tenantId}/seats/drivers/decrement

Response 200:
`{ "seats": { "drivers": 4, "dispatchers": 3, "extraDrivers": 1, "extraDispatchers": 1 } }`


Note: enforce floor: baseline drivers=3, dispatchers=2.
Users (admin-managed)
POST /v1/admin/tenants/{tenantId}/users — create user (dispatcher or driver)
Request:

`{`
  `"role": "dispatcher",`
  `"email": "j.doe@acme.com",`
  `"displayName": "Jane Doe",`
  `"phone": "+1-555-0100"`
`}`


Response 201 with userId, status: "active".

PATCH /v1/admin/tenants/{tenantId}/users/{userId} — update profile/role/status
DELETE /v1/admin/tenants/{tenantId}/users/{userId} — soft delete; frees seat if applicable
GET /v1/admin/tenants/{tenantId}/users?role=&status=&limit=&cursor= — list users

### Vehicles

POST /v1/admin/tenants/{tenantId}/vehicles
PATCH /v1/admin/tenants/{tenantId}/vehicles/{vehicleId}
GET /v1/admin/tenants/{tenantId}/vehicles
DELETE /v1/admin/tenants/{tenantId}/vehicles/{vehicleId}

### Admin Utilities

GET /v1/admin/ping — returns { "ok": true, "now": "..." } (dev token allowed)

## Dispatcher Service (/v1/dispatch/...)
Auth: JWT role=dispatcher (tenant-scoped)

### Jobs

POST /v1/dispatch/jobs — create job
Request:
`{`
  `"tenantId": "auto-from-token",`
  `"externalRef": "ORDER-123",`
  `"pickup": { "name": "Warehouse A", "address": "123 Supply Rd, TX", "lat": 31.45, "lng": -98.57, "timeWindow": { "start": "2025-10-15T13:00:00Z", "end": "2025-10-15T15:00:00Z" } },`
  `"dropoff": { "name": "Customer B", "address": "45 Ranch Dr, TX", "lat": 31.51, "lng": -98.44, "timeWindow": { "start": "2025-10-15T16:00:00Z", "end": "2025-10-15T18:30:00Z" } },`
  `"notes": "Fragile",`
  `"priority": "normal"`
`}`


Response 201:
`{ "jobId": "01J9ZQ...", "status": "queued", "createdAt": "..." }`


GET /v1/dispatch/jobs?status=&from=&to=&limit=&cursor=&externalRef= — list jobs with time/status filters
GET /v1/dispatch/jobs/{jobId} — job details
PATCH /v1/dispatch/jobs/{jobId} — update windows, notes, priority
POST /v1/dispatch/jobs/{jobId}:assign — assign to driver/route
Request:
`{ "driverId": "01J9DR...", "routeId": "01J9RT..." }`


POST /v1/dispatch/jobs/{jobId}:cancel — cancel (requires reason)
Request: { "reason": "Customer no-show" }

### Routes
POST /v1/dispatch/routes — create route
Request:

`{`
  `"name": "Route 2025-10-15 AM",`
  `"driverId": "01J9DR...",`
  `"stops": [`
    `{ "jobId": "01J9ZQ...", "sequence": 1 },`
    `{ "jobId": "01J9ZQ2...", "sequence": 2 }`
  `],`
  `"scheduledStart": "2025-10-15T13:00:00Z"`
`}`


GET /v1/dispatch/routes?driverId=&date=&limit=&cursor=
GET /v1/dispatch/routes/{routeId}
PATCH /v1/dispatch/routes/{routeId} — resequence stops, reassign driver
POST /v1/dispatch/routes/{routeId}:dispatch — mark route as dispatched (driver notified)
POST /v1/dispatch/routes/{routeId}:close — finalize route

### Drivers (dispatcher view)
GET /v1/dispatch/drivers?status=&onShift=&limit=&cursor= — availability & last ping
POST /v1/dispatch/drivers/{driverId}:message — send message/notification
Request: { "type": "broadcast" | "job", "message": "Text..." }
Shifts
POST /v1/dispatch/shifts — plan shifts
Request:
### { "driverId":"01J9DR...", "start":"2025-10-15T12:00:00Z", "end":"2025-10-15T20:00:00Z" }


GET /v1/dispatch/shifts?driverId=&date=&limit=&cursor=
DELETE /v1/dispatch/shifts/{shiftId}

## 3.3 Driver Service (/v1/driver/...)
Auth: JWT role=driver (tenant & subject scoped); all driver endpoints validate sub == driverId unless otherwise stated.

Me

GET /v1/driver/me — driver profile & current shift/route summary.
Shifts

POST /v1/driver/shifts:start — start shift
Request: { "odometer": 12450 } (optional)

POST /v1/driver/shifts:end — end shift
Request: { "odometer": 12570 }

### My Route & Jobs

GET /v1/driver/routes/today — active route incl. ordered stops.
GET /v1/driver/routes/{routeId} — details.
POST /v1/driver/routes/{routeId}/jobs/{jobId}:accept — acknowledge job.
POST /v1/driver/routes/{routeId}/jobs/{jobId}:arrive — arrival timestamp + geofence check.
Request:

`{ "lat": 31.5001, "lng": -98.4502, "timestamp": "2025-10-15T14:59:04Z" }`


POST /v1/driver/routes/{routeId}/jobs/{jobId}:complete — PoD capture.
Request:
`{`
  `"timestamp": "2025-10-15T15:12:47Z",`
  `"signature": { "name": "R. Smith", "dataUrl": "data:image/png;base64,..." },`
  `"photos": [ "s3://discra-proof/01J9POD1.png" ],`
  `"notes": "Left at front desk"`
`}`


POST /v1/driver/routes/{routeId}/jobs/{jobId}:fail — failure with reason code
Request: { "reason": "recipient_absent", "notes": "No answer at door" }

### Location Pings & Status

POST /v1/driver/pings — high-frequency location pings
Request:
`{`
   `"lat": 31.4999, "lng": -98.4601, "speedKph": 48.3, "headingDeg": 140.0,`
   `"batteryPct": 0.74, "timestamp": "2025-10-15T15:00:12Z"`
`}`