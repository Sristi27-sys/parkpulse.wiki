> How ParkPulse is put together. Source of truth: [`docs/architecture.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/docs/architecture.md) in the repository.

ParkPulse is a React single-page app talking to a Spring Boot API. The API owns every rule (who
may park or reserve where), stores every change in PostgreSQL, and pushes each change to all open
browsers over STOMP. This page explains the moving parts and the two mechanisms the project is
built around: **real-time updates** and **double-booking protection**.

## Deployment

```mermaid
flowchart LR
    subgraph Browser
        SPA["React SPA<br/>RTK Query cache + Konva map"]
        Demo["Demo backend<br/>(seed.json + in-browser simulator)"]
    end
    Pages["GitHub Pages<br/>static files"]
    subgraph Render["Render (free web service, Docker)"]
        API["Spring Boot API<br/>REST /api · STOMP /ws"]
    end
    Neon[("Neon<br/>PostgreSQL 16")]

    Pages -- "HTML / JS" --> SPA
    SPA -- "REST (JSON)" --> API
    API -- "STOMP over WebSocket" --> SPA
    API -- "JDBC (sslmode=require), Hikari pool of 5" --> Neon
    SPA -. "API asleep? fall back" .-> Demo
```

| Part | Where | Notes |
|---|---|---|
| Frontend | GitHub Pages | Built and deployed by `.github/workflows/frontend.yml` on `main`. Hash routing, so deep links work without server rewrites. |
| API | Render free plan | Built from `backend/Dockerfile` (`render.yaml`). Sleeps after 15 minutes idle and takes about a minute to wake. |
| Database | Neon free tier | Schema and seed data are created by Flyway on first start. |

## Inside the API

```mermaid
flowchart TB
    subgraph Web["Controllers (/api)"]
        GC[GarageController]
        RC[ReservationController]
        AC[AnalyticsController]
        SC[SimulatorController]
        AuC["AuthController<br/>+ NotificationController"]
        AdC["AdminController<br/>(ADMIN role)"]
    end
    subgraph Services
        GS[GarageService]
        RS[ReservationService]
        OS[OccupancyService]
        AS[AnalyticsService]
        Sim["SimulatorService + SimulatorEngine<br/>@Scheduled, 250 ms ticks"]
        Exp["ReservationExpiryJob<br/>@Scheduled, 15 s: hold, warn, expire"]
        Alerts["ReservationAlerts → NotificationService<br/>inbox + /user/queue/notifications + Web Push"]
        Rec["SpaceStatusRecorder<br/>the only place a status changes"]
    end
    subgraph Bus["Event bus: SpaceEventPublisher"]
        Mem["InMemorySpaceEventPublisher<br/>(default)"]
        Kafka["KafkaSpaceEventPublisher<br/>(profile kafka) → topic space-events"]
    end
    Relay["StompSpaceEventRelay<br/>+ SummaryBroadcaster (≤ 1/s)"]
    Broker["STOMP simple broker /topic"]
    Repo[(JPA repositories → PostgreSQL)]

    RC --> RS
    SC --> Sim
    Exp --> Alerts
    Alerts --> Broker
    GC --> GS
    AC --> AS
    Sim --> OS
    Sim --> RS
    Exp --> RS
    RS --> Rec
    OS --> Rec
    Rec --> Repo
    Rec --> Mem
    Rec --> Kafka
    Mem -- "after commit" --> Relay
    Kafka -- "@KafkaListener" --> Relay
    Relay --> Broker
```

- **Controller → service → repository**, with constructor injection throughout.
- **Security:** Spring Security as an OAuth2 resource server for its own HS256 JWTs. Signing in is
  optional; `/api/admin/**` and changing the simulator need the ADMIN role, a few endpoints need any
  signed-in user, and the rest stay open to guests. A STOMP CONNECT may carry the same bearer token,
  which ties the session to the user so `/user/queue/notifications` reaches them; clients may only
  subscribe to the public topics and their own queue. Writes are rate limited per client address.
- **One place changes a space's status:** `SpaceStatusRecorder`. Reservations, the simulator and the
  expiry job all go through it. It records an `occupancy_event` when a car physically arrives or
  leaves, and publishes a `SpaceEvent`.
- **The event bus is the one interface with two implementations**, because it hides a real
  deployment choice:
  - `InMemorySpaceEventPublisher`, the default, runs on the single free Render instance.
  - `KafkaSpaceEventPublisher` (profile `kafka`) sends to the `space-events` topic, keyed by space
    id so each space's events stay in order. Each API instance consumes with its own group, so it
    can relay every event to its own WebSocket clients.

## Real-time flow

```mermaid
sequenceDiagram
    autonumber
    participant Sim as Simulator (or a reservation)
    participant Svc as Service + SpaceStatusRecorder
    participant DB as PostgreSQL
    participant Bus as SpaceEventPublisher
    participant Relay as StompSpaceEventRelay
    participant B as Browser (useLiveSpaces)

    Sim->>Svc: carArrived(spaceId)
    Svc->>DB: UPDATE space SET status, version = version + 1 (flushed at once)
    Svc->>DB: INSERT occupancy_event (ARRIVED)
    Svc->>Bus: publish(SpaceEvent)
    Note over Svc,DB: transaction commits
    Bus->>Relay: delivered only after commit
    Relay->>B: /topic/levels/{levelId}/spaces {spaceId, code, status, at}
    B->>B: updateQueryData('getSpaces') patches one space
    Note over B: React.memo: only that Konva shape re-renders
    Relay-->>B: /topic/garages/{id}/summary (throttled, at most once per second)
```

The browser keeps **one** STOMP client with 10 s heartbeats. On a drop it reconnects with
exponential backoff (1 s up to 30 s) and re-subscribes every topic that still has listeners,
because STOMP subscriptions do not survive a reconnect.

## Double-booking protection

Each `space` row has a `version` column mapped with `@Version`. A reservation reads the space,
checks it is `FREE`, and flips it to `RESERVED`. The update is flushed straight away, before the
reservation row is written:

```mermaid
sequenceDiagram
    participant A as Driver A
    participant B as Driver B
    participant API
    participant DB as PostgreSQL

    A->>API: POST /api/reservations {spaceId: 7}
    B->>API: POST /api/reservations {spaceId: 7}
    API->>DB: A reads space 7 (FREE, version 3)
    API->>DB: B reads space 7 (FREE, version 3)
    API->>DB: A: UPDATE ... WHERE id = 7 AND version = 3  → 1 row
    API->>DB: B: UPDATE ... WHERE id = 7 AND version = 3  → waits for A's row lock
    Note over API,DB: A commits (version 4)
    DB-->>API: B: 0 rows updated → OptimisticLockingFailureException
    API-->>A: 201 Created
    API-->>B: 409 Conflict (ProblemDetail)
```

A request that arrives after A commits simply sees `RESERVED` and also gets 409. A partial unique
index (`one ACTIVE reservation per space`) backs this up in the database. `DoubleBookingIT` fires 20
parallel HTTP requests at one space and asserts that exactly one returns 201.

The simulator follows the same rules. It only parks random cars in `FREE` spaces. A `RESERVED`
space is only taken when its reserved car arrives, which marks the reservation `FULFILLED`. That
car needs at least 5 minutes to drive there, so a new reservation stays visibly reserved. The
expiry job frees spaces whose reservation passed `expires_at`.

In the browser, the reserve dialog watches its space live. If another car takes it while you
type, the dialog says so at once and offers the nearest free space, keeping the form filled in.

## Demo mode

The free API sleeps, but the GitHub Pages link must always work.

```mermaid
stateDiagram-v2
    [*] --> checking
    checking --> live: GET /api/actuator/health answers UP within 3 s
    checking --> demo: timeout or error
    demo --> demo: retry every 20 s
    demo --> live: health answers UP (no page reload)
    live --> live: WebSocket drops, then reconnects with backoff
```

In demo mode RTK Query's base query sends every request to `DemoBackend` instead of `fetch`. It is
seeded from `src/demo/seed.json` (the same layout as the Flyway seed), runs the same weighting as
the server's simulator, keeps reservations in memory with the same rules, and emits the same
`{spaceId, code, status, at}` events. When the API answers, the app resets the RTK Query cache,
connects STOMP and carries on with live data. A banner and the header badge always show which mode
is active.

## Data model

```mermaid
erDiagram
    GARAGE ||--o{ LEVEL : has
    LEVEL ||--o{ SPACE : has
    SPACE ||--o{ RESERVATION : "is held by"
    SPACE ||--o{ OCCUPANCY_EVENT : records
    GARAGE ||--o{ PARKING_RATE : charges
    APP_USER ||--o{ RESERVATION : books
    APP_USER ||--o{ NOTIFICATION : receives

    GARAGE {
        bigint id PK
        varchar name
        varchar city
        varchar address
        double latitude
        double longitude
    }
    PARKING_RATE {
        bigint garage_id PK
        varchar space_type PK
        int paise_per_hour
    }
    APP_USER {
        bigint id PK
        varchar email UK
        varchar display_name
        varchar password_hash
        varchar role
    }
    NOTIFICATION {
        bigint id PK
        bigint user_id FK
        varchar kind
        varchar title
        varchar body
        bigint reservation_id FK
        timestamptz created_at
        timestamptz read_at
    }
    LEVEL {
        bigint id PK
        bigint garage_id FK
        varchar name
        int floor_number
        int width
        int height
    }
    SPACE {
        bigint id PK
        bigint level_id FK
        varchar code UK
        int x
        int y
        int w
        int h
        varchar status
        varchar type
        timestamptz status_changed_at
        bigint version
    }
    RESERVATION {
        bigint id PK
        bigint space_id FK
        varchar driver_name
        varchar plate
        timestamptz starts_at
        timestamptz expires_at
        varchar status
        bigint user_id FK
        varchar moved_from_code
        int amount_paise
        varchar payment_status
        varchar receipt_number UK
        varchar check_in_code UK
    }
    OCCUPANCY_EVENT {
        bigint id PK
        bigint space_id FK
        varchar type
        timestamptz occurred_at
    }
```

Migrations live in `backend/src/main/resources/db/migration`:

- `V1__init.sql` creates the schema.
- `V2__seed.sql` adds Central Plaza, Noida: 2 levels × 60 spaces in four rows with two driving
  lanes, accessible and EV spaces.
- `V3__occupancy_history.sql` adds a week of deterministic history so the analytics page has data
  on a fresh deployment.
- `V4__users.sql` adds accounts and links reservations to them.
- `V5__scheduled_bookings.sql` adds booking ahead: an exclusion constraint (btree_gist) on each
  space's `[starts_at, expires_at)` slots for SCHEDULED and ACTIVE bookings.
- `V6__pricing.sql` adds rates and the booking's price, payment and receipt.
- `V7__check_in_codes.sql` gives every booking a unique pass code.
- `V8__notifications.sql` adds the alert inbox.
- `V9__more_garages.sql` adds Cyber Hub (Gurugram) and Connaught Place (New Delhi), each garage's
  location, their rates and a week of history.
- `V10__web_push.sql` adds the server's VAPID key pair and each device's push subscription.
- `V11__demand_pricing.sql` adds each garage's demand pricing tiers, with CHECK constraints that
  keep them in order.
- `V12__admin_activity.sql` adds the admin activity log: who changed rates, demand pricing or the
  simulator, in the same transaction as the change.
- `V13__monthly_passes.sql` adds monthly passes (one per garage, plate and month) and each garage's
  pass price, and allows PASS as a booking's payment method.
- `V14__simulator_settings.sql` adds one shared row of simulator settings, so an admin change on
  any API copy reaches the copy that runs the simulator.

**Several API copies:** `JobLeader` holds a PostgreSQL advisory lock on its own connection, and
only the copy holding it runs the reservation expiry job and the simulator. Another copy takes
over at its next check if the leader stops. See [scaling.md](Scaling).

**Number-plate scan:** the camera frame inside the on-screen guide box (or a photo) is turned grey
and split into ink and background with Otsu's threshold, inverted when the text is light (green EV
and black plates), then read by Tesseract (LSTM, SIMD build) in a Web Worker, first as a single
line and then as sparse text. `parsePlate` tries every stretch of the result against the standard
(XX 00 XX 0000) and Bharat (00 BH 0000 XX) layouts, fixing letters and digits by position, and
prefers a known state code, then the longest reading, then the fewest fixes. The worker, core and
English model are copied into `ocr/` at build time (vite.config.ts), so no CDN is involved.

**Monthly passes:** pricing a booking also looks up a pass for the car's normalised plate, the
garage and the calendar month (garage time) the booking starts in. A covered booking costs nothing
and is marked paid by PASS when it is made, so it never shows a Pay button. Takings count pass
sales separately from bookings, and leave covered (zero-price) bookings out of the paid count.

**Busiest hours:** the admin heatmap averages each weekday hour over the past weeks, using only the
days that have sensor events, so a new garage does not look empty. Past days do not change, so the
result is cached per garage until midnight. The CSV export leaves out driver names and plates, and
prefixes a cell that starts with `=`, `+`, `-` or `@` so spreadsheets do not run it as a formula.

**Demand pricing:** quotes and bookings share one path, `ReservationService.priceOf`: the base rate
for the kind of space, moved by the tier the garage is in when the booking starts. For "now" that is
the share of spaces occupied or reserved; for a later slot it is the forecast for that hour (the
same forecast the Forecast page shows, up to 8 days ahead). The price is fixed when the booking is
made.

**Web Push:** after an alert's transaction commits, `PushService` delivers it to each of the user's
devices on virtual threads. The message is encrypted for that browser (RFC 8291: ECDH with its key,
HKDF with its auth secret, AES-128-GCM) and carries a VAPID JWT (ES256) signed with the server key,
which is created once and kept in `push_vapid_key`. Browsers supply the endpoint URL, so the API only
posts to known push services (Google, Mozilla, Microsoft, Apple); a 404 or 410 deletes the
subscription. "Ends soon" alerts are sent urgent with a 3-minute TTL, so an offline phone never
shows a stale warning.

**Forecast:** for each coming hour, the average occupancy at that hour over the last 7 days (their
low and high give the range), shifted by how far today differs from the usual right now; the
shift fades by 0.7 per hour ahead. Past days are cached until the garage's midnight.

**Analytics** replays `occupancy_event`. Occupancy at the start of the day comes from each space's
latest event before midnight. Each hour's value is time-weighted: 30 minutes at 40 cars and 30
minutes at 60 cars on 100 spaces is 50%.

## What I'd do next

*From the [README](https://github.com/Sristi27-sys/parkpulse#what-id-do-next).*

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
