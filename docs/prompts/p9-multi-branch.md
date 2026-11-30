# Phase 9 / feature/p9-multi-branch

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Make the second branch real.

## Do
1. Admin branch switcher, branch and staff creation per branch, and per-branch settings overrides (branch value if present, else global).
2. RLS tests with two branches proving staff and managers cannot see or change the other branch's data.
3. An optional read-only cross-branch lookup (this design and size exists at branch B) behind a new setting cross_branch_lookup_enabled.
4. Per-branch booking number sequences and a branch filter on reports and exports.

## Do not
No cross-branch booking (allow_cross_branch_booking stays false).

## Rules that matter here
Admin is the only role that sees all branches.

## Done when
- [ ] Two-branch RLS tests pass
- [ ] Settings override resolves correctly
- [ ] Booking numbers are unique per branch

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
