# Phase 4 / feature/p4-pickup

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Hand a reserved dress to the customer with security and a piece checklist.

## Do
1. RPC pickup_booking(booking_id, pieces_issued per booking item, security payments). Allowed only for status reserved. Staff can pick up on the pickup date only; manager and admin can pick up on other dates with a reason.
2. If the security_required setting is true, security_in payments must cover the sum of security_charged before the status changes, unless a manager or admin overrides with a reason.
3. On success: status becomes picked_up, pieces_issued is stored per booking item, and an item_events row is written for each item.
4. UI: a Pickup screen with the checklist of pieces issued, balance and security collection, and Confirm. A Today's pickups list on the bookings page.

## Do not
No return, deductions, cancellation or receipts.

## Rules that matter here
Everything is atomic: a failed pickup leaves no partial payment.

## Done when
- [ ] Pickup fails without the required security and succeeds with it
- [ ] Pickup on a non-pickup date needs a manager or admin and a reason
- [ ] Pieces issued are recorded per booking item
- [ ] Only reserved bookings can be picked up (tested)

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
