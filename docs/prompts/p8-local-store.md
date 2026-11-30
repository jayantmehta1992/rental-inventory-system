# Phase 8 / feature/p8-local-store

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Reads come from a local database that mirrors the server.

## Do
1. Add Dexie with a versioned schema mirroring the tables the app reads: items, articles, categories, pieces, customers, bookings, booking items, payments, settings, profiles. Exclude ID proof fields entirely.
2. Keep the data-access interface from Phase 1. Provide a local-first implementation and keep the remote one; a build flag chooses between them.
3. Initial hydration with a progress screen. Delta pull per table using an updated_at cursor, applying soft deletes.
4. Reimplement search and availability locally with the same behaviour as the RPCs, and add parity tests against shared fixtures.

## Do not
No offline writes (next branch).

## Rules that matter here
The UI code must not change. Only the data layer does. Schema versions must migrate safely.

## Done when
- [ ] All screens read from local data and work in airplane mode (read-only)
- [ ] Local search and availability match the server on the fixtures
- [ ] A delta pull brings only changed rows

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
