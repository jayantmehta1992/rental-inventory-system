# Phase 9 / feature/p9-tests-a11y

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Harden quality, accessibility and performance.

## Do
1. Review test coverage: database tests for constraints, RLS, RPCs, deduction math, late fee, idempotency. Fill gaps.
2. Add a Playwright smoke test for login, booking and return against the dev or local database.
3. Accessibility: axe checks on key screens, keyboard navigation, labels, contrast, and a pass at 360 px width.
4. Warn when the device clock differs from the server date by more than a day on sync.
5. Load a seed of 10,000 items and 50,000 bookings and check key queries with EXPLAIN. Add indexes if needed.
6. Update README and docs so a new person can set up and understand the project.

## Do not
No new features.

## Rules that matter here
Fix defects found, but keep changes small and tested.

## Done when
- [ ] All tests pass in CI
- [ ] No serious axe violations on key screens
- [ ] Key queries stay fast on the large seed

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
