# Phase 8 / feature/p8-conflicts

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Overlapping bookings from offline devices are resolved, never lost.

## Do
1. Migration: sync_conflicts(operation, payload, reason, device, created_at, resolved_by, resolved_at, resolution).
2. When a queued operation fails permanently (for example ITEM_NOT_AVAILABLE), move it to the Conflicts inbox and mark the local booking as conflict.
3. Conflicts inbox for manager and admin with options: reschedule (edit the dates and resubmit), swap the dress, or cancel. Show the conflicting booking.
4. Payments are append-only and never conflict. For other edits use last write wins by updated_at, with a visible notice.
5. While offline, a booking shows: Availability is based on data synced at [time]. Booking will be confirmed when online.
6. Test with two simulated devices booking the same item.

## Do not
No new business rules.

## Rules that matter here
Nothing is silently dropped. The database exclusion constraint remains the referee.

## Done when
- [ ] Two offline devices booking one item produce one booking and one conflict
- [ ] Each resolution option works and clears the conflict
- [ ] The offline warning appears

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
