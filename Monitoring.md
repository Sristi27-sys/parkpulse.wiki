> Metrics, traces and dashboards for the API. Source of truth: [`docs/monitoring.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/docs/monitoring.md) in the repository.

The API records metrics with Micrometer and traces with OpenTelemetry. Both work without any outside
service; exporting them is opt-in.

## Metrics

`GET /api/actuator/prometheus` (Prometheus text format) and `GET /api/actuator/metrics` need either
an admin token or HTTP Basic as user `metrics` with the `METRICS_PASSWORD` environment variable.
With no password set, only an admin can read them. `/api/actuator/health` stays public.

Besides the HTTP, JVM, HikariCP and Tomcat metrics Spring Boot records, the API adds:

| Metric | Tags | What it counts |
|---|---|---|
| `parkpulse_bookings_total` | `garage`, `start` (now / later), `demand_tier` | Bookings made |
| `parkpulse_payments_total` | `garage`, `method` | Checkouts |
| `parkpulse_takings_rupees_total` | `garage` | Money taken, GST included |
| `parkpulse_spaces` | `garage`, `status` | Spaces free, occupied and reserved (refreshed every 30 s) |
| `parkpulse_push_delivery_seconds` | `kind`, `outcome` (delivered / gone / rejected / failed) | Web Push deliveries, timed |

Every series also has `application="parkpulse-api"`. HTTP request timings are histograms, so
Prometheus can work out percentiles.

## Traces

Every request gets a trace id. It appears in the log lines for that request, in an `X-Trace-Id`
response header, and as `traceId` in error bodies; the web app shows it after a server error
("reference …") so a user can quote it. A Web Push delivery is a child span of the request that
caused it.

Spans are exported over OTLP only when `MANAGEMENT_OTLP_TRACING_ENDPOINT` is set (for example
`http://localhost:4318/v1/traces`). `TRACING_SAMPLE_RATE` (default `0.1`) is the share of requests
whose spans are kept. A hosted backend that needs an API key takes it as a header, for example
`MANAGEMENT_OTLP_TRACING_HEADERS_AUTHORIZATION`.

## Local stack

```bash
docker compose -f docker-compose.yml -f docker-compose.monitoring.yml up --build
```

This adds Prometheus (http://localhost:9090), Jaeger (http://localhost:16686) and Grafana
(http://localhost:3000) with a "ParkPulse API" dashboard: request rate and errors, 95th percentile
latency per endpoint, spaces by status, bookings by garage and demand tier, takings, push outcomes,
heap and database connections. Its files are in [monitoring/](https://github.com/Sristi27-sys/parkpulse/tree/main/docs/monitoring).

For the hosted API on Render, point a hosted Prometheus or Grafana Agent at
`https://<service>.onrender.com/api/actuator/prometheus` with the `metrics` user and the password
set in the Render dashboard.

## What I'd do next

*From the [README](https://github.com/Sristi27-sys/parkpulse#what-id-do-next).*

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
