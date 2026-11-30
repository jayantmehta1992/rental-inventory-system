# Phase 7 / feature/p7-csv-import

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Import existing stock and customers from CSV safely.

## Do
1. Downloadable template CSVs for articles with items, and for customers.
2. An import screen with a dry run that validates every row (codes, sizes, prices, phones) and shows a row-by-row error report before anything is written.
3. Commit through bulk RPCs in chunks, idempotent by a client id per row. Duplicate codes or phones are reported and skipped, never overwritten. Maximum 2,000 rows per run.
4. Manager and admin only for stock; manager and admin for customers.

## Do not
No automatic updates of existing records.

## Rules that matter here
Nothing is partially written silently. The report states what was created and what was skipped and why.

## Done when
- [ ] A bad row appears in the dry run and blocks nothing else
- [ ] Re-running the same file creates no duplicates
- [ ] Imported items appear in search

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
