> What ParkPulse does, feature by feature. Source of truth: [the README](https://github.com/Sristi27-sys/parkpulse#features) in the repository.

- **Live floor map:** each level drawn to scale with Konva: lanes, entry, EV and accessible
  spaces. Spaces turn green, red or amber within a second of a sensor event. Zoom, pan, and hover
  for the space code, status and how long ago it changed.
- **Reservations with no double booking:** reserve a free space for 15–120 minutes. Concurrent
  attempts are settled by optimistic locking, and the loser gets a clear 409. Holds expire on their
  own, and the reserved car's arrival fulfils the reservation.
- **Live summary:** free / occupied / reserved counts pushed to every browser, throttled to once
  per second.
- **Analytics:** hourly occupancy per level for any day, with the peak hour, replayed from the
  sensor event log.
- **Sensor simulator:** rush-hour weighted (09:00–11:00 and 17:00–20:00 local time). Pause it or
  change its speed from the UI. It goes through the same business rules as real users.
- **Book now or later:** hold a space now, or book a slot up to 7 days ahead. PostgreSQL's
  exclusion constraint stops overlapping slots; the space is held 10 minutes before the start, and
  if a car is parked there the booking moves to the nearest free space of the same kind.
- **Accounts (optional):** sign up to see your bookings in one place and get alerts; guests still
  book with a name and plate. JWT (HS256) sign-in, BCrypt passwords, rate-limited writes, and an
  admin role for the simulator and admin page.
- **Pricing and checkout:** hourly rates per garage and kind of space, GST included, a simulated
  checkout (UPI, card or wallet; no real payment) and a printable GST receipt. Cancelling a paid
  booking refunds it.
- **Demand pricing:** the hourly rate moves with how full the garage is when the booking starts:
  10% off below 30% full, +20% from 70% and +40% from 90% by default, each garage set by the admin.
  "Now" counts parked and held spaces; a later slot uses the occupancy forecast for that hour. The
  booking dialog says why a price moved, and a booking keeps the price it was quoted.
- **Monthly passes:** a signed-in driver buys a pass for one garage, one number plate and this month
  or next (simulated checkout). That car's bookings there in the month cost nothing; the booking
  dialog says so and the receipt shows "paid by monthly pass". The admin sets each garage's pass
  price, and pass sales appear in the month's takings and the CSV.
- **Number-plate scan:** a camera button on every plate field (booking, lookup, passes) reads the
  plate with the phone camera or from a photo, and the Check in page can find a car's booking from
  its plate. Tesseract runs in the browser (nothing is uploaded), loads only on first use, and is
  served from the site itself; the result is fitted to Indian plate layouts, fixing O/0, I/1, B/8
  and similar mix-ups by position, and the driver can correct it before using it.
- **QR passes and check-in:** every booking has a pass with a QR code. Scan it with the phone
  camera on the Check in page (or type its 8-character code) when the car arrives.
- **Route to your space:** each booking (and the check-in screen) shows the way from the entrance
  to the space on the floor map, as an animated path with turn-by-turn directions and the distance.
  The aisles are worked out from the layout itself, so any level gets a route.
- **Alerts:** signed-in drivers hear when their hold starts, ends in 2 minutes, expires or moves,
  pushed over STOMP to their own queue and kept in an inbox. Anyone can watch a taken space and get
  an alert when it frees up. Alerts show as toasts and, if allowed, as browser notifications.
- **Push alerts with the app closed:** turn on Web Push in the alerts menu and booking alerts reach
  the phone or desktop even when no ParkPulse tab is open. The API encrypts each alert for that
  browser (RFC 8291) and signs it with its own VAPID key (RFC 8292), using only the JDK; the key
  pair is created on first start, so there is nothing to configure.
- **Three garages on a map:** Noida, Gurugram and New Delhi on an OpenStreetMap (Leaflet), coloured
  by free spaces, with a garage picker for every page.
- **EV charging:** each EV bay shows its charging session (charge, kWh delivered, time to full),
  simulated from the bay sensor.
- **Occupancy forecast:** the next 12 hours from the last week's pattern, adjusted for how today
  differs, with the likely range.
- **Admin page:** today's bookings, holds and takings per garage, takings for any month day by day
  (every payment is kept) with a CSV download for the accounts, a heatmap of the busiest weekday
  hours over the last 1, 4 or 8 weeks, editable hourly rates and demand pricing, and an activity log
  of who changed rates, pricing or the simulator.
- **Monitoring and tracing:** Prometheus metrics (requests, latency histograms, bookings, takings,
  spaces by status, push outcomes) for an admin or a scraper, and OpenTelemetry traces: every
  response and error carries its trace id, which the app shows after a server error. A compose file
  adds Prometheus, Grafana (with a dashboard) and Jaeger locally. See
  [docs/monitoring.md](Monitoring).
- **Email receipts (optional):** with an SMTP server configured, signed-in drivers get each
  booking receipt and monthly pass by email, sent after the payment commits so mail trouble
  never touches a payment. Off by default; see [docs/deployment.md](Deployment).
- **Several API copies, load tested:** one copy at a time runs the booking expiry job and the
  simulator, chosen with a PostgreSQL advisory lock, and another takes over if it stops. A k6 load
  test in CI runs two copies on one database, and 20 drivers racing for one space across them get
  exactly one booking. See [docs/scaling.md](Scaling).
- **Accessibility and speed checked in CI:** axe-core scans every page and the space dialog in
  light and dark mode for WCAG 2.1 A/AA problems, and Lighthouse holds the build to performance,
  accessibility and Core Web Vitals budgets (LCP under 2.5 s, CLS under 0.1, JavaScript under
  600 KB) before each deploy.
- **Installable (PWA):** a web app manifest and service worker; the app opens offline in demo mode.
- **Always-on demo:** if the API is asleep, the app runs the same logic in the browser and retries
  every 20 seconds.
- **Kafka profile:** the same event flow over Apache Kafka, run locally with docker-compose.

| Live map | Garages |
|---|---|
| ![Live floor map with free, occupied and reserved counts and a garage picker](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/live-map.png) | ![Three garages on an OpenStreetMap map, each with free spaces, rates and a forecast hint](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/garages.png) |
| **Analytics and forecast** | **Mobile, dark mode** |
| ![Yesterday's occupancy by hour per level, and the next 12 hours forecast with a likely range](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/analytics.png) | ![The live map on a phone in dark mode](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/mobile-dark.png) |

## What I'd do next

- Ingest real sensor data over MQTT, with Kafka as the backbone
- Real charger telemetry (OCPP) instead of simulated EV sessions
- A real payment gateway (in test mode) behind the checkout
- Sign-in with an identity provider (OIDC) next to email and password
