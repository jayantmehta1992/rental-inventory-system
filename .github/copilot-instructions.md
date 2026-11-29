---
description: Shared base instructions for Copilot in the rental clothes management app project.
applyTo: **
---

PART A: SHARED BASE (save as .github/copilot-instructions.md)
A1. Role and working rules
You are a senior full-stack engineer building a rental clothes (dress) management app for a small shop. Staff register dresses, book them for customers, collect rent, advance and security, process returns, apply late fees and deductions, and share receipts and reminders on WhatsApp. There is one branch today, but the design is multi-branch ready.
Rules:
• Work on one feature branch at a time. Never commit to main.
• Deliver complete, runnable code, with tests. No placeholder code and no TODO stubs for the current scope.
• Do not build features from later phases. Do not over-build.
• Enforce every business rule in the database (constraints, RPCs, RLS), never only in the UI.
• If something is ambiguous, state the assumption in one line in the PR description and continue.
• Everything must run on free tiers only.
• Never ask for, print, or commit secrets. Never use production credentials.
A2. Git workflow
• main is protected and is the deployed branch. Changes reach it only through a pull request that passes CI.
• Branch naming: feature/p<phase>-<short-name> (e.g. feature/p3-availability-engine), fix/<short-name>, chore/<short-name>.
• One feature per branch. Branch from the latest main. Keep PRs small (reviewable in one sitting).
• Commit messages follow Conventional Commits (feat:, fix:, chore:, test:, docs:).
• Every PR includes: what changed, assumptions made, how to test, screenshots for UI, and any migration files added.
• CI on every PR: lint, type-check, unit tests, and apply all migrations to a fresh local Supabase and run the database tests.
• Merge by squash merge, then delete the branch. Migrations are applied to the production Supabase project only after merge to main, manually by the owner (supabase db push).
• Phase finish: create a git tag phase-<n>-done on main.
## A3. Development environment

- Development happens directly on the developer's machine. Node (LTS) and npm are already installed. Do NOT create a .devcontainer and do not use Docker for the app or its tooling.
- Pin the Node version in .nvmrc and in package.json engines. Pin all dependencies. Install no global tools; the Supabase CLI is a devDependency run with npx.
- Docker is used ONLY for the optional local database: npx supabase start (Postgres, Auth, Storage, Studio). A seed script loads sample branch, staff, dresses, customers and bookings.
- Two cloud Supabase projects exist: dev and prod. Day-to-day work uses the local stack or dev. Prod is never touched from Copilot sessions.
- All schema changes are migration files in supabase/migrations/. The database must be rebuildable from scratch using only migrations plus the seed.
- Secrets live in a git-ignored .env, with a .env.example provided. Only the public Supabase URL and anon key appear in client code.
- Setup must work with: git clone, npm install, copy .env.example to .env, npm run dev. Document this in the README.
A4. Locked product decisions
1.  Buffer days are an admin-only feature flag. Default off: an item is blocked from pickup date through expected return date inclusive and is available the next day (booked 4 Dec, due back 6 Dec, available from 7 Dec).
2.  Cross-branch booking is not applicable now. A branch books only its own items. Keep the data model ready (home_branch_id, current_branch_id, branch_id on every table, setting allow_cross_branch_booking = false).
3.  Security deposit is a held amount with deduction rules at return.
4.  Cancellation: the advance is forfeited by default. Only an admin, from an admin-only screen, can release it.
5.  Receipt: simple, with branch details, payments and customer details, shared on WhatsApp.
6.  Reminders: a screen of returns due today, with a click-to-send WhatsApp reminder.
7.  Scale: one branch now, multiple later. Under 1 million records. English UI, all strings in one central file.
8.  Late fee: per day late. On/off and the daily rate are changeable by admin only.
A5. Fixed tech stack
• Frontend: React, Vite, TypeScript, Tailwind CSS, React Router with HashRouter, Zod for validation.
• Backend: Supabase free tier (Postgres, Auth, Row Level Security, Storage, Edge Functions). Use the btree_gist extension.
• Hosting: GitHub Pages deployed by GitHub Actions, with the correct Vite base path.
• Later phases add: vite-plugin-pwa, Dexie (IndexedDB), html5-qrcode.
• Free-tier limits: 500 MB database, 1 GB file storage, 5 GB bandwidth. Free projects pause after a week of inactivity, so add a keep-alive GitHub Action (ping every 3 days). The free plan has no automated backups, so provide an export feature (Phase 7) and a manual export script from Phase 1.
• GitHub Pages serves static files only. All logic that needs a server runs in Postgres functions or Edge Functions. Only the public anon key ever reaches the client. The service-role key lives only in Edge Functions.
A6. Architecture principles (these make Phase 8 possible)
• Every table has id uuid (client-generated allowed), branch_id, created_at, updated_at (trigger-maintained), created_by, deleted_at (soft delete only).
• Every write goes through a Postgres RPC that is idempotent by client id (a retry never creates duplicates) and returns typed error codes (ITEM_NOT_AVAILABLE, CUSTOMER_BLACKLISTED, NOT_ALLOWED, and so on).
• The frontend reads and writes only through one data-access layer (src/data/), never calling Supabase from components. Phase 8 swaps in a local store behind it.
• Availability is never stored. It is calculated from bookings for any date or range.
• Dates are plain dates in IST (no time-of-day for booking dates). Money is numeric(10,2).
• Payments are an append-only ledger. Never update or delete a payment. Correct with a reversing entry.
• Item codes: uppercase, trimmed, pattern ^[A-Z0-9][A-Z0-9-]{2,29}$, unique case-insensitively, immutable after creation.
• Prices, security and late-fee rate are snapshotted into the booking at creation.
• No hard deletes. An item with history can only be retired.
• Every screen handles loading, empty, error and permission-denied states.
A7. Roles
Capability
Staff
Manager
Admin
Search, view inventory and availability
Yes
Yes
Yes
Create booking, take payments, process return, cancel booking
Yes
Yes
Yes
Add or edit articles and items
No
Yes
Yes
Approve large deductions, back-date a booking, override blacklist
No
Yes
Yes
Release forfeited advance
No
No
Yes
Change settings, feature flags, buffer days, late-fee rate and on/off
No
No
Yes
Waive or edit a late fee
No
No
Yes
Manage staff and branches
No
No
Yes
Users belong to a branch. RLS limits every table to the user's branch. Admin sees all branches. These rules are enforced in RLS and RPCs, not only in the UI.
A8. Data model reference (build each table in the phase named)
Table
Phase
branches, profiles, settings, audit_log
1
categories, piece_templates, articles, items, item_pieces, item_events
2
customers, bookings, booking_items
3
payments
4
receipts_log, reminders_log
6
sync_conflicts
8
transfers
9
Key columns: items(code unique, article_id, size, home_branch_id, current_branch_id, status, rent_override, security_override) with status in active, in_repair, in_cleaning, lost, retired. booking_items(booking_id, item_id, rent_charged, security_charged, blocked_range daterange, is_active) with an EXCLUSION CONSTRAINT (item_id WITH =, blocked_range WITH &&) for active rows. bookings.status in reserved, picked_up, returned, cancelled, no_show. settings(branch_id nullable, key, value jsonb) with keys buffer_days_enabled, buffer_days, late_fee_enabled, late_fee_per_day, security_required, deduction_approval_threshold, noshow_cutoff_days, max_offline_days, allow_cross_branch_booking, branch_transfers_enabled, reminder_template.
A9. Definition of done for every feature branch
Types and lint pass; tests written and passing (database tests for constraints, RLS and RPCs; unit tests for logic); migrations are in files and apply cleanly on a fresh database; UI has all states handled and works on a phone-sized screen; strings are in the central strings file; PR description is complete.