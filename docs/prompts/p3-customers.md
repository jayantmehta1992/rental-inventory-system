# Phase 3 / feature/p3-customers

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
A customer directory that avoids duplicates and supports a blacklist.

## Do
1. Migration: customers(name, phone, alt_phone, address, id_proof_type, id_proof_last4, notes, blacklisted, blacklist_reason). A trigger normalizes phone to 10 digits and a CHECK validates it as an Indian mobile number. Unique on (branch_id, phone) among non-deleted rows.
2. Store only the last 4 digits of any ID proof, never the full number.
3. RLS: branch users can read and write customers; changing blacklisted or blacklist_reason is allowed only for manager and admin.
4. RPCs: upsert_customer (idempotent), set_blacklist(customer_id, flag, reason), find_customers(query) by phone or name.
5. UI: customer list with search, add or edit form, customer detail (a placeholder section for booking history), and a blacklist toggle for manager and admin only.

## Do not
No bookings, no payments.

## Rules that matter here
Phone is the identity key. A repeat customer must be found by phone, not duplicated. Blacklist changes are audited.

## Done when
- [ ] A duplicate phone is rejected with a clear message pointing to the existing customer
- [ ] Invalid phone numbers are rejected by the database
- [ ] Staff cannot change the blacklist flag (tested)
- [ ] No full ID proof number is stored anywhere

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
