> The REST and STOMP API. Source of truth: [the README](https://github.com/Sristi27-sys/parkpulse#api-overview) in the repository.

All endpoints are under `/api` and errors are RFC 9457 ProblemDetail.

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Create an account or sign in; returns a bearer token |
| GET | `/auth/me` | The signed-in user |
| GET | `/garages` | List garages, with address and coordinates |
| GET | `/garages/{id}/rates` | Hourly rates by kind of space (paise, GST included) |
| GET | `/garages/{id}/levels` | Levels with map dimensions |
| GET | `/levels/{id}/spaces` | Spaces with position and current status |
| GET | `/garages/{id}/summary` | Free / occupied / reserved per level and in total |
| POST | `/reservations` | Reserve a space now or for a later slot (`spaceId`, `driverName`, `plate`, `minutes` 15–120, optional `startsAt`) |
| GET | `/reservations?plate=` | Reservations for a number plate |
| GET | `/reservations/mine` | The signed-in user's reservations |
| GET | `/reservations/space/{id}/slots` | A space's booked slots from now on |
| GET | `/reservations/quote?spaceId=&minutes=&startsAt=&plate=` | The price of a booking, with the demand tier (optional `startsAt` prices a later slot; `plate` checks for a monthly pass) |
| POST | `/reservations/{id}/pay` | Simulated checkout (`method`: UPI, CARD or WALLET) |
| GET | `/reservations/{id}/receipt` | GST receipt of a paid booking |
| GET | `/reservations/check-in/{code}` | The booking behind a pass |
| POST | `/reservations/check-in` | Check in with a pass code: the car has arrived |
| DELETE | `/reservations/{id}` | Cancel a booking (refunded if paid) |
| GET | `/garages/{id}/pass-price` | The price of a monthly pass |
| GET | `/passes/mine` | The signed-in user's monthly passes |
| POST | `/passes` | Buy a monthly pass (`garageId`, `plate`, `month` this or next, `method`) |
| GET | `/notifications` | The signed-in user's alerts; `POST /notifications/read` marks them read |
| GET | `/push/public-key` | The VAPID key a browser subscribes to Web Push with |
| POST / DELETE | `/push/subscriptions` | Turn push alerts on (the browser's subscription) or off (`?endpoint=`) for this device |
| GET | `/garages/{id}/analytics/hourly?date=` | Occupancy % per hour for a day |
| GET | `/garages/{id}/analytics/forecast?hours=` | Expected occupancy for the coming 1–24 hours, with a range |
| GET / PUT | `/simulator` | Read or change the simulator (`enabled`, `eventsPerSecond`; changing it needs the admin) |
| GET | `/admin/garages/{id}/stats` | Admin: today's bookings, holds and takings |
| GET | `/admin/garages/{id}/takings?month=YYYY-MM` | Admin: a month's takings, day by day (this month by default) |
| PUT | `/admin/garages/{id}/rates` | Admin: set hourly rates |
| PUT | `/admin/garages/{id}/pass-price` | Admin: set the monthly pass price |
| GET / PUT | `/admin/garages/{id}/demand-pricing` | Admin: demand pricing tiers, and the tier right now |
| GET | `/admin/garages/{id}/takings.csv?month=YYYY-MM` | Admin: a month's paid bookings as CSV (no driver details) |
| GET | `/admin/garages/{id}/busy-hours?weeks=` | Admin: average occupancy by weekday and hour over the last 1–8 weeks |
| GET | `/admin/activity?limit=` | Admin: who changed rates, demand pricing or the simulator, newest first |
| GET | `/actuator/prometheus`, `/actuator/metrics` | Metrics, for an admin token or the `metrics` user (HTTP Basic, `METRICS_PASSWORD`) |

STOMP endpoint `/ws` (native WebSocket): `/topic/levels/{levelId}/spaces` and `/topic/garages/{id}/summary`. Connect with `Authorization: Bearer <token>` in the STOMP CONNECT headers to also receive your booking alerts on `/user/queue/notifications` (the inbox is `GET /api/notifications`).

## What I'd do next

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
