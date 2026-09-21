# Kue Agent Notes

## Repo shape
- Two independent Node projects (no root workspace): `backend/` (Express + Prisma) and `frontend/` (Vue 3 + Vite). Run `npm install` in each.
- Backend entrypoints are `backend/src/index.js` (dotenv + listen) and `backend/src/app.js` (middleware + route mounts).

## Dev commands (verified)
- Backend: `cd backend && npm run dev`
- Frontend: `cd frontend && npm run dev` (Vite pinned to port `5173` in `frontend/vite.config.js`)
- Frontend production check: `cd frontend && npm run build`
- Prisma: `cd backend && npm run prisma:migrate`, `npm run prisma:generate`, `npm run prisma:seed`
- Health check while backend is running: `GET /health` on port `4000`

## Verification reality
- No automated test/lint/typecheck scripts are configured in either `package.json`; manual verification is expected.
- For most UI/API changes, the practical check is: frontend build succeeds + backend boots + target flow is exercised manually.

## Database and Prisma gotchas
- Source of truth schema: `backend/prisma/schema.prisma`.
- `backend/prisma/migrations/` is tracked. After pulling a branch that adds one, run `npm run prisma:migrate` (or `npx prisma migrate deploy`) before starting the backend.
- After schema edits, regenerate Prisma client (`npm run prisma:generate`) and run a local migration (`npm run prisma:migrate`) before validating API behavior.

## Backend guardrails
- Multi-tenant scoping is workspace-based: `requireAuth` sets `req.workspaceId`; routes are expected to scope queries by that value.
- Reuse access helpers in `backend/src/utils/access.js` (`findSessionForUser`, `findPlayerForUser`, etc.) instead of ad-hoc unscoped lookups.
- Authenticated API routes are mounted under `/api/*`; public unauthenticated endpoints are in `backend/src/routes/public.js` under `/api/public/*`.

## Frontend guardrails
- Add/adjust API calls in `frontend/src/api.js` first; pages consume that module rather than calling `fetch` directly.
- Router auth is a single guard in `frontend/src/router.js` using `localStorage.getItem("token")`; mark public pages with `meta.public`.
- Session/workspace context is persisted in local storage via `frontend/src/state/sessionStore.js` and `frontend/src/state/workspaceStore.js`; changes that affect context should update those stores, not page-local state only.

## Mobile/release scripts
- APK build wrapper: `cd frontend && npm run build:apk` (debug) or `cd frontend && npm run build:apk:release`; script runs Vite build -> `npx cap sync android` -> Gradle.
- Release APK requires keystore env vars (`KEYSTORE_PATH`, `KEYSTORE_PASS`, `KEY_ALIAS`, `KEY_PASS`) or a root `.env.release`.
- Version bump script `./scripts/bump-version.sh` updates `frontend/package.json`, `frontend/package-lock.json`, and `frontend/android/app/build.gradle` together.
