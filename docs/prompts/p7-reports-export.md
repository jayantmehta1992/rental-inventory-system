# Phase 7 / feature/p7-reports-export

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Reports, Excel or CSV export and a full backup.

## Do
1. RPCs and screens for: revenue by date and by dress, most and least rented items, dead stock (no booking in the last N days, N selectable), security held, overdue, damage and deduction report, and staff-wise bookings. All with date range and branch filters.
2. Export every report list to CSV, and to Excel using one pinned, well-maintained library (justify the choice in the PR).
3. Admin Backup screen: export all tables to a ZIP of CSV files by paging through data. Store a last_backup_at setting and show a dashboard warning if no backup was taken in 30 days.

## Do not
No images, no QR, no import.

## Rules that matter here
Large exports are paged. Money columns export as numbers.

## Done when
- [ ] Report numbers match the ledger and bookings
- [ ] Every report exports to CSV and Excel
- [ ] A full backup downloads and opens correctly
- [ ] The 30 day warning appears when due

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
