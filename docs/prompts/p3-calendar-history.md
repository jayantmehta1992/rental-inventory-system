# Phase 3 / feature/p3-calendar-history

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
See bookings over time, and filter the catalogue by date availability.

## Do
1. Item detail: a booking history tab (past and future) and a month calendar for the item. Each entry links to its booking.
2. A branch timeline view: items as rows, days as columns, bars from blocked_range, with a date range selector and category filter. Fetch only the visible window.
3. RPC item_availability_summary returning, per item, the next booking date and the free-from date. Show both on item cards.
4. Add inventory filters: available on date X, available between X and Y, and booked on date X. Reuse the search_items filters pattern and keep them in the URL query.

## Do not
No payments, pickup, return or cancellation.

## Rules that matter here
Queries are bounded by a date window. Free-from means the first date the item can start a new booking, matching the blocked_range rule.

## Done when
- [ ] Booked 4 to 6 Dec shows free from 7 Dec
- [ ] Available on date X and between X and Y filters match the database availability
- [ ] The timeline is usable at phone width (scrolls inside its own container)
- [ ] Past and future bookings both appear in item history

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
