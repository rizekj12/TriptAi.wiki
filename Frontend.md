# Frontend (`src/`)

A Vite + React 18 single-page app, mobile first, installable as a PWA.

## Routes (`src/App.jsx`)

| Route | Page | Auth |
|---|---|---|
| `/` | `DashboardPage`: next trip, upcoming/past trips, sidebar | Signed in |
| `/new`, `/drafts/:draftId` | `NewTripPage` → `TripQuestionnaire` (chat questionnaire) | Signed in |
| `/trip/:tripId` | `TripPage`: picks `GeneratingScreen` / failed screen / `TripView` by status. `?day=3`, `?section=food` deep-link | Signed in (owner or approved member) |
| `/calendar?month=YYYY-MM` | `CalendarPage` | Signed in |
| `/notifications` | `NotificationsPage` | Signed in |
| `/profile?tab=about\|safety\|documents\|travelers` | `ProfilePage` | Signed in |
| `/join/:token` | `JoinPage`: accept an invite | Public |
| `/guest/:token` | `GuestTripPage`: guest's view-only trip | Public |
| `/preview/generating` | `GeneratingScreen` preview | Dev only |

Everything except `/join` and `/guest` is wrapped in `AuthGate`, which shows `AuthScreen` until the user signs in. The full runtime component tree is in the [README](https://github.com/rizekj12/TriptAi/blob/main/README.md#component-tree).

## Folder guide

| Folder | Contents |
|---|---|
| `pages/` | One component per route |
| `components/trip-generator/` | The questionnaire: `TripQuestionnaire`, the chat script `chatQuestions.jsx`, answer controls `ChatAnswers.jsx`, `DestinationPicker`, `HotelSearchModal`, `ReviewStep` |
| `components/trip/` | Itinerary view: `TripHeader`, `DayStrip`, `DayDetails`, `DayPager`, `EditDay` (organizer/editor tools), `DaySuggestions`, `VoteButton`, `PlaceSearch` |
| `components/crew/` | Travel Crew: avatars, `InviteModal`, `CrewPanel` |
| `components/reservations/` | Organizer `ReservationsPanel`, partner `MyReservationsPanel` |
| `components/photos/` | Shared trip album |
| `components/profile/` | Profile sections (about, safety, documents, saved travelers) |
| `components/dashboard/`, `notifications/`, `auth/` | As named |
| Top-level components | `DayMap` (Leaflet), `EventsPanel`, `FoodSpotsPanel`, `Modal`, `AppHeader`, `BottomTabBar`, loading screens |
| `hooks/` | TanStack Query hooks: `useTrips`, `useCrew`, `useCollab`, `useMyReservations`, `useNotifications`, `useProfile`, `useTripPhotos` |
| `utils/` | `api.js` (Express client), `supabase.js` (Supabase client), `trips.js` (reads/writes incl. revision-checked `patchTrip`), `aiService.js`, `theme.js`, helpers |
| `context/AuthContext.jsx` | One Supabase auth subscription, exposed as `useAuth()` |
| `data/` | Countries & cities (213 destinations with nicknames), destination images, mock data |

## Data fetching

- **TanStack Query** for all server data. Hooks in `src/hooks/` own the query keys.
- **Two backends:** `src/utils/supabase.js` for things RLS lets the user do directly (own trips, profile, notifications); `src/utils/api.js` (`apiJson` / `apiRequest`) for the Express API. Pass `{ auth: true }` to send the user's Supabase token.
- In dev, API calls go to `http://localhost:3001`; in production, same origin.
- A pending trip updates through **Supabase Realtime** for the owner (15 s poll fallback) and a 5 s poll of the shared view for partners.
- Notifications are polled every minute.
- `VITE_USE_MOCK_DATA=true` makes `aiService.js` return sample data instead of calling the API.

## The questionnaire

Since the TriptAi rebrand the questionnaire is a **chat**: `chatQuestions.jsx` is a script of questions asked one at a time. Each question has a `key`, a `group` (used by the review step's Edit buttons), the assistant's message, a `render(ctx)` for its answer controls, and an optional `when` condition. Groups: Where & when → Flights → Where you'll stay → Who's going & budget → Pace & style → Interests & food → Getting around & extras → Review.

The questions are prescripted today (an AI-driven, adaptive version is being considered). The detailed optional questions and their allowed values live in **`shared/tripPreferences.js`**, so the server can validate them (`normalizePreferences`) and turn them into prompt lines. To add a question:

1. Add its options and normalization to `shared/tripPreferences.js` (and a test).
2. Add the question to `chatQuestions.jsx`.
3. Make sure `preferenceLines()` describes it to Claude.

## Styling

- **Tailwind 3**, configured in `tailwind.config.js`. Palette: pale aqua sky `#cdeae8` (page background), slate `#44605e` (primary), dark teal `#2b4142` (text), gold `#ff9f16` (accent), cream `#fbedb6`. Older token names (`brand`, `ink`, `aqua`, `coral`, `mango`, ...) are kept and remapped, so use the existing tokens rather than raw hex.
- Fonts: **Nunito** for the site; **Hobo Std** (Adobe Fonts) for the logo wordmark.
- Shared card/header classes in `src/utils/theme.js`.
- Animations with Framer Motion; icons from lucide-react; maps with Leaflet on OpenStreetMap tiles.

## Tests

Component tests live in `__tests__/` folders next to components and opt into jsdom with a `// @vitest-environment jsdom` comment at the top of the file. See [Development Workflow → Testing](Development-Workflow#testing).
