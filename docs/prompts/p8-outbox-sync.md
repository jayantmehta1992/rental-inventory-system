# Phase 8 / feature/p8-outbox-sync

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Writes work offline and sync later without duplicates.

## Do
1. An outbox table in Dexie: id, rpc name, payload, client_id, status, attempts, last_error, created_at. Every write in the data layer enqueues an operation and applies an optimistic local change.
2. A sync engine triggered by app open, the online event, a manual Sync now button and a timer while the app is open. Do not rely on Background Sync. Process operations in order, with retry and backoff for network errors, and classify business errors as permanent.
3. A sync status badge always visible: Synced, Syncing, Offline (N pending), Conflict.
4. Idempotency: replaying an operation must never duplicate data. Provide tests with fake timers and a mocked network.

## Do not
No conflict resolution UI yet.

## Rules that matter here
Client ids make retries safe. Admin-only actions are not queued.

## Done when
- [ ] Creating a booking offline and going online syncs exactly once
- [ ] The badge reflects real state
- [ ] Retrying after a dropped connection creates no duplicates

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
