# Phase 3 / feature/p3-booking-wizard

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Staff can create a booking from start to finish with live availability.

## Do
1. Create a booking wizard with these steps. (1) Items: enter a code (typed for now), validate it through the data layer, show an item card, allow several items. (2) Dates: event date, pickup date, expected return date, with live availability for every chosen item and the conflicting booking shown when blocked. (3) Customer: find by phone, create inline, show a blocking warning for a blacklisted customer with a manager or admin override reason field. (4) Pricing: rent per item defaulting from the item, discount, notes, and a summary. (5) Confirm and call create_booking.
2. Handle every typed error with a friendly message from src/strings. Disable submit while saving so a double tap cannot double submit. Generate the client_id once per wizard session.
3. Back-dated pickup dates are selectable only for manager and admin.
4. A read-only booking detail page (items, dates, customer, who created it and when), and a simple booking list searchable by booking number or customer.
5. Show a note that advance and security collection arrive in a later phase.

## Do not
No payments, pickup, receipts, return or cancellation.

## Rules that matter here
The UI never decides availability. It asks the database and shows the answer. Each booking records created_by.

## Done when
- [ ] A multi-dress booking can be created
- [ ] A conflicting date shows the conflicting booking and blocks submission
- [ ] A blacklisted customer cannot be booked by staff
- [ ] A double tap on Save creates one booking
- [ ] Component tests cover the wizard happy path and the conflict path

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
