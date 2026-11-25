# Development Workflow

## Branches

| Branch | Purpose |
|---|---|
| `main` | Production. Pushes build and publish the Docker image; Railway deploys from it |
| `dev` | Integration branch. All feature work merges here first |
| `feature/<issue#>-<short-name>`, `fix/<name>`, `issue-<#>-<name>` | One branch per issue, from `dev` |

Flow: **branch from `dev` → PR into `dev` → when `dev` is stable, PR `dev` → `main`.**

```bash
git checkout dev && git pull
git checkout -b feature/123-short-name
# ...work, commit...
git push -u origin feature/123-short-name   # then open a PR into dev
```

## Issues & sprints

- All work is a **GitHub Issue**, tracked on the GitHub Projects scrum board in **2-week sprints**. Ownership is split between Josh and Tylean.
- Reference the issue in commits/PRs (`Fixes #37`). Code comments also cite issue numbers (`// ... (issue #38)`) so you can find the reasoning; keep doing that.
- Weekly check-in on **Friday evenings** until the v1 launch.

## Pull requests

- Keep PRs focused on one issue.
- CI must pass (lint + tests, and the Docker build on `dev`).
- Include a migration if you changed the schema, and push it before the deploy that needs it ([[Database]]).
- Update the README and this wiki if you add a feature, route, env var or table.

## CI (`.github/workflows/`)

| Workflow | Trigger | Jobs |
|---|---|---|
| `dev.yml` | Push / PR to `dev` | `npm ci` → lint → test → build the Docker `builder` image and smoke-test that the frontend responds |
| `prod.yml` | Push / PR to `main` | lint → test → `npm run build`; on push, build and push the image to `ghcr.io/rizekj12/triptai` |

CI secrets: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `ANTHROPIC_API_KEY`.

## Testing

- **Vitest** (`vitest.config.js`), run with `npm test` or `npm run test:watch`.
- Test files: `{src,server,shared}/**/*.test.{js,jsx}`. Server and shared tests sit next to the file; component tests in `__tests__/` folders.
- Default environment is Node. React component tests start with `// @vitest-environment jsdom` and use Testing Library.
- Server route tests use **supertest** and the fake Supabase client in `server/test/fakeSupabase.js`, with fixtures in `server/test/`. Tests never reach the real Supabase project or Claude.
- Add tests for new `shared/` logic and any new route, especially access checks.

## Lint & style

- `npm run lint` (ESLint 9 flat config, `eslint.config.js`, with React, hooks and refresh plugins). Errors fail CI; warnings don't.
- Function components and hooks; ES modules everywhere (`"type": "module"`).
- Comments explain **why**, in plain language, often with the issue number.

## Using Claude Code

If you use an AI coding assistant (Josh uses Claude Code in VS Code), review every change before committing and keep the same branch/PR flow.
