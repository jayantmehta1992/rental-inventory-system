# Phase 6 / feature/p6-reminders

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
A Returns screen with one-tap WhatsApp reminders.

## Do
1. Migration: reminders_log(booking_id, sent_by, sent_at, kind). Add the reminder_template setting editing to the admin Settings screen (admin only) with placeholders {customer_name}, {items}, {due_date}, {branch_name}, {balance}, and a live preview.
2. RPC returns_due(scope today|overdue|tomorrow) returning customer name and phone, items, due date, days late, balance, and the count and time of the last reminder.
3. UI: a Returns screen with tabs Due today, Overdue and Tomorrow. Each row has a Send reminder button that logs first and then opens WhatsApp with the template filled in. Rows show how many times a reminder was sent and when.

## Do not
No dashboard, no automatic sending, no SMS.

## Rules that matter here
WhatsApp is opened by link. The user presses send in WhatsApp. Never store message bodies.

## Done when
- [ ] The three tabs list the right bookings
- [ ] The button opens WhatsApp with the correct number and message
- [ ] Each click is logged and the count appears on the row
- [ ] Only admin can edit the template (tested)

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
