> Taking ParkPulse live on free tiers. Source of truth: [`docs/deployment.md`](https://github.com/Sristi27-sys/parkpulse/blob/main/docs/deployment.md) in the repository.

ParkPulse runs entirely on free tiers:

| Part | Service | Deployed by |
|---|---|---|
| Frontend (React) | GitHub Pages: <https://sristi27-sys.github.io/parkpulse/> | `.github/workflows/frontend.yml` on every push to `main` |
| API (Spring Boot, Docker) | Render free web service | `render.yaml` blueprint, auto-deploy on push to `main` |
| Database (PostgreSQL 16) | Neon free tier | Flyway migrations run when the API starts |

The frontend works before any of the backend exists. Without an API it runs in **demo mode**, with
seed data and an in-browser simulator. Follow the steps below to connect it to a live API.

```mermaid
flowchart LR
    N["1 · Neon<br/>create database"] --> R["2 · Render<br/>Blueprint + env vars"] --> V["3 · GitHub<br/>VITE_API_URL / VITE_WS_URL"] --> C["4 · Check<br/>demo → live"]
```

## 1. Neon: create the database

1. Sign in at <https://neon.tech> and create a **project**.
   - Region: pick **AWS Asia Pacific (Singapore)**, the same region as the Render service, so
     queries stay fast.
   - Postgres version: **16**.
2. Use the default database, **`neondb`**, or add one named `parkpulse` under *Databases*. The
   examples below use `neondb`. Neon may create the project on a newer Postgres (18); that works,
   and Flyway only logs a "Flyway upgrade recommended" warning.
3. Open **Connect**. Untick *Connection pooling* to get the **direct** host (the one without
   `-pooler`), then copy the **host**, **user** and **password**.
   > Use the direct host. The pooled endpoint runs PgBouncer in transaction mode, which does not
   > work well with Hibernate's prepared statements or Flyway. The API already pools its own
   > connections (Hikari, at most 5, within Neon's free limits).
4. Build the JDBC URL. Neon shows a `postgresql://user:pass@host/db?...` string; **do not paste
   that string as-is**. Spring needs the `jdbc:` form, with the user and password in separate
   variables:

   ```text
   jdbc:postgresql://<host>/neondb?sslmode=require
   ```

   For example: `jdbc:postgresql://ep-cool-name-123456.ap-southeast-1.aws.neon.tech/neondb?sslmode=require`

You don't need to create any tables. On first start, Flyway creates the schema (`V1`), the
garage, levels and spaces (`V2`), and a week of history for the analytics page (`V3`).

## 2. Render: deploy the API from the blueprint

1. Sign in at <https://render.com> and connect the **Sristi27-sys** GitHub account.
2. Choose **New → Blueprint** and select the **`parkpulse`** repository. Render reads
   [`render.yaml`](https://github.com/Sristi27-sys/parkpulse/blob/main/render.yaml): one free Docker web service called `parkpulse-api` in Singapore,
   built from `backend/Dockerfile`.
3. Enter the four environment variables it asks for:

   | Key | Value |
   |---|---|
   | `SPRING_DATASOURCE_URL` | `jdbc:postgresql://<neon-host>/neondb?sslmode=require` |
   | `SPRING_DATASOURCE_USERNAME` | the Neon user |
   | `SPRING_DATASOURCE_PASSWORD` | the Neon password |
   | `APP_CORS_ALLOWED_ORIGINS` | `https://sristi27-sys.github.io,http://localhost:5173` |

   `APP_CORS_ALLOWED_ORIGINS` is a list of **origins**: scheme and host only, with no path and no
   trailing slash. It applies to REST, the health check and the `/ws` WebSocket.
4. Click **Apply**. The first build takes 5–10 minutes (Maven build, then the JRE image). Render
   marks the deploy as live when `GET /api/actuator/health` returns `UP`.
5. Copy the service URL, for example `https://parkpulse-api.onrender.com`. Render adds a suffix if
   the name is taken. Then check it:
   - `https://<service>.onrender.com/api/actuator/health` returns `{"status":"UP",...}`
   - `https://<service>.onrender.com/api/swagger-ui.html` opens the API docs

The container runs as a non-root user with `-XX:MaxRAMPercentage=75 -XX:+UseSerialGC`, sized for
the free plan's 512 MB. Every push to `main` redeploys it (`autoDeployTrigger: commit`).

## 3. GitHub: point the frontend at the API

Set two **repository variables**. These are variables, not secrets, because they end up in the
public JavaScript bundle anyway.

*Settings → Secrets and variables → Actions → Variables → New repository variable*

| Name | Value |
|---|---|
| `VITE_API_URL` | `https://<service>.onrender.com` (no trailing slash) |
| `VITE_WS_URL` | `wss://<service>.onrender.com/ws` |

Or, with the GitHub CLI:

```bash
gh variable set VITE_API_URL --body https://<service>.onrender.com
gh variable set VITE_WS_URL --body wss://<service>.onrender.com/ws
gh workflow run frontend.yml        # rebuild and redeploy Pages with the new values
```

Without the CLI, open *Actions → Frontend → Run workflow* on `main`.

## 4. Check it end to end

1. Open <https://sristi27-sys.github.io/parkpulse/> while the API is asleep. That's the normal
   state after 15 minutes without traffic. You should see the **Demo** badge and the banner
   *"Demo data – live API is waking up"*. That first request also wakes the server.
2. Leave the tab open. Within about a minute, once Render has started the API and the next 20-second
   retry runs, the badge turns **Live** and the banner disappears. The page doesn't reload.
3. Click a green space and reserve it. It should turn amber in a second browser window too.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Always in demo mode, even when `/api/actuator/health` works in a new tab | CORS: `APP_CORS_ALLOWED_ORIGINS` on Render must contain exactly `https://sristi27-sys.github.io`. The browser console shows a CORS error on `/api/actuator/health`. |
| Live data loads but the badge stays on **Connecting / Reconnecting** | `VITE_WS_URL` is wrong. It must be `wss://` (not `ws://`) and end in `/ws`. Rebuild the frontend after changing it. |
| Render deploy fails its health check | Open the service *Logs*. `Connection refused` or `password authentication failed` means the `SPRING_DATASOURCE_*` values are wrong. An SSL error means `?sslmode=require` is missing. |
| `UnknownHostException` in the Render log | The host in `SPRING_DATASOURCE_URL` is wrong, for example a placeholder such as `<host>` left in. Paste the real Neon host (`ep-…neon.tech`) and redeploy. |
| The API starts locally but not in the Docker image | The image runs a JRE, which leaves out some JDK modules (for example `jdk.random`). CI's *Image starts and reports UP* step runs the real image to catch this before Render does. |
| `FlywayValidateException: checksum mismatch` | An applied migration file was edited. Never edit `V1`–`V3`; add a new `V4__….sql` instead. |
| Analytics shows 0% before a certain time today | Expected on deploy day: history is seeded for the previous 7 days, and today's data starts when the API first ran. |
| The first page load takes a minute | The free Render plan sleeps after 15 minutes idle. Demo mode covers the wait. Neon also suspends idle databases, which adds about a second to the first query. |
| Pages shows 404 | *Settings → Pages* must have the source set to **GitHub Actions**. Check that the *Frontend* workflow's deploy job succeeded. |

## Running the stack with Docker instead

To run everything locally, including the Kafka event bus:

```bash
docker compose up --build    # PostgreSQL 16 + Kafka (KRaft) + API with the kafka profile on :8080
cd frontend && npm ci && npm run dev
```

See the [README](https://github.com/Sristi27-sys/parkpulse/blob/main/README.md#run-locally) for running without Docker.
