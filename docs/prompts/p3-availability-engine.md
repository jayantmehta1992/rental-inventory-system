# Phase 3 / feature/p3-availability-engine

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Double booking is impossible at the database level, and availability can be queried for any date or range.

## Do
1. Migration: bookings(booking_no, customer_id, status reserved|picked_up|returned|cancelled|no_show, event_date, pickup_date, expected_return_date, actual_return_date, rent_total, discount, late_fee_rate_snapshot, advance_status held|forfeited|released|applied, notes) and booking_items(booking_id, item_id, rent_charged, security_charged, blocked_range daterange, is_active, pieces_issued, pieces_returned, condition_on_return, damage_charge, missing_charge, notes).
2. Add an EXCLUSION CONSTRAINT on booking_items: EXCLUDE USING gist (item_id WITH =, blocked_range WITH &&) WHERE (is_active).
3. blocked_range is daterange(pickup_date, expected_return_date + buffer, '[]') where buffer is buffer_days from settings only when buffer_days_enabled is true, else 0. A trigger or the RPC must compute it, and no client can set it directly.
4. Booking numbers come from a per-branch sequence, for example B1-000123.
5. RPC create_booking(client_id, customer_id, event_date, pickup_date, expected_return_date, items[{item_id, rent, security}], discount, notes, override_reason) that is idempotent by client_id. Checks: items exist, are active and belong to the branch; return date is on or after pickup date; the customer is not blacklisted unless a manager or admin passes an override_reason; a pickup date in the past needs manager or admin. It snapshots rent, security and late_fee_rate_snapshot (the rate if late_fee_enabled, else 0) into the booking.
6. RPC get_availability(item_ids or filters, from_date, to_date) returning, per item, whether it is free and which bookings block it. Replace the Phase 2 hook item_has_future_bookings with a real implementation.
7. Typed errors: ITEM_NOT_AVAILABLE (include the conflicting booking id and dates), CUSTOMER_BLACKLISTED, NOT_ALLOWED, INVALID_DATES.
8. Database tests for everything in Done when.

## Do not
No UI in this branch except a minimal developer check if you need one. No payments, pickup, return, calendar or wizard.

## Rules that matter here
This is the most important branch of the project. Rules live in Postgres. Dates are plain dates. A cancelled or inactive booking item must free its range.

## Done when
- [ ] Booked 4 to 6 Dec makes the item unavailable on 4, 5 and 6 Dec and available from 7 Dec (buffer off)
- [ ] A second booking starting on 7 Dec succeeds, and one starting on 6 Dec is rejected
- [ ] With buffer_days_enabled and buffer_days=1, a booking starting on 7 Dec is rejected
- [ ] Two concurrent overlapping inserts cannot both succeed (tested)
- [ ] Retrying create_booking with the same client_id creates nothing new
- [ ] Setting is_active to false frees the range
- [ ] Staff cannot bypass the blacklist or back-date (tested)

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
