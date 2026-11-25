# Database (Supabase)

Supabase provides **Auth** (email/password and Google), **Postgres** with row-level security (RLS), **Storage**, and **Realtime**. The whole schema (tables, indexes, RLS policies, triggers, buckets) lives in [`supabase/migrations`](https://github.com/rizekj12/TriptAi/tree/main/supabase/migrations) and is managed with the Supabase CLI (`npx supabase`).

## Tables

| Table | What it holds | Access |
|---|---|---|
| `trips` | One row per trip: `status` (`draft`/`pending`/`ready`/`failed`), `error`, `started_at`, `pdf_downloaded_at`, `revision`, `itinerary_data` | Owner only (RLS). Partners go through the server |
| `trip_food_spots` | Per trip and city: food spots with coordinates + hotel/homebase location | Owner only |
| `food_spot_cache` | First food-spot batch per country/city/dietary, reused 30 days | Server only |
| `generation_jobs` | Background jobs: heartbeat, status, `usage` (tokens + est. cost) | Server |
| `trip_generations` | Log used for the 4-per-day cap | Server |
| `trip_members` | Crew: `role` (`member`/`editor`/`guest`), `status` (`pending`/`approved`) | Members can read their own rows; everything else via server |
| `trip_invites` | Invite tokens, expiry, approval setting | Server only |
| `trip_votes` | One thumbs-up per person per stop/food spot | Server only |
| `trip_suggestions` | Suggested stops from the crew | Server only |
| `member_reservations` | Partners'/guests' own flights & hotels (deleted when they leave) | Server only |
| `trip_photos` | Album metadata (files in `trip-photos` bucket) | Server only |
| `notifications` | In-app notifications | Each user reads/marks their own |
| `profiles` | Phone, birthday, gender, bio, accessibility/dietary needs, emergency contact | Owner only |
| `travel_documents` | Documents with `number_encrypted` + last 4 chars, attachment metadata | **Server only** (browser can't query) |
| `saved_travelers` | People the user travels with; `linked_user_id` set by server | Owner (link column server-only) |

A user's name, photo and home country are on their Auth login (`user_metadata`).

### `trips.itinerary_data`

| Key | Contents |
|---|---|
| `days`, `spots` | The itinerary. A day's stops are `day.markers` (spot keys in order); `day.done` lists ticked-off keys |
| `events`, `_events_source`, `_events_checked_at` | Local events and where they came from |
| `_form_data` | Questionnaire answers, incl. `preferences` and `reservations` (flights, hotels, confirmation codes) |

`shared/tripRow.js` `toTrip()` turns a row into the app's shape (`trip.foodSpots`, `trip.homebases`).

## Storage buckets

| Bucket | Public? | Contents |
|---|---|---|
| `avatars` | Public read | `<user id>/avatar.jpg`; users write only their own folder |
| `trip-photos` | Private | Trip album; browser gets 1-hour signed URLs from the server |
| `travel-documents` | Private, **no policies** | Encrypted attachments; only the server can read |

## Migrations

| File | Change |
|---|---|
| `20261015200000_baseline.sql` | Live schema as of Oct 15 2026 (#30) |
| `20261015200100_drop_legacy_team_tables.sql` | Drops leftovers from the Japan-only version |
| `20261015200200_avatars_bucket.sql` | `avatars` bucket |
| `20261019120000_saved_traveler_accounts.sql` | `saved_travelers.linked_user_id` (#57) |
| `20261020120000_generation_job_usage.sql` | `generation_jobs.usage` (#47) |
| `20261103120000_food_spot_cache.sql` | `food_spot_cache` |
| `20261124120000_crew_collaboration.sql` | Editor role, `trip_votes`, `trip_suggestions` (#38) |

## Changing the schema

**Never edit an applied migration, and never change tables in the Supabase dashboard.**

```bash
npx supabase migration new add_something   # creates supabase/migrations/<timestamp>_add_something.sql
npx supabase db reset                      # rebuild local DB from all migrations to try it
npx supabase db push                       # apply new migrations to the live project
```

- `db push` needs a one-time link per machine: `npx supabase login`, then `npx supabase link --project-ref djicichfonhfjgjduuxg`.
- **Push the migration before deploying** code that needs it.
- New tables: enable RLS. If only the server should touch it, enable RLS with **no policies** (the service role bypasses RLS).
- Start each migration with a comment explaining why and the issue number, like the existing ones.

Handy query, average generation cost this month:

```sql
select avg((usage->>'estimated_usd')::numeric) from generation_jobs
where usage is not null and started_at > date_trunc('month', now());
```
