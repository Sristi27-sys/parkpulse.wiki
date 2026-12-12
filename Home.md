**ParkPulse** is a real-time smart parking dashboard. Sensor events stream from a Spring Boot API
to every open browser over WebSockets, spaces change colour the moment a car arrives or leaves, and
two people reserving the same space at the same moment can never both succeed.

**▶ [Live demo](https://sristi27-sys.github.io/parkpulse/)**: the free API sleeps when idle. The app shows
demo data while it wakes (about a minute), then switches to live data by itself.

![Live map](https://raw.githubusercontent.com/Sristi27-sys/parkpulse/main/docs/screenshots/live-map.png)

## Guides

| Page | What's in it |
|---|---|
| [[Architecture]] | Deployment, API layers, the real-time event sequence, the double-booking race, demo mode, data model |
| [[Deployment]] | Neon, Render and GitHub Pages step by step, repository variables, troubleshooting |
| [[Development]] | Repository layout, running and testing locally, conventions, where to start reading |

## At a glance

| | |
|---|---|
| Frontend | React 19, TypeScript (strict), Vite, Redux Toolkit + RTK Query, Material UI, react-konva, Recharts |
| Real-time | STOMP over native WebSocket at `/ws`, a topic per level, throttled garage summary |
| Backend | Java 21, Spring Boot 3.5, Spring Data JPA, Flyway, springdoc-openapi |
| Double booking | `@Version` optimistic locking, 409 ProblemDetail; proven by a 20-thread integration test |
| Event bus | `SpaceEventPublisher`: in-memory (default) or Kafka (`kafka` profile) |
| Hosting | GitHub Pages · Render (Docker) · Neon PostgreSQL, all free tiers |

Source: [github.com/Sristi27-sys/parkpulse](https://github.com/Sristi27-sys/parkpulse) ·
Author: **Sristi Rajput**: [LinkedIn](https://www.linkedin.com/in/sristi-rajput) · [GitHub](https://github.com/Sristi27-sys)
