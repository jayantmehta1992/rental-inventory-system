# Phase 5 / feature/p5-audit-viewer

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
The admin can inspect what changed, and can waive or edit late fees.

## Do
1. Make sure triggers write audit_log for settings, payments, return_settlements, profiles (role and active changes), bookings status changes and advance releases. Add missing ones in a migration.
2. Admin-only Audit screen: filter by table, user, action and date range, paginated, with old and new values readable.
3. RPC waive_late_fee(booking_id, new_amount, reason): admin only, adjusts the return settlement and ledger with a reversing entry (never an edit), and recomputes refund or balance due.
4. UI: a waive or edit late fee control on the booking settlement view, visible to admin only.

## Do not
No new reports (Phase 7).

## Rules that matter here
Audit rows are insert-only. Reasons are mandatory.

## Done when
- [ ] Non-admin waive_late_fee calls are rejected (tested)
- [ ] Waiving updates refund or balance due correctly
- [ ] The audit screen filters and paginates

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
