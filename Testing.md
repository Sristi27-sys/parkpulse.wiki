> What the automated tests cover and how to run them. Source of truth: [the README](https://github.com/Sristi27-sys/parkpulse#testing) in the repository.

390 automated tests in all. GitHub Actions runs them on every push that changes the backend or frontend:

```bash
cd backend && ./mvnw verify     # 215 tests: 133 unit + @WebMvcTest, then 82 integration tests on PostgreSQL
cd frontend && npm test          # 152 tests (Vitest + Testing Library)
cd frontend && npm run test:e2e  # 23 tests: Playwright + axe in Chromium, against a demo-mode build (first: npx playwright install chromium)
cd frontend && npx @lhci/cli@0.17.0 autorun  # Lighthouse budgets on that build (dist-e2e); see lighthouserc.json
```

- **Backend unit tests:** reservation rules, simulator weighting and rate, the analytics
  time-weighting maths, and the Kafka publisher's send-after-commit.
- **`@WebMvcTest`:** every controller, with validation (400 with field details), 404 and 409 mapping.
- **Integration (Testcontainers PostgreSQL):**
  - Flyway migrations and seed shape;
  - repositories and optimistic-lock versioning;
  - the reservation lifecycle and expiry job;
  - the **20-thread double-booking test**;
  - a real STOMP client receiving a published event, and a signed-in client receiving only its
    own alerts;
  - sign-up, ownership and the admin role; rate limiting;
  - booking ahead, moving a booking whose space is taken, checkout, check-in and the admin API;
  - CORS for REST, health and WebSocket;
  - two copies competing for the scheduled jobs, and one taking over from the other;
  - email receipts to signed-in drivers (with a stand-in mail server), and none for guests.
  
  Without Docker, set `PARKPULSE_TEST_DB_URL` to an empty PostgreSQL 16 database to run them.
- **Frontend:** cache patching, the connection reducer and health timeout, the demo simulator and
  backend, reserve-dialog validation, a Konva render test with mock data, the demo-mode fallback,
  sign-in, checkout, passes, alerts, garages, the admin page, the forecast and EV sessions.
- **Load (k6, `.github/workflows/loadtest.yml`):** two API copies on one database under browsing
  and booking traffic, a 20-driver race for one space across both copies, and failover of the
  scheduled jobs. See [docs/scaling.md](Scaling).
- **End to end (Playwright, in CI before every deploy):** reserve, pay and check in with the pass;
  switch garage and see its chargers; the forecast; watching a space; the manifest and service
  worker.
- **Accessibility (axe-core, in the Playwright run):** eight pages and the space dialog, in light
  and dark mode, with no WCAG 2.1 A/AA violations. Automated checks find about half of real
  problems, so keyboard and screen-reader use still need testing by a person.
- **Speed (Lighthouse CI, after the Playwright run):** the live map and analytics pages, desktop
  preset, median of 3 runs. Locally they score 0.99 for performance and 1.0 for accessibility,
  with LCP about 0.8–0.9 s; CI fails under 0.85 performance or 0.95 accessibility, or over the
  LCP, CLS, blocking-time or JavaScript budgets.

## What I'd do next

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
