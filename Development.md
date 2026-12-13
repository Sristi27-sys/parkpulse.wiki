> Running, testing and changing ParkPulse. Source of truth: [`CONTRIBUTING.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/CONTRIBUTING.md) in the repository.

Thanks for taking a look! This guide covers how the code is organised, how to run it, and what a
change needs before it is merged.

## Repository layout

```
parkpulse/
├── backend/        Spring Boot API (Java 21, Maven wrapper)
│   └── src/main/java/com/parkpulse/
│       ├── config/        CORS, WebSocket/STOMP, scheduling, OpenAPI, app properties
│       ├── security/      JWT filter chain, STOMP sign-in, rate limiting, 401/403 responses
│       ├── account/       sign-up and sign-in, users and roles, the admin account from env vars
│       ├── garage/        garages, levels, spaces, sensor events, SpaceStatusRecorder
│       ├── reservation/   bookings now or ahead, optimistic locking, expiry job, check-in codes,
│       │                  moving a booking to another space, booking alerts
│       ├── billing/       rates, GST, demand pricing
│       ├── pass/          monthly passes
│       ├── notification/  the alerts inbox and the per-user STOMP queue
│       ├── push/          Web Push: VAPID keys, RFC 8291 encryption, subscriptions
│       ├── mail/          optional email receipts
│       ├── admin/         admin stats, takings, busiest hours, activity log
│       ├── analytics/     hourly occupancy replayed from sensor events, the 12-hour forecast
│       ├── simulator/     rush-hour weighted sensor simulator and its shared settings
│       ├── cluster/       JobLeader: one API copy runs the scheduled jobs
│       ├── monitoring/    Prometheus metrics, trace ids on responses, metrics access
│       ├── events/        SpaceEventPublisher (in-memory | Kafka), STOMP relay, summary throttle
│       └── common/        errors (ProblemDetail), shared exceptions
├── frontend/       React + TypeScript + Vite
│   ├── src/
│   │   ├── api/           RTK Query API, types, live cache patching, problem details
│   │   ├── app/           Redux store and typed hooks
│   │   ├── connection/    health check, live/demo switching
│   │   ├── live/          STOMP client and useLiveSpaces
│   │   ├── demo/          demo backend, simulator and seed.json
│   │   ├── auth/          sign-in dialog, session, account menu
│   │   ├── garage/        garage picker and the Leaflet garage map
│   │   ├── map/           Konva floor map, summary cards, the route to a space
│   │   ├── reservations/  reserve dialog and validation
│   │   ├── billing/       prices, demand pricing, checkout dialog
│   │   ├── passes/        buying and listing monthly passes
│   │   ├── checkin/       QR pass and scanner
│   │   ├── ocr/           number-plate scan (Tesseract in the browser)
│   │   ├── notifications/ alerts menu, space watches, browser and Web Push alerts
│   │   ├── ev/            EV charging sessions
│   │   ├── forecast/      occupancy forecast card
│   │   ├── admin/         admin page cards
│   │   ├── layout/        app bar, colour mode, connection indicator, demo banner
│   │   ├── pwa/           service worker registration and update notice
│   │   └── pages/         the nine pages
│   ├── e2e/               Playwright end-to-end and axe accessibility tests
│   └── lighthouserc.json  Lighthouse budgets
├── loadtest/       k6 load test
├── docs/           architecture, deployment, monitoring, scaling, screenshots
├── docker-compose.yml, docker-compose.monitoring.yml, render.yaml, .github/workflows/
```

## Prerequisites

- **Java 21** (Temurin recommended). Maven comes with the wrapper (`./mvnw`).
- **Node 22.12+**, ideally **24 LTS** (see `frontend/.nvmrc`).
- **Docker**, for docker-compose and the Testcontainers integration tests. Optional: see below.
- **k6**, only to run the load test yourself.

## Running locally

```bash
# Database (or point SPRING_DATASOURCE_* at any PostgreSQL 16)
docker compose up -d postgres

# API on :8080, with the simulator running
cd backend && ./mvnw spring-boot:run

# Frontend on :5173
cd frontend && npm ci && npm run dev    # http://localhost:5173/parkpulse/
```

`docker compose up --build` runs PostgreSQL, Kafka and the API with the `kafka` profile instead.
Add `-f docker-compose.monitoring.yml` to that command to get Prometheus, Grafana and Jaeger too
(see [docs/monitoring.md](Monitoring)).

Sign-in works without any setup. To see the admin page locally, set `ADMIN_EMAIL` and
`ADMIN_PASSWORD` before starting the API; it creates that account, or updates its password, when
it starts.

## Tests

```bash
cd backend && ./mvnw verify
cd frontend && npm run lint && npm run format:check && npx tsc -b && npm test
cd frontend && npx playwright install chromium && npm run test:e2e   # end to end and axe, demo mode
cd frontend && npx @lhci/cli@0.17.0 autorun                          # Lighthouse, after test:e2e
```

- **Backend**: `*Test` classes are unit and `@WebMvcTest` tests (surefire, no database). `*IT`
  classes are integration tests (failsafe) against PostgreSQL. They start a `postgres:16-alpine`
  Testcontainer. **No Docker?** Create an empty PostgreSQL 16 database and run:

  ```bash
  PARKPULSE_TEST_DB_URL=jdbc:postgresql://localhost:5432/parkpulse_test \
  PARKPULSE_TEST_DB_USER=parkpulse PARKPULSE_TEST_DB_PASSWORD=parkpulse ./mvnw verify
  ```

  Integration tests switch the simulator off and clean up their reservations, so they can share
  one database.
- **Frontend**: Vitest with jsdom and Testing Library. The Konva canvas is mocked with
  `vitest-canvas-mock`.
- **End to end**: `frontend/e2e` holds Playwright tests. They build the site without an API URL
  (demo mode, so no backend is needed) into `dist-e2e`, serve it with `vite preview` on port 4173
  and drive Chromium. `accessibility.spec.ts` runs axe-core on every page and the space dialog, in
  light and dark mode, and fails on any WCAG 2.1 A/AA violation.
- **Lighthouse**: `lighthouserc.json` serves `dist-e2e` and checks the live map and analytics
  pages against performance, accessibility and Core Web Vitals budgets. Run it after `test:e2e`,
  which builds that folder.
- **Load**: `loadtest/parkpulse.js` runs against one or more API copies. See
  [docs/scaling.md](Scaling) for how to run it.

The backend and frontend suites run in GitHub Actions on every push and pull request that touches
their folder. The backend workflow also builds the Docker image and checks that it starts. The
frontend workflow runs the end-to-end, accessibility and Lighthouse checks before every deploy to
GitHub Pages. The load test runs on pushes that change `loadtest/` and can be started by hand.

## Conventions

### Backend
- **Controller → service → repository**, with constructor injection only (no field `@Autowired`).
- Records for DTOs. Entities expose behaviour (`changeStatus`, `cancel`) rather than setters.
- Every space status change goes through **`SpaceStatusRecorder`**, so the optimistic lock,
  occupancy events and real-time publishing apply everywhere.
- Errors are RFC 9457 `ProblemDetail`: 400 with an `errors` array of `{field, message}`, 401 or
  403 for sign-in and roles, 404 for unknown ids, 409 for conflicts.
- Add interfaces only when they hide a real choice. Today that's only `SpaceEventPublisher`
  (in-memory or Kafka).
- **Several API copies can run at once.** A scheduled job that must run once, not once per copy,
  returns early unless `JobLeader.isLeader()`. Settings every copy needs belong in the database,
  not in memory.
- Work that talks to the outside world after a change (email, Web Push) runs after the
  transaction commits, so its failure can't undo the change.
- **Migrations are append-only.** Never edit an applied `V*__*.sql`; add the next version instead.

### Frontend
- TypeScript `strict` with `noUncheckedIndexedAccess`. Avoid `any`.
- Server state lives in **RTK Query**. Live events patch the cache with `updateQueryData` instead
  of refetching.
- Anything the demo backend imitates must keep the same shapes and rules as the API. A new
  feature needs its demo version too, so the site works while the API sleeps.
- Take colours from the MUI theme so both colour modes keep enough contrast. A new page or dialog
  gets a case in `e2e/accessibility.spec.ts`.
- Format with Prettier (`npm run format`) and keep ESLint clean.

### Commits and pull requests
- [Conventional Commits](https://www.conventionalcommits.org/), scoped to `api` or `web` where it
  helps:
  - `feat(api): add EV charging sessions`
  - `fix(web): keep the tooltip inside the map on small screens`
  - `test(api): cover reservation expiry across midnight`
  - `docs: explain the Kafka profile`
  - `ci: cache Playwright browsers`
- Keep commits small and focused. Run the tests before pushing.
- Never commit secrets. Configuration comes from environment variables; document new ones in
  `frontend/.env.example`, `render.yaml` (with `sync: false` for secrets) and the README.

## Where to start

- How a sensor event reaches the browser: `SpaceStatusRecorder` → `SpaceEventPublisher` →
  `StompSpaceEventRelay` → `useLiveSpaces` → `liveCache.ts`.
- How double booking is prevented: `ReservationService.reserve` and `DoubleBookingIT`.
- How demo mode works: `useConnectionManager.ts` and `demo/demoBackend.ts`.
- How a price is worked out: `Pricing` and `DemandPricingService`, mirrored in
  `billing/pricing.ts` and `billing/demand.ts`.
- How an alert reaches a closed browser: `ReservationAlerts` → `NotificationService` →
  `PushService` → `WebPushCrypto`, and `frontend/public/sw.js` on the other end.
- How one copy is chosen for the scheduled jobs: `JobLeader` and `JobLeaderIT`.

The diagrams are in [docs/architecture.md](Architecture). Deployment is described in
[docs/deployment.md](Deployment), metrics and tracing in
[docs/monitoring.md](Monitoring), and running several copies in
[docs/scaling.md](Scaling).

## What I'd do next

*From the [README](https://github.com/Sristi27-sys/parkpulse#what-id-do-next).*

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
