Master Prompt v2: Phase-wise Build for GitHub Copilot
How to use this document
1.  Part A (Shared Base) is saved once in your repo as .github/copilot-instructions.md. Copilot then includes it automatically in every chat and agent session, so you never re-paste it.
2.  Part B (Phase prompts) is pasted into Copilot Agent mode one phase at a time. Each phase is split into feature branches. Ask Copilot to do one feature branch per session.
3.  Before each phase, check that the previous phase's Done when list passes and that docs/PROJECT_STATE.md is updated.
4.  Phases 1 to 7 are online-only. Offline and PWA arrive in Phase 8, but Part A already contains the rules that make Phase 8 possible without a rewrite.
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
A3. Development environment (Docker)
Nothing is installed on the host machine except Docker and the editor.
• A .devcontainer/ config (Node LTS image, pinned versions) so the project opens with Reopen in Container in VS Code or in GitHub Codespaces.
• Local database through the Supabase CLI (supabase start runs Postgres, Auth, Storage and Studio in Docker). A seed script loads sample branch, staff, dresses, customers and bookings.
• Two cloud Supabase projects: dev and prod (the free plan allows two active projects). Day-to-day work uses the local stack or dev. Prod is never touched from Copilot sessions.
• All schema changes are migration files in supabase/migrations/. The database must be rebuildable from scratch using only migrations plus the seed.
• Secrets live in a git-ignored .env. Provide .env.example. Only the public Supabase URL and anon key appear in client code.
• One-command setup documented in the README.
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
PART B: PHASE PROMPTS
Paste one phase at a time. Each phase lists its feature branches, and you run them one by one.
Phase 1: Foundation
Goal: a deployed app where staff can log in, with the secure skeleton everything else builds on.
Branches
1.  feature/p1-repo-tooling: Vite + React + TS + Tailwind, ESLint, Prettier, test setup, .devcontainer, .github/copilot-instructions.md (Part A), PR template, CI workflow, README, docs/PROJECT_STATE.md.
2.  feature/p1-supabase-schema-rls: Supabase CLI project, migrations for branches, profiles, settings (seeded defaults: buffer off, late fee off with rate 0, security required on), audit_log. RLS helper functions. Seed script. Database tests for RLS.
3.  feature/p1-auth-roles: login screen, session handling through supabase-js, route guards by role, logout, profile, a clear screen for deactivated users. Create the first admin through a documented one-time script.
4.  feature/p1-deploy-pages: GitHub Actions to build and deploy to Pages, keep-alive workflow, a manual export script for backup, and deployment docs (dev and prod Supabase setup).
Done when: a seeded staff user can log in and see a shell with role-based navigation; a staff user cannot read another branch's rows (tested); the app is live on the default github.io URL; migrations rebuild the database from scratch.
Phase 2: Inventory
Goal: the full dress catalogue with fast search.
Branches
1.  feature/p2-articles-items: categories, articles, items. Add article, then add sizes as items (bulk add for several sizes). Unique, immutable code with validation (a trigger blocks edits). Status management (active, in_repair, in_cleaning, lost, retired). Retire instead of delete. Manager or admin only to add or edit.
2.  feature/p2-pieces-measurements: optional pieces per item (blouse, skirt, dupatta). Per-piece measurements as jsonb, editable, never mandatory. Category-level piece templates. Optional replacement value per piece.
3.  feature/p2-search-filters: one search box matching code, article name, color, category, size and tags, with as-you-type suggestions (debounced). Filters: status, category, size, price range. Item list and item detail with an event log (item_events).
Rules: images are optional and not built yet. Booking-based filters (available on date X) arrive in Phase 3.
Done when: you can add a whole catalogue, search by code or any detail, filter by status, and a duplicate or invalid code is rejected by the database as well as the form.
Phase 3: Customers and Booking
Goal: book a dress with zero chance of double booking, and see availability by date.
Branches
1.  feature/p3-customers: customers with phone (10-digit Indian mobile, unique per branch), name, address, ID proof type and last 4 digits only, notes, blacklist flag with reason. Search by phone or name.
2.  feature/p3-availability-engine: bookings and booking_items tables, the exclusion constraint, blocked_range calculation honoring the buffer flag, RPCs get_availability(filters, from_date, to_date) and create_booking. Database tests for overlaps, edge dates (the 4 to 6 Dec, available from 7 Dec rule), and idempotency.
3.  feature/p3-booking-wizard: find or scan-ready code entry (typed for now), choose dates with live availability and the conflicting booking shown, pick or create the customer, rent and discount, notes, save. Multi-dress booking. Blacklisted customer warning (manager or admin may override with a reason). Back-dating for manager or admin only. Server-assigned booking number per branch.
4.  feature/p3-calendar-history: item booking history (past and future), a calendar and timeline view per branch, and the inventory filter available on date X or between X and Y and booked on date X. Item card shows next booking and free-from date.
Done when: two overlapping bookings of one dress cannot both succeed (tested at database level); availability by any date or range is correct; every booking shows who created it.
Phase 4: Money and Returns
Goal: the complete daily shop flow, from pickup to return.
Branches
1.  feature/p4-payments-ledger: append-only payments (types: advance, rent, security_in, security_refund, damage_deduction, late_fee, refund, advance_release; modes: cash, UPI, card, other). Triggers block updates and deletes. Booking view shows total due, paid, security held and balance. Security collected at pickup (per setting).
2.  feature/p4-pickup: mark a booking picked up, with the payment and security collection and a piece checklist of what was issued.
3.  feature/p4-return-inspection: return inspection with every piece ticked, condition per item (ok, minor stain, needs repair, damaged), damage charge and notes, and missing-piece charge. Late fee = max(0, actual_return_date - expected_return_date) days x the booking's snapshotted daily rate, applied only if the setting is on. Admin can waive or edit it with a reason. Refund = security held minus deductions. If deductions exceed the security, record a balance due. Deductions above the configured threshold need manager or admin approval, and every deduction has a reason. A booking is returned only after the inspection is complete and the security is settled. The item moves to in_repair or in_cleaning if needed. Early return shrinks the blocked range.
4.  feature/p4-cancellation-changes: cancel a reserved booking (advance becomes forfeited, security refunded), no-show handling after the cutoff, extend booking (rejected if it conflicts with the next booking), change dates, swap dress. A picked-up booking cannot be cancelled, only returned. Dashboard-style alert list of overdue bookings and the next booking at risk for the same item (no automatic extension of the blocked range).
Rules: settings are read from the seeded defaults for now. The admin screen arrives in Phase 5, so test the late-fee and buffer paths by changing seed values.
Done when: the full cycle works (book, pick up, return, refund) with correct arithmetic for deductions, late fee and balance due; payments cannot be edited or deleted; cancelling forfeits the advance.
Phase 5: Admin Controls
Goal: the admin runs the business rules from the UI.
Branches
1.  feature/p5-admin-settings: admin-only screen to turn buffer days on or off and set the value, turn late fee on or off and set the per-day rate, set the deduction approval threshold, the no-show cutoff and the security-required setting. Changes apply to new bookings only, and every change is written to the audit log.
2.  feature/p5-staff-management: an Edge Function (service role) to create staff users, assign role and branch, reset passwords and deactivate. Deactivated users are locked out.
3.  feature/p5-advance-release: admin-only screen listing forfeited advances, with a Release advance action (reason required) that writes an advance_release ledger entry. Enforced in the RPC, not just hidden.
4.  feature/p5-audit-viewer: searchable audit log of settings changes, payments, deductions, advance releases and role changes. Admin late-fee waiver per booking.
Done when: a staff or manager user cannot change settings or release an advance even by calling the API directly (tested); every admin change appears in the audit log.
Phase 6: Receipts, Reminders, Dashboard
Goal: customer communication through WhatsApp.
Branches
1.  feature/p6-receipts: simple receipt with branch name, address and phone, booking number, date, customer name and phone, items (code, article, size), pickup and return dates, rent, payments received, security held, balance and staff name. Generate as an image or PDF in the browser and share through the Web Share API with file where supported, falling back to a https://wa.me/<number>?text=... link. Normalize Indian numbers to 91XXXXXXXXXX. Log shares in receipts_log.
2.  feature/p6-reminders: a Returns screen with tabs Due today, Overdue and Tomorrow. Each row shows customer, phone, items, due date, days late and balance. A Send reminder button opens WhatsApp with a prefilled message from an admin-editable template. Log each click in reminders_log and show how many times a booking was reminded and when.
3.  feature/p6-dashboard: today's pickups and returns, overdue and at-risk bookings, needs-action list (reserved but not picked up), security held, today's collection.
Done when: a receipt and a reminder can each be sent to WhatsApp in two taps from a phone; the log shows who sent what and when.
Phase 7: Reports, Backup, Scanning, Images
Branches
1.  feature/p7-reports-export: revenue by date and dress, most and least rented, dead stock, security held, overdue, damage and deduction report, staff-wise bookings. Export to Excel/CSV on every list. A full backup export of all tables for the admin, with an on-screen reminder if none was taken in 30 days.
2.  feature/p7-qr-scan: printable QR labels per item code, and camera scanning in the booking and search screens.
3.  feature/p7-images: optional article images, compressed in the browser to about 100 KB WebP before upload to Supabase Storage. Respect the 1 GB limit.
4.  feature/p7-csv-import: CSV import of existing stock and customers, with a row-by-row error report and a dry-run preview.
Done when: the admin can export a complete backup and re-import stock from CSV without corrupting data.
Phase 8: PWA and Offline
Goal: the app installs on phones and keeps working without internet.
Branches
1.  feature/p8-pwa-shell: vite-plugin-pwa, manifest, icons, standalone mode, precached app shell, runtime image cache, an update banner, navigator.storage.persist(), and install instructions for Android and iOS (Add to Home Screen).
2.  feature/p8-local-store: Dexie database behind the existing data-access layer. All reads come from local data. Debounced local search.
3.  feature/p8-outbox-sync: every write is queued in an outbox with its client UUID and applied optimistically. Sync triggers: app open, the browser online event, a manual Sync now button, a timer while open (no reliance on Background Sync, since iOS lacks it). Delta pull of rows changed since the last sync, including soft deletes. A visible status badge: Synced, Syncing, Offline (N pending), Conflict.
4.  feature/p8-conflicts: overlapping bookings are rejected by the database and land in a Conflicts inbox (reschedule, swap dress, or cancel by manager or admin), never silently lost. Payments are append-only and never conflict. Other edits use last write wins with a notice. Offline booking shows the warning: Availability is based on data synced at [time].
5.  feature/p8-offline-session: first login needs internet, then the session works offline up to max_offline_days. Optional PIN lock. Do not cache ID proof numbers. Admin-only actions require connectivity. Offline bookings use a temporary reference, and receipts made offline are marked PROVISIONAL.
Done when: the app can search, book and process returns with no network, and syncs correctly afterwards; two devices booking the same item offline produce one booking and one conflict.
Phase 9: Hardening and Future
Branches
1.  feature/p9-tests-a11y: full test pass for RPCs, constraints, RLS, deduction and late-fee math, and idempotency. Accessibility and mobile polish. Wrong device-clock warning. Documentation.
2.  feature/p9-transfers: transfers table and RPCs (requested, in_transit, received, cancelled). No transfer if the item has an active or upcoming booking in the window, or is out with a customer. The item is blocked while in transit. UI hidden unless branch_transfers_enabled is true and there is more than one branch.
3.  feature/p9-multi-branch: branch switcher for admin, per-branch settings overrides, and optional cross-branch lookup (read-only) behind a flag.
END-OF-PHASE HANDOFF
At the end of every phase, update docs/PROJECT_STATE.md with: what exists (tables, RPCs, screens), what was decided or assumed, known issues, and what the next phase starts with. Then tag main as phase-<n>-done. Paste this file's contents at the start of the next phase session so a fresh Copilot session keeps full context.