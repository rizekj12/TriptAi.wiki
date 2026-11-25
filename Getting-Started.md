# Getting Started

## Prerequisites

- **Node.js 22+** (`package.json` → `engines`; CI and the Docker image use Node 22. The README says 20.6+, which is the minimum for `--env-file`, but use 22.)
- **Docker Desktop**, for a local Supabase stack
- API keys: Anthropic, Geoapify, Ticketmaster (free "Consumer Key" from developer.ticketmaster.com). Ask Josh or Tylean for shared dev keys rather than creating paid accounts.

## 1. Clone and install

```bash
git clone https://github.com/rizekj12/TriptAi.git
cd TriptAi
git checkout dev          # day-to-day work happens on dev, see Development Workflow
npm install               # also installs the Supabase CLI (run it with npx supabase)
```

## 2. Start a local database

```bash
npx supabase start        # builds Postgres, Auth, Storage, etc. from supabase/migrations
npx supabase status       # prints the API URL, anon key and service_role key
```

Local services:

| Service | URL |
|---|---|
| Supabase API | http://127.0.0.1:54321 |
| Studio (DB admin UI) | http://127.0.0.1:54323 |
| Mailpit (password-reset and other emails) | http://127.0.0.1:54324 |

Sign up locally with email and password. Google sign-in isn't configured locally. `npx supabase stop` shuts it down.

## 3. Create `.env` in the project root

```bash
# Browser + server (VITE_ values are baked into the frontend at build time)
VITE_SUPABASE_URL=http://127.0.0.1:54321
VITE_SUPABASE_ANON_KEY=<anon key from supabase status>

# Server only. Never prefix these with VITE_ (that would ship them to the browser)
SUPABASE_SERVICE_ROLE_KEY=<service_role key from supabase status>
ANTHROPIC_API_KEY=...
GEOAPIFY_API_KEY=...
TICKETMASTER_API_KEY=...          # without it, trips have no local events
DOCUMENT_ENCRYPTION_KEYS=1:<32 random bytes, base64>

# Optional
# CORS_ORIGINS=http://localhost:3000
# DAILY_GENERATION_LIMIT=100      # local testing only; ignored when NODE_ENV=production (default 4)
# LOG_LEVEL=debug                 # trace|debug|info|warn|error|silent
# VITE_USE_MOCK_DATA=true         # skip Claude and use sample data for UI work
```

Generate an encryption key with:

```bash
node -e "console.log('1:' + require('crypto').randomBytes(32).toString('base64'))"
```

> ⚠️ If you point your local app at the **live** Supabase project instead of a local one, you must use the **same** `DOCUMENT_ENCRYPTION_KEYS` value as Railway, or saved travel document numbers can't be decrypted. Keep a copy in a password manager. See [[Security and Privacy]].

`.env*` files are git-ignored. Never commit keys.

## 4. Run the app

```bash
npm run dev:all     # Express API on :3001 (restarts on save) + Vite on :3000
```

Open http://localhost:3000. In dev, `src/utils/api.js` sends API calls straight to http://localhost:3001 (allowed by `CORS_ORIGINS`); in production they go to the same origin. `/preview/generating` (dev only) shows the generating screen without starting a job.

Other scripts:

| Command | What it does |
|---|---|
| `npm run dev` | Frontend only (Vite, :3000) |
| `npm run server` | API only (`node --watch --env-file=.env server/index.js`, :3001) |
| `npm test` / `npm run test:watch` | Vitest unit and component tests |
| `npm run lint` | ESLint (errors fail CI, warnings don't) |
| `npm run build` | Production build into `dist/` |
| `npm start` | Run the server as in production (serves `dist/` + API) |

## 5. Generate your first trip

1. Sign up at http://localhost:3000 (confirm the email in Mailpit if asked).
2. Click **New trip** and answer the chat questionnaire.
3. The trip is saved as *pending*, and generation runs in the background (usually under a couple of minutes). Watch the server logs in the `dev:all` terminal.

Each account can generate **4 itineraries per rolling 24 hours**. Set `DAILY_GENERATION_LIMIT` locally if you're testing a lot, or use `VITE_USE_MOCK_DATA=true` for pure UI work so you don't spend Anthropic credits.

## Docker alternative

`docker-compose.yml` has two services:

- `app-dev`: Vite on :3000 + API on :3001 with source mounted for hot reload (reads `.env.development`)
- `app-prod`: the production image on :3002 (reads `.env.production`)

```bash
docker compose up app-dev
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| "…isn't set up on the server (SUPABASE_SERVICE_ROLE_KEY missing)" | Add the service role key to `.env` and restart the server |
| "Generation limits aren't set up…" | Local DB is missing migrations: `npx supabase db reset` |
| Trip stuck on *pending* | Check server logs; jobs time out after 10 min and are retried once by the sweeper |
| No events on a trip | `TICKETMASTER_API_KEY` not set |
| 429 errors | You hit a rate limit (see [Backend and API → Rate limits](Backend-and-API#rate-limits)) |
| CORS errors | Frontend isn't on an origin listed in `CORS_ORIGINS` |
