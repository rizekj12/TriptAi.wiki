# Features

What TriptAi does today (`main`, Nov 2026), with pointers to the code. The [README](https://github.com/rizekj12/TriptAi/blob/main/README.md#what-it-does) has more UI detail.

## Planning a trip
- **Chat questionnaire** (`src/components/trip-generator/`): destination (type-to-search over 213 countries/territories with nicknames like "USA" or "Bali"), one or more cities with dates (**≤ 14 days** total), optional flights, where you're staying (hotel search, custom address, or none) with an optional confirmation code, then group, budget, pace, interests, food, transport and extras. Every detailed question has "No preference". Drafts are saved (`/drafts/:id`).
- **Background generation** with a progress screen; the user can leave and come back. Flight times keep arrival/departure days light. See [Architecture → How an itinerary is generated](Architecture#how-an-itinerary-is-generated).
- **4 generations per account per day.**

## Itinerary view (`/trip/:id`)
- Header with trip name, dates, crew avatars, **Invite**, **PDF**, and section tabs.
- Day strip (pinned, swipe to change day), interactive day map, numbered stops with Directions and Videos links (built in code, not by Claude), tips, tonight's hotel, previous/next day.
- Opens on **today's day** during a trip.
- **Editing** (organizer and editors, `EditDay.jsx`): reorder by drag or arrows, move to another day, remove with undo, add a stop from place search, **regenerate the day with AI** with an optional note. Each change saves immediately.
- Sections:
  - **Local Events**: real Ticketmaster listings; Claude picks ≤ 8 and writes a line each. Old trips with AI-invented events show a warning and can be refreshed.
  - **Food Spots**: top 12 per city with "Load 10 more", distance from the hotel, map, sort by "Closest to homebase". (A full redesign of this tab is being planned.)
  - **Photos**: shared album, tagged by day with captions.
  - **Reservations** (organizer) / **My reservations** (partners & guests): flights and hotels with tap-to-copy codes. Each person only sees their own.
  - **Travel Crew**: members, roles, approvals, emergency contacts (if shared, around trip dates).

## Travel Crew & collaboration
- Invite by link (copy, share sheet, email). Account holders join as **members**; others join one trip as **guests** with a name and email.
- Organizer approves each traveler by default. Max **10 travelers** besides the organizer. Invite links expire after 30 days or when the trip ends; guest links stop working 30 days after the trip.
- **Roles:** owner (everything), **editor** (changes the itinerary, answers suggestions; still never sees the organizer's reservations), **member** (views, votes, suggests), guest (view only).
- **Thumbs-up votes** on stops and food spots; **suggested stops** that the owner/editors accept (added as the day's last stop) or decline.

## Dashboard, calendar, notifications
- Dashboard: next-trip card (photo, countdown ring, *Before you go* checklist), upcoming trips with live badges, past trips grid, mini calendar, travel stats, trip ideas, first-trip welcome. Bottom tab bar on phones.
- Calendar (`/calendar?month=YYYY-MM`): month grid of trips, month strip, side list.
- Notifications: bell with unread count and inline Approve/Deny; full list at `/notifications`; checked every minute.

## Profile (`/profile`)
- About me, Safety & accessibility (needs feed into itinerary and food prompts; emergency contact sharing), **Travel documents** (encrypted numbers, expiry warnings, encrypted attachments), Saved travelers (invite to a trip).

## Other
- **Offline PDF** of reservations, daily maps and stops, events and food spots.
- **Accounts:** email/password, Google, password reset.
- **PWA:** installable, offline app shell and map tiles.
- **Branding:** TriptAi name, slate/gold palette, hand-drawn sign-in scene, Hobo Std logo.
