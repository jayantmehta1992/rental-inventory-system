# Phase 9 / feature/p9-transfers

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Move dresses between branches, behind a flag.

## Do
1. Migration: transfers(item_id, from_branch, to_branch, status requested|in_transit|received|cancelled, requested_by, dispatched_by, received_by, dispatch_date, receive_date, notes).
2. RPCs: request_transfer, dispatch_transfer, receive_transfer, cancel_transfer. Rules: no transfer if the item has an active or upcoming booking in the transit window, or if it is out with a customer. While in transit the item cannot be booked. Receiving sets current_branch_id. Cancelling restores the original state.
3. UI hidden unless branch_transfers_enabled is true and more than one branch exists. Alert for transfers not received after N days.

## Do not
No cross-branch booking.

## Rules that matter here
Every step writes item_events.

## Done when
- [ ] A booked item cannot be transferred in the booked window (tested)
- [ ] An in-transit item cannot be booked
- [ ] Receive updates the item's branch

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
