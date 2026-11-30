# Phase 6 / feature/p6-receipts

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Share a simple receipt with the customer on WhatsApp.

## Do
1. A pure utility normalizePhone (10-digit Indian number to 91XXXXXXXXXX) with unit tests for spaces, +91, 0 prefix and invalid input.
2. Migration: receipts_log(booking_id, kind booking|settlement, shared_by, shared_at, channel).
3. A receipt component showing: branch name, address, phone and receipt_footer; booking number; date; customer name and phone; items (code, article, size); pickup and return dates; rent, discount, payments received, security held, balance; staff name. Keep it simple and printable.
4. Generate the receipt as an image or PDF in the browser (pick one well-maintained library, pin it, justify it in the PR). Share with the Web Share API including the file where supported; otherwise open https://wa.me/<number>?text=<encoded summary>.
5. Buttons on the booking detail: Share booking receipt, and after return, Share settlement receipt (deductions, late fee, refund or balance due). Log each share.
6. Accept an isProvisional flag that watermarks PROVISIONAL (used in Phase 8).

## Do not
No reminders, no dashboard, no offline.

## Rules that matter here
The receipt shows only what is needed. It never shows ID proof details.

## Done when
- [ ] Receipt and settlement receipt render correctly with real data
- [ ] Sharing works on a phone, with the text fallback on desktop
- [ ] Phone normalization is tested
- [ ] Each share is logged with who and when

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
