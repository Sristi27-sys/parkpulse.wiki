> Load testing and running several API copies. Source of truth: [`docs/scaling.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/docs/scaling.md) in the repository.

The free deployment runs one API copy. Nothing in the API stops you running more behind a load
balancer, and a load test in CI checks that two copies sharing one database behave as one.

## What each copy needs

| Setting | Why |
|---|---|
| The same `SPRING_DATASOURCE_*` | Bookings, payments, passes and settings all live in PostgreSQL. |
| The same `JWT_SECRET` | A token signed by one copy must be accepted by the others. With it blank, each copy picks its own random key and sign-ins only work on the copy that issued them. |
| `SPRING_PROFILES_ACTIVE=kafka` and a shared broker | Live space changes reach browsers through each copy's WebSocket. With the default in-memory bus, a change made on copy A only reaches the browsers connected to copy A. With Kafka, every copy reads every event (each uses its own consumer group) and relays it to its own browsers. |
| Sticky sessions for `/ws` (if your balancer offers them) | SockJS falls back to HTTP polling, and those polling requests must reach the same copy. |

Personal alerts (notifications, push) are written to the database first, and a browser that misses
the live copy sees them on its next fetch. Web Push goes through the browser's push service, so it
works from any copy.

## Jobs that run once, not once per copy

Some work must not run on every copy. Holding a scheduled booking's space, the "your hold ends soon"
warning and expiring old bookings would race each other or warn a driver twice. And two simulators
would double the event rate.

`JobLeader` picks one copy for these jobs. Each copy keeps one database connection of its own
(outside the pool) and tries to take a PostgreSQL session advisory lock on it every 10 seconds
(`app.cluster.leader-check-ms`). The copy holding the lock runs the reservation expiry job and the
simulator. If that copy stops or loses its connection, PostgreSQL releases the lock and another
copy takes over at its next check. The log line `This API copy now runs the scheduled jobs` shows
which copy has it.

Simulator settings (paused or not, events a second) are stored in the `simulator_settings` table.
An admin change on any copy reaches the copy that is ticking within 5 seconds. Until an admin first
changes them, the `app.simulator.*` defaults apply.

Jobs that are safe on every copy stay on every copy:

- the garage summary broadcast, which goes to that copy's own browsers;
- the space-count gauges, so each copy reports metrics;
- the hourly inbox clean-up, which is a plain delete.

## The load test

[`loadtest/parkpulse.js`](https://github.com/Sristi27-sys/parkpulse/blob/main/loadtest/parkpulse.js) is a [k6](https://k6.io) script with three
scenarios. It sends each request to the next copy in `API_URLS`, as a round-robin balancer would.

| Scenario | What it does |
|---|---|
| `browse` | Up to 30 virtual drivers read the garages, a garage's summary and a level's spaces, every 1–2 s. |
| `book` | 8 drivers get a quote and book a random space; a 409 because the space was taken is expected. |
| `race` | 20 drivers book the **same** space at the same moment, half on each copy. |

It fails if any of these thresholds is broken:

- under 1% failed requests (a 409 does not count as a failure);
- p95 under 500 ms for reads and under 1 s for writes;
- more than 99% of checks pass;
- **exactly one** race winner and 19 losers.

[`.github/workflows/loadtest.yml`](https://github.com/Sristi27-sys/parkpulse/blob/main/.github/workflows/loadtest.yml) runs it on GitHub's runner.

1. It builds the jar and starts two copies on ports 8081 and 8082, sharing a PostgreSQL service
   and a generated `JWT_SECRET`.
2. It runs k6 against both copies.
3. It checks that exactly one copy logged that it runs the scheduled jobs.
4. It stops that copy and waits for the other one to take over.

The k6 summary and both API logs are uploaded as an artifact. The workflow runs when the load test
changes, or by hand from the Actions tab, with a longer duration if you want.

To run it yourself, start one or more copies with `APP_RATE_LIMIT_ENABLED=false`, since every
request comes from one address. Use a throwaway database, because the bookings it makes are real
rows. Then run:

```bash
API_URLS=http://localhost:8081,http://localhost:8082 k6 run loadtest/parkpulse.js
DURATION=5m k6 run loadtest/parkpulse.js   # one copy on :8080, a longer steady phase
```

A local check with two copies on a laptop (a Node script doing the same race and 2,700 reads, 30 at a
time) gave one winner and 19 rejections in each of three races, and reads at p50 82 ms and
p95 241 ms. Stopping the leading copy moved the scheduled jobs to the other copy in about 2 seconds.

## What I'd do next

*From the [README](https://github.com/Sristi27-sys/parkpulse#what-id-do-next).*

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
