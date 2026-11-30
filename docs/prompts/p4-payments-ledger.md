# Phase 4 / feature/p4-payments-ledger

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
An append-only money ledger per booking, with clear totals.

## Do
1. Migration: payments(booking_id, type advance|rent|security_in|security_refund|damage_deduction|late_fee|refund|advance_release, amount numeric(10,2) greater than 0, mode cash|upi|card|other, reason, received_by, paid_at, client_id unique). Triggers block every UPDATE and DELETE.
2. RPC record_payment(client_id, booking_id, type, amount, mode, reason) that is idempotent. Rules: refund and security_refund can never exceed what was received for that purpose; reason is mandatory for refunds and deductions. Recording an advance sets bookings.advance_status to held.
3. RPC or view booking_financials(booking_id) returning total due (rent minus discount), paid, security held (security_in minus security_refund and deductions), and balance.
4. UI on the booking detail: the ledger table, a form to record an advance or rent payment, and a summary panel with total, paid, security held and balance. Staff can record payments.
5. Corrections are made with a new reversing entry (a refund with a reason), never by editing.

## Do not
No pickup, return, deduction logic or late fee yet. No receipts.

## Rules that matter here
The ledger is append-only. Each entry stores who received it and when.

## Done when
- [ ] Updating or deleting a payment fails (tested)
- [ ] Retrying record_payment with the same client_id adds nothing
- [ ] A refund above the amount received is rejected
- [ ] Totals and balance are correct for mixed payments

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
