# Architecture

TriptAi is a single-page React app plus one Node/Express server. In production the same server serves the built frontend **and** the `/api/*` routes on one port.

The browser talks to **Supabase directly** for sign-in and for reading/writing data the user owns (protected by row-level security). Anything that needs a **secret key** (Anthropic, Geoapify, Ticketmaster, the Supabase service role, document encryption) goes through the **Express server**.

```mermaid
flowchart LR
  B["Browser<br/>React SPA (PWA)"] <-->|"/api/* (Supabase JWT)"| S["Express API<br/>server/"]
  B <-->|"auth, own trips, profile, realtime"| DB[("Supabase<br/>Auth · Postgres · Storage")]
  S <-->|"as the user, or service role"| DB
  S <-->|"Messages API"| C["Anthropic<br/>claude-sonnet-5"]
  S <-->|"geocoding, hotels, static maps"| G["Geoapify"]
  S <-->|"events"| T["Ticketmaster"]
```

## Repository layout

```
.github/workflows/   CI: dev.yml (dev branch) and prod.yml (main)
docs/                Printable overview PDF
public/              Static files (_redirects, offline.html)
server/              Express API: one module per feature, tests next to each file
  scripts/           One-off maintenance scripts (re-encrypting documents)
  test/              Fake Supabase client and fixtures for server tests
shared/              Code used by BOTH browser and server (trip length, preferences, edits, roles)
src/                 React app
  components/        UI, grouped by feature (trip/, trip-generator/, crew/, profile/, ...)
  context/           AuthContext (single Supabase auth subscription)
  data/              Static data (countries & cities, destination images, mock data)
  hooks/             TanStack Query hooks (useTrips, useCrew, useCollab, ...)
  pages/             One component per route
  utils/             API client, Supabase client, trip helpers, theme
supabase/            config.toml + migrations/ (the whole DB schema)
Dockerfile           Multi-stage: build frontend → run Node server
docker-compose.yml   Local dev and prod-like containers
```

**Why `shared/`?** Rules that the browser shows and the server enforces (the 14-day trip limit, questionnaire preference shapes, itinerary edit functions, who can edit) live in one place so the two can never disagree. If you add a rule the server must enforce, put it in `shared/` and import it on both sides.

## How an itinerary is generated

```mermaid
sequenceDiagram
  participant B as Browser
  participant DB as Supabase
  participant S as Express
  participant C as Claude
  B->>DB: insert trip (status=pending, _form_data)
  B->>S: POST /api/generate-itinerary {tripId}
  S->>S: check owner, reserve daily slot, create generation_jobs row
  S-->>B: 202 (returns immediately)
  B->>B: navigate to /trip/:id (GeneratingScreen)
  par in background (10-min limit)
    S->>C: itinerary (structured JSON, streamed)
    S->>S: verifyStops with Geoapify
  and
    S->>C: 12 food spots per city (or reuse food_spot_cache)
  and
    S->>S: Ticketmaster search → Claude picks ≤ 8
  and
    S->>S: locate hotel / homebase per city
  end
  S->>DB: save trip_food_spots, merge itinerary (revision check), status=ready
  S->>DB: insert notification
  DB-->>B: Realtime change (or 15 s poll) → show itinerary
```

Key details:

- **Structured output.** `server/itinerary.js` sends Claude a JSON schema (days, stops, addresses, coordinates; cities restricted to the trip's own) and validates the reply with **zod**. Flight routes and times go into the prompt; confirmation codes never do.
- **Pin verification.** `server/verifyStops.js` geocodes each stop: a confident match more than 1 km away moves the pin; a stop that can't be found and is over 50 km from its city keeps its place in the plan but loses its pin. Hotel pins always come from the traveler's own hotel/address, never the model.
- **Events are real.** Claude can only pick from Ticketmaster listings, never invent events.
- **Optimistic concurrency.** Every `trips` update bumps `revision`. Writers (`server/tripData.js` `updateTrip`, `src/utils/trips.js` `patchTrip`) only write if the revision hasn't changed, otherwise re-read and retry. Itinerary edits (`shared/itineraryEdits.js`) refer to stops by key, not position, so they re-apply cleanly on retry.
- **Survives restarts.** `server/generationJobs.js` keeps a heartbeat every 30 s. A sweeper (on startup and every minute) retries a stale job once, then marks the trip *failed* and returns the user's daily slot. Trips left *pending* whose job never started fail after 15 minutes.
- **Cost tracking.** `server/usage.js` records token usage and estimated US$ per generation in `generation_jobs.usage`; on-demand calls are logged as "AI cost".

## Other Claude calls

| Feature | Module | Notes |
|---|---|---|
| Itinerary | `server/itinerary.js` | Main structured-output call |
| Regenerate one day | `server/regenerateDay.js` | Only that day is sent (plus other days' stop names to avoid repeats), with an optional traveler note |
| Food spots | `server/foodSpots.js` | Low effort for speed; first batch per country/city/dietary cached 30 days in `food_spot_cache` |
| Event picking | `server/events.js` | Picks and describes from real listings |

All use the model `claude-sonnet-5` (constant at the top of each module).

## Shared trips

Travel partners **cannot read `trips` directly** (RLS: owner only). They get trips through `GET /api/trips/:id/shared`, which checks they're an approved member and strips the organizer's reservations, confirmation codes and notes before anything reaches their browser. Guests (no account) use `/api/guest/:guestToken`. Organizers get Realtime updates for pending trips; partners poll the shared view every 5 s while it's generating. See [[Security and Privacy]].
