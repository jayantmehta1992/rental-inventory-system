# Phase 4 / feature/p4-cancellation-changes

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Handle cancellations, no-shows, extensions, date changes, swaps and overdue alerts.

## Do
1. RPC cancel_booking(booking_id, reason): only for reserved bookings. Sets status cancelled and booking items inactive (freeing the dates). If an advance was paid, set advance_status forfeited. Security payments received are refunded with security_refund entries. A picked_up booking cannot be cancelled and returns NOT_ALLOWED.
2. RPC mark_no_show(booking_id) and a list of needs-action bookings: reserved bookings whose pickup_date plus the noshow_cutoff_days setting has passed.
3. RPC extend_booking(booking_id, new_expected_return_date): recomputes blocked_range and is rejected with ITEM_NOT_AVAILABLE and the conflicting booking if it clashes.
4. RPC change_dates(booking_id, new_pickup, new_return) for reserved bookings, and swap_item(booking_item_id, new_item_id) that rechecks availability and lets manager or admin adjust the price.
5. RPC at_risk_bookings(): for each overdue picked_up booking (today is past expected_return_date), the next booking of the same item that is at risk. Do not auto-extend ranges.
6. UI: actions on booking detail (cancel with reason, extend, change dates, swap), a Needs action list, and an Overdue and At risk list.

## Do not
No admin advance release (Phase 5), no receipts, no reminders.

## Rules that matter here
Cancelling a booking never deletes data. Every action writes an event or audit entry.

## Done when
- [ ] Cancel forfeits the advance and refunds security
- [ ] A picked-up booking cannot be cancelled
- [ ] Extension into the next booking is rejected
- [ ] Overdue items list the next booking at risk
- [ ] Cancelled bookings free their dates

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
