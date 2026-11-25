# TriptAi Wiki

**TriptAi** is an AI-powered travel planning web app. A signed-in user answers a chat-style questionnaire about their trip, and the server uses Claude to generate a day-by-day itinerary with a map of each day's stops, real local events (Ticketmaster), places to eat near their hotel, all their flight and hotel confirmation codes in one place, and an offline PDF. Travel partners can be invited to view, vote on, suggest and (as editors) change the plan.

> The repo was previously called **Trip-Planner**, and the npm package is still named `trip-planner`. Old issue links to `rizekj12/Trip-Planner` redirect here.

## Start here

| If you want to… | Read |
|---|---|
| Run the app on your machine | [[Getting Started]] |
| Understand how the pieces fit together | [[Architecture]] |
| Find your way around `src/` | [[Frontend]] |
| Find your way around `server/` and the API | [[Backend and API]] |
| Change the database | [[Database]] |
| Know what the app does today | [[Features]] |
| Open a PR, run tests, understand CI | [[Development Workflow]] |
| Ship to production | [[Deployment]] |
| Handle secrets, documents and shared trips safely | [[Security and Privacy]] |
| See what's next | [[Roadmap]] |

## Stack at a glance

- **Frontend:** React 18, Vite 5, React Router 6, TanStack Query 5, Tailwind CSS 3, Framer Motion, Leaflet, PWA (vite-plugin-pwa)
- **Backend:** Node 22 + Express 5 (one server for API and built frontend), Anthropic SDK (`claude-sonnet-5`), zod, pdfkit, pino
- **Data:** Supabase (Auth, Postgres with row-level security, Storage, Realtime)
- **External APIs:** Anthropic, Geoapify (geocoding, hotels, static maps), Ticketmaster Discovery (events)
- **Infra:** Docker, Railway (deploys), GitHub Actions (lint, tests, image builds)

## Team

- **Josh** ([@rizekj12](https://github.com/rizekj12)): co-founder, developer
- **Tylean** ([@Tylean-bit](https://github.com/Tylean-bit)): co-founder, developer

Work is tracked as GitHub Issues on a GitHub Projects scrum board with 2-week sprints. See [[Development Workflow]].

## Other docs

- [`README.md`](https://github.com/rizekj12/TriptAi/blob/main/README.md): the full feature list, component tree and server module table
- [`docs/Trip-Planner-Overview.pdf`](https://github.com/rizekj12/TriptAi/blob/main/docs/Trip-Planner-Overview.pdf): printable overview (from before the TriptAi rebrand)

*Wiki last updated Nov 25, 2026, from `main` at `a86e65f`.*
