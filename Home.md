**ParkPulse** is a real-time smart parking dashboard. Sensor events stream from a Spring Boot API
to every open browser over WebSockets, spaces change colour the moment a car arrives or leaves, and
two people reserving the same space at the same moment can never both succeed.

**▶ [Live demo](https://sristi27-sys.github.io/parkpulse/)**: the free API sleeps when idle. The app shows
demo data while it wakes (about a minute), then switches to live data by itself.

![ParkPulse demo: the live floor map updating, reserving and paying for a space, the QR pass, the garage map, EV chargers, the 12-hour forecast, an admin's takings by month and dark mode](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/demo.gif)

*A 40-second tour, recorded against the real API: reserve a free space, pay through the simulated checkout, open the QR
pass, then the garage map, EV chargers, the forecast, an admin's takings by month and dark mode.*

## Guides

| Page | What's in it |
|---|---|
| [[Features]] | Every feature in detail, with screenshots |
| [[Architecture]] | Deployment, API layers, the real-time event sequence, the double-booking race, demo mode, data model |
| [[API]] | Every REST endpoint and the STOMP topics |
| [[Deployment]] | Neon, Render and GitHub Pages step by step, repository variables, optional email receipts, troubleshooting |
| [[Monitoring]] | Prometheus metrics, OpenTelemetry traces, and a local Prometheus, Grafana and Jaeger setup |
| [[Scaling]] | Running several API copies, which jobs run once, and the k6 load test |
| [[Development]] | Repository layout, running and testing locally, conventions, where to start reading |
| [[Testing]] | What the 390 tests cover, the load test, and the accessibility and Lighthouse checks |

## At a glance

| | |
|---|---|
| Frontend | React 19, TypeScript (strict), Vite 8, Redux Toolkit + RTK Query, Material UI 9, react-konva, Recharts, Leaflet, React Router |
| Real-time | STOMP over native WebSocket at `/ws`, a topic per level, throttled garage summary; Web Push (VAPID, RFC 8291) for alerts with the app closed |
| In the browser | Tesseract.js plate scan (self-hosted), QR passes read with the `BarcodeDetector` API, an installable PWA that opens offline in demo mode |
| Backend | Java 21, Spring Boot 3.5 (Web, WebSocket, Data JPA, Validation, Actuator, Security with JWT, Mail), Flyway, springdoc-openapi |
| Double booking | `@Version` optimistic locking, 409 ProblemDetail; proven by a 20-thread integration test |
| Event bus | `SpaceEventPublisher`: in-memory (default) or Kafka (`kafka` profile) |
| Accounts | Optional sign-in (JWT, BCrypt), guests book by plate; an admin role; rate-limited writes |
| Bookings | Now or up to 7 days ahead (PostgreSQL exclusion constraint), moved if the space is taken |
| Payments | Rates per garage and space type, demand pricing, monthly passes, simulated checkout, GST receipts (optionally by email), refunds on cancel |
| Check-in | A QR pass per booking scanned with the phone camera, number-plate scan in the browser, a route from the entrance to the space |
| Alerts | Hold started / ending / expired / moved over a per-user STOMP queue and Web Push (even with the app closed); watch a taken space |
| Garages | Three garages on an OpenStreetMap (Leaflet); admin stats, takings by month, busiest hours, rates and an activity log |
| Insight | EV charging sessions and a 12-hour occupancy forecast |
| Operations | Micrometer with Prometheus metrics, OpenTelemetry traces (OTLP export), scheduled jobs run by one API copy at a time, a k6 load test in CI |
| Testing | 390 tests: 215 backend (133 JUnit unit and controller, 82 Testcontainers integration), 152 Vitest, 23 Playwright end to end with axe-core accessibility; plus Lighthouse budgets before every website deploy |
| Hosting | GitHub Pages · Render (Docker) · Neon PostgreSQL, all free tiers |

## What I'd do next

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password

Source: [github.com/Sristi27-sys/parkpulse](https://github.com/Sristi27-sys/parkpulse) ·
Author: **Sristi Rajput**: [LinkedIn](https://www.linkedin.com/in/sristi-rajput) · [GitHub](https://github.com/Sristi27-sys)
