# Phase 4 / feature/p4-return-inspection

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Return a dress, inspect it, apply deductions and the late fee, and settle the security.

## Do
1. Migration: return_settlements(booking_id, security_held, damage_total, missing_total, late_fee, deductions_total, refund_amount, balance_due, status pending_approval|settled, approved_by, approved_at, notes) with standard columns and RLS.
2. RPC process_return(booking_id, actual_return_date, per item: pieces_returned, condition ok|minor_stain|needs_repair|damaged, damage_charge, missing_charge, notes). actual_return_date defaults to today; a past date needs manager or admin.
3. Late fee = max(0, actual_return_date minus expected_return_date) in days times the booking's late_fee_rate_snapshot. It applies only if the snapshot is above 0. It is recorded as a late_fee entry. Waiving or editing it is admin-only and arrives in Phase 5; do not add a staff path.
4. Deductions total = damage + missing pieces + late fee, each with a reason. refund_amount = max(0, security_held minus deductions_total). If deductions exceed the security, balance_due = deductions_total minus security_held, and it is shown prominently.
5. If deductions_total is above the deduction_approval_threshold setting (when the threshold is above 0), the settlement is pending_approval and only manager or admin can approve it with approve_settlement(booking_id). Nothing is refunded until approved.
6. On settlement: write damage_deduction, late_fee and security_refund ledger entries, set the booking status to returned, set actual_return_date, and shrink the blocked_range for an early return so the item is free earlier.
7. Items marked needs_repair or damaged move to in_repair; log item_events. A booking can become returned only when every piece is accounted for (returned, or charged as missing) and the settlement is done.
8. UI: a Return screen with the inspection form, a live preview of deductions, late fee, refund and balance due, plus the approval flow.

## Do not
No cancellation, no admin late-fee waiver, no receipts.

## Rules that matter here
All money math is done in the database. The UI only previews it. The ledger stays append-only.

## Done when
- [ ] Security 5000, damage 1200, late 2 days at 300 gives deductions 1800 and refund 3200 (tested)
- [ ] Deductions above the security produce a balance due and refund 0
- [ ] Above-threshold deductions wait for manager approval
- [ ] An early return frees the item sooner
- [ ] Returning a booking with unaccounted pieces fails
- [ ] A damaged item becomes in_repair and is not bookable

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
