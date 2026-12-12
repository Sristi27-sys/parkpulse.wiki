> Running, testing and changing ParkPulse. Source of truth: [`CONTRIBUTING.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/CONTRIBUTING.md) in the repository.

Thanks for taking a look! This guide covers how the code is organised, how to run it, and what a
change needs before it is merged.

## Repository layout

```
parkpulse/
├── backend/        Spring Boot API (Java 21, Maven wrapper)
│   └── src/main/java/com/parkpulse/
│       ├── config/       CORS, WebSocket/STOMP, scheduling, OpenAPI
│       ├── garage/       garages, levels, spaces, sensor events, SpaceStatusRecorder
│       ├── reservation/  reservations, optimistic locking, expiry job
│       ├── simulator/    rush-hour weighted sensor simulator
│       ├── events/       SpaceEventPublisher (in-memory | Kafka), STOMP relay, summary throttle
│       ├── analytics/    hourly occupancy replayed from sensor events
│       └── common/       errors (ProblemDetail), shared exceptions
├── frontend/       React + TypeScript + Vite
│   └── src/
│       ├── api/          RTK Query API, types, live cache patching
│       ├── connection/   health check, live/demo switching
│       ├── live/         STOMP client and useLiveSpaces / useLiveSummary
│       ├── demo/         demo backend, simulator and seed.json
│       ├── map/          Konva floor map
│       ├── reservations/ reserve dialog and validation
│       └── pages/        the five pages
├── docs/           architecture, deployment, screenshots
├── docker-compose.yml, render.yaml, .github/workflows/
```

## Prerequisites

- **Java 21** (Temurin recommended). Maven comes with the wrapper (`./mvnw`).
- **Node 22.12+**, ideally **24 LTS** (see `frontend/.nvmrc`).
- **Docker**, for docker-compose and the Testcontainers integration tests. Optional: see below.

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

## Tests

```bash
cd backend && ./mvnw verify
cd frontend && npm run lint && npm run format:check && npm test
cd frontend && npx playwright install chromium && npm run test:e2e   # end-to-end, demo mode
```

- **End to end**: `frontend/e2e` holds Playwright tests. They build the site without an API URL
  (demo mode, so no backend is needed), serve it with `vite preview` on port 4173 and drive
  Chromium. CI runs them before every deploy and keeps the report when they fail.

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

Both suites run in GitHub Actions on every push and pull request that touches their folder. The
backend workflow also builds the Docker image.

## Conventions

### Backend
- **Controller → service → repository**, with constructor injection only (no field `@Autowired`).
- Records for DTOs. Entities expose behaviour (`changeStatus`, `cancel`) rather than setters.
- Every space status change goes through **`SpaceStatusRecorder`**, so the optimistic lock,
  occupancy events and real-time publishing apply everywhere.
- Errors are RFC 9457 `ProblemDetail`: 400 with an `errors` array of `{field, message}`, 404 for
  unknown ids, 409 for conflicts.
- Add interfaces only when they hide a real choice. Today that's only `SpaceEventPublisher`
  (in-memory or Kafka).
- **Migrations are append-only.** Never edit an applied `V*__*.sql`; add the next version instead.

### Frontend
- TypeScript `strict` with `noUncheckedIndexedAccess`. Avoid `any`.
- Server state lives in **RTK Query**. Live events patch the cache with `updateQueryData` instead
  of refetching.
- Anything the demo backend imitates must keep the same shapes and rules as the API.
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
- Never commit secrets. Configuration comes from environment variables; document new ones in the
  `.env.example` files and the README.

## Where to start

- How a sensor event reaches the browser: `SpaceStatusRecorder` → `SpaceEventPublisher` →
  `StompSpaceEventRelay` → `useLiveSpaces` → `liveCache.ts`.
- How double booking is prevented: `ReservationService.reserve` and `DoubleBookingIT`.
- How demo mode works: `useConnectionManager.ts` and `demo/demoBackend.ts`.

The diagrams are in [docs/architecture.md](Architecture), and deployment is described in
[docs/deployment.md](Deployment).
