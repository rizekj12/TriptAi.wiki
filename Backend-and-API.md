# Backend and API (`server/`)

One **Express 5** app (`server/index.js`) on Node 22. Locally it listens on **:3001**; on Railway it uses `PORT` and also serves the built frontend from `dist/`. It's the only place secret keys live.

## Conventions

- **One module per feature**, each exporting `register…Routes(app, deps)` that `index.js` calls. Tests sit next to each file (`crew.js` ↔ `crew.test.js`).
- **Auth:** the browser sends its Supabase access token as `Authorization: Bearer <jwt>`. `server/limits.js` `identify` resolves the user for every `/api` request.
- **Two Supabase clients:** *as the user* (anon key + their token, so RLS applies) for the owner's own data, and the *service role* (bypasses RLS) for cross-user features (Travel Crew, collaboration, documents, limits). Any route using the service role **must check the caller's access itself first** (see `access()` in `collaboration.js`).
- **Errors:** throw `UserFacingError` (`server/errors.js`) for messages safe to show travelers; everything else becomes a generic message via `publicMessage(err, fallback)` and the real error goes to the log.
- **Logging:** `import { logger } from "./logger.js"` (pino). Pass errors as `err`: `logger.error({ err, tripId }, "Generation failed")`. Pretty output locally, JSON in production.
- **Validation:** zod for Claude replies; `shared/` normalizers for anything from the browser. Never trust the browser.

## Modules

| Module | Responsibility |
|---|---|
| `index.js` | App setup, CORS, rate-limit wiring, trip/AI routes, `/health`, static `dist/` in production |
| `itinerary.js` | Itinerary prompt, structured-output call, zod validation, conversion to the stored shape |
| `generationJobs.js` | Background generation jobs: heartbeat, 10-min timeout, restart sweeper |
| `regenerateDay.js` | Re-plan one day with an optional note |
| `verifyStops.js` | Check/correct stop coordinates with Geoapify |
| `foodSpots.js`, `foodSpotCache.js` | Food spots per city, 30-day shared cache |
| `events.js` | Ticketmaster search + Claude picks |
| `geoapify.js` | Geocoding, hotel search, static maps (≤ 4 req/s, free tier) |
| `pdf.js` | Offline PDF (pdfkit) |
| `tripData.js` | Revision-checked trip writes; `trip_food_spots` read/write |
| `crew.js` | Invites, join/approve/deny/remove, shared and guest views, 10-traveler limit |
| `collaboration.js` | Editor role, votes, suggested stops, itinerary edits |
| `memberReservations.js` | Partners'/guests' own flights & hotels |
| `travelDocuments.js`, `documentCrypto.js`, `fileScrub.js` | Encrypted travel documents & attachments |
| `tripPhotos.js` | Shared trip photo album |
| `savedTravelers.js` | Saved-traveler status and linking |
| `notifications.js` | Creates in-app notifications |
| `travelerProfile.js` | Organizer's accessibility/dietary needs for prompts |
| `usage.js` | Token usage and cost estimates |
| `limits.js` | Caller identity, rate limits, daily generation cap |
| `scripts/reencryptDocuments.js` | Moves document numbers to the newest encryption key |

## Route reference

All routes are under `/api` unless noted. "Owner" = trip organizer; "editor"/"member" = approved Travel Crew roles.

### Health
| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Railway healthcheck (not under `/api`) |

### Trips & AI
| Method | Path | Who | Notes |
|---|---|---|---|
| POST | `/generate-itinerary` | Owner | `{ tripId }` → `202 { status: "pending" }`; work continues in background |
| POST | `/trips/:tripId/days/:dayKey/regenerate` | Owner, editor | New plan for one day, optional note (≤ 300 chars) |
| POST | `/trips/:tripId/events` | Owner | Find/refresh real events (reuses results checked in the last 10 min) |
| POST | `/food-spots` | Owner | `{ tripId, city, homebaseOnly? }`: load 10 more spots |
| POST | `/trip-pdf` | Signed in | Builds the offline PDF |
| GET | `/places/search` | Signed in | Places near a trip city, to add as a stop |
| GET | `/search-hotels` | Signed in | Geoapify hotel search |
| GET | `/validate-address` | Signed in | Geoapify address check |

### Travel Crew (`crew.js`)
| Method | Path | Notes |
|---|---|---|
| GET | `/trips/:tripId/crew` | Crew list |
| POST | `/trips/:tripId/invite` | Create/reset invite link, approval setting |
| GET | `/invites/:token` | Public: invite details |
| POST | `/invites/:token/join` | Public: join or ask to join (member or guest) |
| GET | `/guest/:guestToken` | Public: guest's view-only trip |
| GET | `/trips/:tripId/shared` | Partner's shared view (organizer's reservations stripped) |
| POST | `/trips/:tripId/crew/:memberId/approve` · `/deny` | Owner |
| DELETE | `/trips/:tripId/crew/:memberId` | Owner removes, or member leaves |

### Collaboration (`collaboration.js`)
| Method | Path | Who |
|---|---|---|
| POST | `/trips/:tripId/crew/:memberId/role` | Owner: `{ role: "editor" \| "member" }` |
| POST | `/trips/:tripId/itinerary/edits` | Owner, editor: `{ edit }` applied with `shared/itineraryEdits.js` |
| GET | `/trips/:tripId/collab` | Everyone on trip: `{ role, votes, suggestions }` |
| PUT | `/trips/:tripId/votes` | Everyone: `{ target: "stop"\|"food", key, up }` |
| POST | `/trips/:tripId/suggestions` | Everyone: `{ dayKey, place, note }` (max 20 pending per person) |
| POST | `/trips/:tripId/suggestions/:id/accept` · `/decline` | Owner, editor |
| DELETE | `/trips/:tripId/suggestions/:id` | Whoever suggested it |

### Reservations, photos, documents, saved travelers
| Method | Path | Notes |
|---|---|---|
| GET/POST/PUT/DELETE | `/trips/:tripId/my-reservations[/:id]` | Member's own reservations |
| GET/POST/PUT/DELETE | `/guest/:guestToken/reservations[/:id]` | Guest's own reservations |
| GET/POST/PATCH/DELETE | `/trips/:tripId/photos[/:id]` | Shared album (`DELETE /photos` clears the album) |
| GET/POST/PATCH/DELETE | `/guest/:guestToken/photos[/:id]` | Guest album access |
| GET/POST/PUT/DELETE | `/documents[/:id]` | Travel documents (masked numbers) |
| GET | `/documents/:id/number` | Decrypt one full number for its owner |
| PUT/GET/DELETE | `/documents/:id/attachment` | Encrypted photo/PDF attachment (≤ 10 MB) |
| GET | `/saved-travelers/status` | Which saved travelers share trips with you |
| POST | `/trips/:tripId/crew/:memberId/save` | Save a crew member as a saved traveler |

## Rate limits

From `server/limits.js`, counted per account when signed in, per IP otherwise:

| Limiter | Applies to | Limit |
|---|---|---|
| `api` | every `/api` route | 120 / minute |
| `ai` | generate, food spots, PDF, events, regenerate day | 20 / 15 minutes |
| `geo` | hotel search, address validation | 30 / minute |
| `public` | `/invites`, `/guest` | 30 / minute |
| `join` | `POST /invites/:token/join` | 10 / hour |
| Daily generations | `POST /generate-itinerary` | 4 per account per rolling 24 h (`trip_generations`); `DAILY_GENERATION_LIMIT` overrides locally only |

Other limits: trips are at most **14 days** (`shared/tripLength.js`), crews at most **10 travelers** besides the organizer.

## Adding a route

1. Put it in the feature's module (or a new `server/<feature>.js` with a `register…Routes` function, wired in `index.js`).
2. Resolve the caller and check their access to the trip before touching data, especially with the service role.
3. Add the right rate limiter if it calls Claude, Geoapify, or is public.
4. Write a `supertest` test (see `index.routes.test.js`, `server/test/fakeSupabase.js`).
5. Add it to this page.
