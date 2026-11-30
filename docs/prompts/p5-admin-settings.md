# Phase 5 / feature/p5-admin-settings

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
The admin controls the business rules from a screen.

## Do
1. Admin-only Settings screen (route guard plus RLS) for: buffer_days_enabled and buffer_days, late_fee_enabled and late_fee_per_day, deduction_approval_threshold, noshow_cutoff_days, security_required.
2. RPC update_setting(key, value, reason) that validates the key and value type and range, writes the audit_log with old and new values, and rejects non-admin callers.
3. A confirmation step that says changes apply only to new bookings. Existing bookings keep their snapshots.
4. Show the current value, who last changed it and when.

## Do not
No staff management, no advance release, no reminder template (Phase 6).

## Rules that matter here
Only admin can write settings, enforced in the RPC and RLS and not only hidden in the UI.

## Done when
- [ ] Manager and staff calling update_setting directly are rejected (tested)
- [ ] Every change appears in audit_log with old and new value
- [ ] Invalid values are rejected
- [ ] A new booking after a late-fee change uses the new rate; an old booking keeps its snapshot

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
