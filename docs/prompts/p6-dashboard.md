# Phase 6 / feature/p6-dashboard

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
A home dashboard for the day.

## Do
1. RPC dashboard_summary(date): pickups today, returns due today, overdue count, at-risk count, needs-action count, security held total, and today's collection (payments received today minus refunds).
2. Dashboard UI with tiles that link to the matching lists. Staff and manager see their own branch.
3. Loading, empty and error states for every tile.

## Do not
No charts or reports (Phase 7).

## Rules that matter here
Numbers come from RPCs. The UI does no money math.

## Done when
- [ ] Tile numbers match the underlying lists
- [ ] Each tile links to the right screen
- [ ] Collection equals the sum of the day's ledger entries

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
