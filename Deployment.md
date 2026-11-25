# Deployment

Production runs on **Railway** from the `Dockerfile`: one Node server serves the built app and the API on Railway's `PORT`.

## Docker image

Multi-stage (`node:22-alpine`):

1. **builder:** `npm ci`, then `npm run build`. `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` and `VITE_USE_MOCK_DATA` are **build args**, because Vite bakes them into the frontend. Railway passes service variables as build args automatically.
2. **runner:** `npm ci --omit=dev`, copies `dist/`, `server/` and `shared/`, runs `node server/index.js` with `NODE_ENV=production`.

> If you add a new top-level folder the server imports, copy it into the runner stage too (like `shared/`).

## Railway setup

1. **New Project → Deploy from GitHub repo**; Railway builds the `Dockerfile`.
2. **Variables:** `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `ANTHROPIC_API_KEY`, `GEOAPIFY_API_KEY`, `TICKETMASTER_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `DOCUMENT_ENCRYPTION_KEYS`. Don't set `PORT`.
3. **Settings:** Networking → Generate Domain; Deploy → Healthcheck Path `/health`.
4. Add the Railway URL to Supabase Auth (**Site URL** and **Redirect URLs**, e.g. `https://<app>.up.railway.app/**`) and to Google Cloud (**Authorized JavaScript origins**) for Google sign-in.

## Releasing

1. Merge feature PRs into `dev`; CI runs.
2. Push any new migrations to the live database (`npx supabase db push`).
3. PR `dev` → `main`. Railway rebuilds on every push to the branch its service is connected to (normally `main`), so merging deploys.
4. Check `/health` and generate a test trip.

Generation jobs survive redeploys: the sweeper retries or fails jobs a stopped server left behind ([[Architecture]]).

## Production behavior

- `DAILY_GENERATION_LIMIT` is ignored when `NODE_ENV=production`.
- Logs are JSON (pino) at `info` by default; set `LOG_LEVEL` to change it.
- `trust proxy` is set to 1 (Railway's proxy), so rate limits see the real client IP.
