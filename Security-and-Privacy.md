# Security and Privacy

TriptAi stores travel documents, confirmation codes, emergency contacts and trip plans shared between people. These are the rules the code follows. Keep them when you change things.

## Secrets

- Secret keys (`ANTHROPIC_API_KEY`, `GEOAPIFY_API_KEY`, `TICKETMASTER_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `DOCUMENT_ENCRYPTION_KEYS`) exist **only on the server**. Never prefix them with `VITE_`, since anything `VITE_` ships to every browser.
- The Supabase **anon key** is public by design; RLS is what protects data.
- `.env*` files are git-ignored. Don't paste keys into issues, PRs or this wiki.

## Row-level security

- Every table has RLS on. Owner-only tables (`trips`, `trip_food_spots`, `profiles`, ...) are readable/writable only by their owner.
- Server-only tables (`travel_documents`, `member_reservations`, `trip_votes`, `trip_suggestions`, `food_spot_cache`, ...) have RLS **with no policies**: the browser can't touch them at all, and the server uses the service role.
- Because the service role bypasses RLS, **every server route that uses it must check the caller's access** (owner / approved member / role) before reading or writing.

## Shared trips never leak the organizer's private details

- Partners can't read `trips`. `GET /api/trips/:id/shared` (and the guest view) strip the organizer's reservations, confirmation codes and notes **on the server**, so they never reach a partner's browser. Editors get the same stripped view.
- Partners' and guests' own reservations are returned only to that person.
- Emergency contacts are visible to the organizer only if the member opts in, and only from 2 days before the trip until it ends.
- Saved-traveler status is computed only from trips you share, so emails can't be probed.
- Claude prompts include flight routes and times but **never confirmation codes**.

## Travel documents

- Numbers are encrypted with **AES-256-GCM** (`server/documentCrypto.js`) using `DOCUMENT_ENCRYPTION_KEYS`, a versioned list (`1:<base64>,2:<base64>`) to allow rotation. Supabase only ever sees ciphertext plus the last 4 characters.
- "Show" decrypts one number on request for its owner.
- Attachments (JPEG/PNG/PDF, ≤ 10 MB) are checked by their bytes, stripped of metadata such as GPS (`server/fileScrub.js`), encrypted and bound to the owner and document, then stored in the private `travel-documents` bucket.
- **Rotating keys:** add a new versioned key, deploy, then run `server/scripts/reencryptDocuments.js`.
- **Losing the key means saved numbers can't be read again.** Use the same value locally (when pointed at the live DB) and on Railway, and keep a copy in a password manager.

## Photos

Trip photos are metadata-stripped, stored in the private `trip-photos` bucket, and served through one-hour signed URLs.

## Abuse protection

Rate limits per account/IP, a daily generation cap, a tighter limit on join attempts, and Geoapify lookups only for signed-in users. See [Backend and API → Rate limits](Backend-and-API#rate-limits).

## Reporting a problem

If you find a security issue, tell Josh or Tylean directly instead of opening a public issue (the repo is public).
