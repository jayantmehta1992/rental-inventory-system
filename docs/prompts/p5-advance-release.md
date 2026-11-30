# Phase 5 / feature/p5-advance-release

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Only an admin can release a forfeited advance.

## Do
1. RPC release_advance(booking_id, reason): admin only. The booking must be cancelled or no_show with advance_status forfeited. It writes an advance_release ledger entry for the forfeited amount, sets advance_status to released, and writes an audit entry.
2. UI: an admin-only screen listing bookings with forfeited advances (customer, booking number, amount, date), with a Release action that requires a reason.
3. Staff and manager screens must show the advance as forfeited with no release control.

## Do not
No settings changes, no staff management, no receipts.

## Rules that matter here
Enforced in the RPC. A released advance cannot be released twice.

## Done when
- [ ] Manager and staff cannot release an advance by calling the RPC (tested)
- [ ] Releasing twice fails
- [ ] The ledger shows the release with the reason and the admin's name

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
