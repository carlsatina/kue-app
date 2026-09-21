# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Kue is a mobile-first queue and court management app for badminton / pickleball / tennis clubs. Vue 3 frontend, Express + Prisma backend. It manages player check-ins, court queues, match tracking, payments, and public share pages.

## Repo layout: this is a superproject

`backend/` and `frontend/` are **git submodules** with their own remotes (`kue-api`, `kue-frontend`). This shapes every commit:

- Commit inside the submodule first, then `git add backend frontend` in the parent to move the pointer.
- **Push submodules before the parent**, or the parent's pointers won't resolve for anyone else.
- `git status` in the parent shows only ` M backend` — it won't show which files changed. Check inside.
- There is no root `package.json`; run `npm install` in each submodule.

## Commands

```bash
# Backend (port 4000)
cd backend
npm run dev              # node --watch src/index.js
npm run prisma:migrate   # prisma migrate dev
npm run prisma:generate  # after any schema edit
npm run prisma:seed
curl localhost:4000/health

# Frontend (port 5173, pinned in vite.config.js)
cd frontend
npm run dev
npm run build            # the main automated check — see Verification
npm run build:apk        # debug APK; :release needs keystore env vars

# Version (web + Android together, from the repo root)
./scripts/bump-version.sh minor --dry-run
```

## Verification

**There is no test suite, linter, or typecheck.** Nothing in either `package.json` runs one. In practice that means:

- `cd frontend && npm run build` proves templates parse and imports resolve — nothing about whether a screen renders correctly. UI changes need a browser.
- Backend logic is best checked by booting the server and driving the real endpoints, or by importing a service in `node --input-type=module -e '...'` and running it against the dev database.
- When writing throwaway data to verify something, clean it up and confirm the cleanup.

Seeded accounts (`npm run prisma:seed`, idempotent):
- `admin@kue.local` / `password123` — small demo data, 8 players
- `scale@kue.local` / `password123` — 140 players, 3 groups (largest 100), a session with 80 players. For checking screens at real club size.

## Architecture

### Workspace is the top-level scope

Everything — sessions, courts, players, teams, groups — belongs to a `Workspace`, not directly to a user. A user has an `activeWorkspaceId` and may be a member of several.

- `requireAuth` resolves the active workspace and sets **`req.workspaceId`**. Every authenticated route is expected to scope its queries by it.
- Use the helpers in `backend/src/utils/access.js` (`findSessionForUser`, `findGroupForUser`, `findPlayerForUser`, …) rather than ad-hoc unscoped lookups. An unscoped `findUnique` is a cross-tenant leak.

### Backend (`backend/src/`)

- `app.js` — CORS, JSON, route mounts. All authenticated routes under `/api/*`; unauthenticated ones live **only** in `routes/public.js` under `/api/public/*`.
- `routes/` — one file per resource domain.
- `services/` — business logic kept out of the HTTP layer. Several are shared across routes in non-obvious ways:
  - `joinGate.js` — `admitPlayers()` runs the payment gate and join limits, in one transaction. Both staff bulk-add and public self-registration go through it, so they can't drift.
  - `matchStart.js` — `startMatchTx(client, …)` takes a Prisma client so callers can pass a transaction.
  - `queueEvents.js` — append-only lineup audit trail. Logging must never break the action it describes; failures are swallowed.
- `lib/prisma.js` — client singleton. Import from here.

### Database

Schema: `backend/prisma/schema.prisma`. `prisma/migrations/` **is tracked** — pull a branch that adds one and run `npm run prisma:migrate` before starting the backend.

Relationships worth knowing:
- `SessionPlayer` is a player's state *within* a session (status, gamesPlayed, lastPlayedAt, checkedInAt). A `Player` can be in many sessions.
- `Queue` → `QueueEntryPlayer`: an entry is one ready-made side (1 for singles, 2 for doubles). A match is two consecutive entries.
- `ShareLink` (player-scoped) and `SessionShareLink` (session-scoped) generate tokenised public URLs.

Some columns are dormant by design: `queueMode` / `pairingStrategy` / `lockedTeams` / `teamNo` belonged to a removed open-play mode. They were kept so existing rows aren't rewritten. Don't build on them.

### Frontend (`frontend/src/`)

- `api.js` — the single fetch client; every one of ~95 endpoints goes through it. Add new endpoints here before using them in a page.
- **Loading is automatic and global.** `api.js` counts in-flight GETs; `App.vue` renders `GameLoadingModal` above every route from that count, with a delay before showing and a debounce before hiding. Pages don't wire up spinners. Two escape hatches:
  - `withLoadingScope(fn)` — wrap a multi-step load so sequential requests read as one continuous state instead of flickering.
  - `{ showLoading: false }` — for silent background polls. Pages that use it should show their own freshness line (`utils/freshness.js`) so stale data isn't mistaken for live.
- `router.js` — one guard checking `localStorage.token`. Public pages are marked `meta: { public: true }`; `meta.hideHeader` drops the app chrome.
- `state/` — `sessionStore.js` and `workspaceStore.js` hold the selected session/workspace in `localStorage`. No Vuex or Pinia; anything affecting that context must update the store, not just page-local state.
- `pages/Dashboard.vue` picks between `DashboardDesktop.vue` and `DashboardMobile.vue`, which share `composables/useDashboard.js`. **A change to the court UI usually has to be made in both templates.**
- `pages/Players.vue` is by far the largest component (~3k lines) and holds the queue, the Auto Q selection logic, and the group picker.

### Auth

JWT in `localStorage` as `token`, sent as `Authorization: Bearer`. Email verification and password reset use short-lived tokens on the User model, delivered via Resend (`services/email.js`).

## Environment

`backend/.env`: `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `PORT`, `CORS_ORIGINS`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. Optional: `RESEND_API_KEY`, `RESEND_FROM`, `APP_BASE_URL`, R2 storage keys for payment proof uploads.

`frontend/.env`: `VITE_API_URL` (e.g. `http://localhost:4000/api`).

## Conventions

- Full-width page layouts. Use `.card` only for discrete items (a player card, a match card), never around a whole page section, and never card-in-card. Separate sections with dividers or whitespace.
- Mobile-first: 16px body, 14px secondary, 13px metadata; layouts must work at phone width.
