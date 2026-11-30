Master Prompt: Rental Clothes Management PWA
Paste everything below the line into your AI builder (Claude Code, Cursor, etc.). Ask it to build one phase at a time (Section 14) and to run and test each phase before moving on.
1. Role and goal
You are a senior full-stack engineer. Build a production-quality, offline-first Progressive Web App for managing a rental clothes (dress) business. Staff register dresses, book them for customers, collect rent, advance and security, process returns, apply late fees and deductions, send WhatsApp receipts and reminders, and see availability for any date. Today there is one branch, but the design must be multi-branch ready without a rewrite.
Rules for you, the builder:
• Deliver complete, runnable code, not snippets. Include SQL migrations, seed data, tests and a README.
• Do not ask questions unless truly blocked. State any assumption in one line and continue.
• Enforce every business rule in the database (constraints, RPCs, RLS), not only in the UI.
• Everything must work with zero paid services.
2. Locked product decisions
1.  Buffer days (gap between return and next rental, e.g. for cleaning) are controlled by a feature flag managed by admin only. Default: disabled, meaning an item is blocked from pickup date through expected return date inclusive, and available again the next day. Example: booked 4 Dec, due back 6 Dec, available from 7 Dec.
2.  Cross-branch booking is not applicable now. A branch can only book its own items. Keep the data model ready (home_branch_id, current_branch_id, branch_id on every table, a disabled setting allow_cross_branch_booking = false) so it can be enabled later.
3.  Security deposit is tracked as a held amount with deduction rules applied at return (Section 4.4).
4.  Cancellation: the advance is forfeited by default. Only an admin, from an admin-only screen, can release (refund) a forfeited advance.
5.  Receipt: a simple receipt with branch details, amounts paid, customer details and booking details, shared to the customer via WhatsApp.
6.  Reminders: a screen listing returns due today (plus overdue, and optionally tomorrow). Staff click Send reminder, which opens WhatsApp with a prefilled message. Each click is logged.
7.  Scale: single branch now, designed for multiple branches later. Under 1 million total records. UI language: English, with all strings in a central file so translation can be added later.
8.  Late fee: applies per day late. The feature can be turned on or off, and the per-day rate changed, by admin only, from an admin screen.
3. Tech stack (fixed, do not substitute)
• Frontend: React + Vite + TypeScript + Tailwind CSS. React Router with HashRouter (GitHub Pages friendly). TanStack Query is optional. Use Zod for form validation.
• PWA: vite-plugin-pwa (Workbox). Manifest, icons, standalone display, precached app shell, runtime cache for images, an update banner ("New version available, tap to refresh"), and navigator.storage.persist().
• Offline store: Dexie (IndexedDB) holding a local copy of data plus an outbox of pending operations.
• Backend: Supabase free tier (Postgres, Auth, Row Level Security, Realtime, Storage, Edge Functions). Use the btree_gist extension for the exclusion constraint.
• Hosting: GitHub Pages deployed via GitHub Actions. Set the correct Vite base path. Only the public anon key is in the client. No secrets in the repo.
• Barcode/QR: html5-qrcode (camera scan of dress tags) and QR label generation for printing.
• Receipt: client-side generation of a receipt image or PDF, shared through the Web Share API (with file) where supported, with a https://wa.me/<number>?text=<encoded> text fallback.
• Free-tier limits to respect: 500 MB database, 1 GB storage, 5 GB bandwidth, and projects pause after one week of inactivity. Therefore: compress images in the browser to about 100 KB WebP before upload, keep rows lean, add a scheduled GitHub Action that pings the database every 3 days (keep-alive), and provide an Export everything to Excel/CSV feature as the backup mechanism (the free plan has no automated backups).
4. Business rules
4.1 Items and articles
• Article = the design (name, category, color, fabric, description, tags, optional images, default rent, default security).
• Item = one physical dress in one size, with its own unique code. Same article in another size is a different item with a different code.
• Code rules: uppercase, trimmed, pattern ^[A-Z0-9][A-Z0-9-]{2,29}$, unique case-insensitively, immutable after creation (enforce with a trigger). Suggest an auto-generated code such as BR-LEH-0042-M, but allow manual entry.
• Physical status (stored): active, in_repair, in_cleaning, lost, retired. Availability is never stored. It is calculated from bookings for any date or date range.
• Pieces (optional): an item may have zero or more pieces (e.g. blouse, skirt, dupatta). Each piece has its own optional measurements (jsonb) and optional replacement value. Measurement fields come from a per-category template but are editable per piece. No measurement is mandatory.
• Items with booking history can never be deleted, only retired. Soft-delete everywhere (deleted_at).
• Support bulk add (same article, several sizes) and CSV import of existing stock.
4.2 Booking and availability
• A booking has one customer and one or more items (multi-dress booking).
• Dates are plain dates in IST (no time-of-day, no timestamps for these).
• Per booking: event_date, pickup_date, expected_return_date, actual_return_date.
• Each booking item stores blocked_range = daterange(pickup_date, expected_return_date + buffer, '[]') where buffer is 0 unless the admin flag is on.
• A Postgres EXCLUSION CONSTRAINT (item_id WITH =, blocked_range WITH &&) applies to active booking items (reserved or picked up). This makes double booking impossible.
• Early return: shrink the range so the item frees earlier. Extension: allowed only if no conflict with the next booking, otherwise reject and show the conflicting booking.
• Overdue: if today is past the expected return date and the item is not returned, the booking is derived as overdue. Do not auto-extend the range. Instead, show a dashboard alert listing the next booking at risk for that item.
• Reserved but not picked up: after a configurable cutoff, the booking moves to a "needs action" list. The block releases only when staff mark it no_show or cancel it.
• Price snapshot: rent, security and the late-fee rate are copied into the booking at creation. Later price or setting changes do not alter existing bookings.
• Blacklisted customers: show a blocking warning. Manager or admin may override with a reason.
• Booking number is a server-assigned sequence per branch (e.g. B1-000123). Bookings made offline show a temporary reference until synced.
• Same-day back-to-back (return and re-rent on the same day) is not allowed unless buffer days are 0 and the dates do not overlap (return date X means free from X+1).
4.3 Payments (append-only ledger)
• Table payments is never edited or deleted. Corrections are made by adding a reversing entry.
• Types: advance, rent, security_in, security_refund, damage_deduction, late_fee, refund, advance_release.
• Modes: cash, UPI, card, other. Store who received it and when.
• Security is collected at pickup (configurable). If collected earlier and the booking is cancelled, it is refunded in full, because security is not forfeited.
• Show per booking: total due, paid, security held, balance, and a full ledger.
4.4 Return, security deduction, and late fee
At return, staff complete a return inspection:
1.  Tick every piece returned. Missing pieces can be charged at the piece's replacement value or a manual amount.
2.  Condition per item: ok, minor stain, needs repair, damaged. Add an optional damage charge and notes, with an optional photo.
3.  Late fee (if the flag is on) = max(0, actual_return_date - expected_return_date) days x the booking's snapshotted daily rate. Admin can waive or edit it per booking, with a reason.
4.  Deductions = damage charges + missing-piece charges + late fee, each with a reason. Every deduction is a ledger entry.
5.  Refund = security held minus deductions. Rules:
    ◦ Refund can never go below 0 silently. If deductions exceed security, record a balance due from the customer and show it prominently.
    ◦ Deductions above an admin-configurable threshold require manager or admin approval.
    ◦ The booking can be marked returned only after the inspection is complete and the security is settled (refunded or deducted).
6.  If the item needs repair or cleaning after return, set the item status accordingly. It is then not bookable until set back to active.
4.5 Cancellation
• Staff or manager can cancel a reserved booking. The advance becomes forfeited (status on the payment record). Security (if any) is refunded.
• Only admin can run "Release advance", from the admin-only screen. It adds an advance_release ledger entry with a reason and releases the item block.
• Cancelling a booking that has already been picked up is not allowed. It must go through return.
4.6 Receipt (WhatsApp)
• A simple receipt showing: branch name, address and phone, receipt/booking number, date, customer name and phone, items (code, article, size), pickup and return dates, rent, advance and payments received, security held, balance, and the staff name.
• Button "Share on WhatsApp" uses the Web Share API with the generated image or PDF, falling back to a prefilled wa.me text link. Normalize Indian phone numbers to 91XXXXXXXXXX.
• Offline receipts are marked PROVISIONAL with the temporary reference. Re-share the final one after sync.
• A receipts_log records when and by whom a receipt was shared.
4.7 Reminder screen
• "Returns" screen with tabs: Due today, Overdue, Tomorrow.
• Each row shows customer, phone, items, due date, days late and balance. A Send reminder button opens WhatsApp with a templated message (template editable by admin).
• Log every click in reminders_log (who, when, booking), and show "Reminded 2x, last at 10:30" on the row.
5. Roles and permissions (enforced in RLS and RPCs)
Capability
Staff
Manager
Admin
Search, view inventory, availability
Yes
Yes
Yes
Create booking, take payments, process return
Yes
Yes
Yes
Add or edit items and articles
No
Yes
Yes
Cancel booking
Yes
Yes
Yes
Approve large deductions, back-date booking, override blacklist
No
Yes
Yes
Release forfeited advance
No
No
Yes
Change feature flags, buffer days, late-fee rate and on/off, thresholds, templates
No
No
Yes
Create, deactivate and manage staff and branches
No
No
Yes
Waive or edit a late fee
No
No
Yes
Reports, export
Limited to own branch
Own branch
All branches
Users belong to a branch. RLS restricts every table to the user's branch_id. Admin can see all branches. Admin creates staff through an Edge Function using the service role (never in the client). Deactivated users are locked out at their next token refresh and sync.
6. Data model
Every table has: id uuid (client-generated allowed), branch_id, created_at, updated_at (auto trigger), created_by, deleted_at. Money is numeric(10,2).
• branches(name, address, phone, active, receipt_footer)
• profiles(user_id, name, phone, branch_id, role['admin','manager','staff'], active)
• settings(branch_id nullable, key, value jsonb, updated_by) with admin-only write and an audit trail. Keys: buffer_days_enabled, buffer_days, late_fee_enabled, late_fee_per_day, security_required, deduction_approval_threshold, noshow_cutoff_days, max_offline_days, allow_cross_branch_booking (false), branch_transfers_enabled (false), reminder_template.
• categories(name) and piece_templates(category_id, piece_name, measurement_fields[], required)
• articles(name, category_id, color, fabric, description, tags[], image_urls[], default_rent, default_security)
• items(code unique, article_id, size, home_branch_id, current_branch_id, status, rent_override, security_override, purchase_cost, purchased_on, notes)
• item_pieces(item_id, piece_name, measurements jsonb, replacement_value, status, notes)
• customers(name, phone unique per branch, alt_phone, address, id_proof_type, id_proof_last4, notes, blacklisted, blacklist_reason)
• bookings(booking_no, customer_id, status['reserved','picked_up','returned','cancelled','no_show'], event_date, pickup_date, expected_return_date, actual_return_date, rent_total, discount, late_fee_rate_snapshot, advance_status['held','forfeited','released','applied'], notes)
• booking_items(booking_id, item_id, rent_charged, security_charged, blocked_range daterange, is_active, pieces_issued[], pieces_returned[], condition_on_return, damage_charge, missing_charge, notes) with the exclusion constraint.
• payments(booking_id, type, amount, mode, reason, received_by, paid_at) append-only (block UPDATE and DELETE with a trigger).
• transfers(item_id, from_branch, to_branch, status['requested','in_transit','received','cancelled'], requested_by, dispatched_by, received_by, dispatch_date, receive_date, notes). Build the schema and RPCs now. Hide the UI until branch_transfers_enabled is true and more than one branch exists. Rules: no transfer while an item has an active or upcoming booking in the window, no transfer while out with a customer, and the item is blocked while in transit.
• item_events(item_id, event_type, details, by_user, at) append-only audit log. Log status changes, transfers, price edits and bookings.
• receipts_log, reminders_log, sync_conflicts(op, payload, reason, resolved_by, resolved_at).
Indexes: items(code), items(branch_id, status), booking_items(item_id), bookings(branch_id, pickup_date), bookings(branch_id, expected_return_date), customers(phone), and trigram or full-text indexes for search.
7. Server-side logic (Postgres RPCs, all idempotent by client id)
create_booking, record_payment, pickup_booking, extend_booking, change_dates, swap_item, cancel_booking, release_advance (admin only), process_return, apply_deduction, set_item_status, request_transfer, dispatch_transfer, receive_transfer, get_availability(filters, from_date, to_date), search_items(query, filters), todays_returns(), at_risk_bookings(). Each RPC checks the caller's role, branch and the rules in Section 4, and returns clear, typed error codes (e.g. ITEM_NOT_AVAILABLE, CUSTOMER_BLACKLISTED, NOT_ALLOWED) that the UI maps to friendly messages.
8. Offline and sync
• Local-first: all reads come from IndexedDB. All writes go to the outbox with a client-generated UUID, and are applied optimistically.
• Triggers to sync: app open, the browser online event, a manual "Sync now" button, and a periodic timer while open. Do not rely on Background Sync (not supported on iOS).
• Pull: fetch rows with updated_at > last_sync, including soft deletes. Subscribe to Realtime while online.
• Status badge always visible: Synced, Syncing, Offline (N pending), Conflict.
• Conflict rules: overlapping bookings are rejected by the database. The booking goes to a Conflicts inbox (manager or admin resolves: reschedule, swap dress, or cancel) and is never silently lost. Payments and events are append-only and cannot conflict. Other edits use last-write-wins per record, with a notice.
• Offline booking warning: "Availability is based on data synced at [time]. The booking will be confirmed when you are online."
• First login requires internet. After that the session works offline up to max_offline_days, then asks for re-login. Optional app PIN lock for shared devices.
• Cache privacy: do not cache ID proof numbers. Store only the last 4 digits.
• Admin-only changes (settings, advance release) require connectivity and are not queued offline.
9. Screens
Login; Dashboard (today's pickups and returns, overdue, at-risk bookings, needs-action list, security held, today's collection); Global Search; Inventory list with filters; Item detail (booking history past and future, calendar, pieces and measurements, QR label, event log); Add and Edit article and item (with bulk add and CSV import); New Booking wizard; Booking detail (ledger, pickup, extend, change dates, swap, cancel); Return and Inspection; Customers; Returns and Reminders; Calendar and Timeline view; Conflicts inbox; Reports; Admin screen (feature flags, buffer days, late-fee on/off and rate, thresholds, reminder template, release advance, staff and branch management, audit log); Export and Backup; Sync status; Settings and Profile.
Search and filters
• One search box: matches code, article name, color, category, size, tags, customer name or phone, with as-you-type suggestions (debounced, works offline against local data).
• Filters: status (available, booked, out, overdue, in repair, retired), category, size, price range, and "available on date X" or "available between X and Y". "Booked on specific date" filters items whose blocked range includes that date.
• Item card shows next booking date and "free from" date.
Validations
Unique, valid and existing code (scan or type); item must be active and at the user's branch; dates valid (return on or after pickup, event date sensible); no overlap (with the conflicting booking shown); 10-digit Indian mobile format; amounts at least 0; advance cannot exceed the total unless explicitly allowed; security required per setting; all pieces accounted for at return; deductions need reasons; role checks on every action. Disable submit buttons while saving to prevent double submits.
10. Edge cases the build must handle
Booking extension into a conflict; early return; date change or dress swap after booking; same customer, multiple dresses; repeat customer lookup by phone; customer changed phone; no-show; cancellation with forfeited advance; partial payments and balance; overpayment; late return with late fee waived or edited; item returned with missing piece; item damaged and moved to repair, with the next booking at risk (alert and manual resolution); item lost (security deducted, balance due, item retired); price change after booking (snapshot protects it); back-dated entries (manager and admin only, audited); staff deactivated mid-shift; two devices booking the same item offline; duplicate submit or retry (idempotent client IDs); device clock wrong (use server dates on sync and warn if local clock differs much); phone lost (remote deactivation, minimal cached PII); browser storage eviction (persist request, and a re-pull if local data is empty); Supabase project paused (keep-alive and a friendly error); app updated while offline (update banner after reconnect); partial CSV import errors (row-level error report); item code typed with wrong case or spaces (normalize); retiring an item that has future bookings (blocked, must resolve first).
11. Security
RLS on every table; admin-only operations enforced in the database, not only hidden in the UI; the service role key only in Edge Functions; the anon key is the only key in the client; input validation on client and server; no hard deletes; passwords through Supabase Auth with a minimum length; session timeout; audit log for settings, payments, deductions, advance release and role changes.
12. Reports and export
Revenue by date, dress and branch; most and least rented items; dead stock; security held; overdue; damage and deduction report; staff-wise bookings. Every list has an Export to Excel/CSV option. A full Backup export of all tables is available to the admin, with an on-screen reminder if no backup was taken in 30 days.
13. Deployment
Provide: a Supabase setup guide (project, extensions, migrations, RLS, Edge Function deploy, creating the first admin), a GitHub Actions workflow to build and deploy to GitHub Pages, a keep-alive workflow, environment variable instructions, and PWA install steps for Android and iOS (Add to Home Screen).
14. Phased build plan (deliver and test each phase before the next)
1.  Foundation: repo, Vite PWA shell, GitHub Pages deploy, Supabase schema with RLS, auth, roles, admin creating staff.
2.  Inventory: categories, articles, items, pieces, code validation, QR labels and scanning, images, CSV import, search and filters.
3.  Booking and availability: exclusion constraint, availability by date, booking wizard, customers, calendar and timeline.
4.  Money and returns: payments ledger, security held, return inspection, deductions, late fee, cancellation and forfeiture, admin advance release.
5.  Receipts and reminders: WhatsApp receipt sharing, Returns and Reminders screen with logging.
6.  Offline sync: Dexie, outbox, delta pull, Realtime, conflicts inbox, provisional receipts, status badge.
7.  Admin and reports: feature flags screen, audit log, reports, backup export, dashboard.
8.  Hardening: automated tests for the RPCs, constraints and RLS (overlap, role checks, deduction math, late-fee math, idempotency), accessibility pass, mobile UX polish, and documentation.
15. Acceptance criteria
• Booking an item for 4 to 6 Dec makes it unavailable 4, 5 and 6 Dec and available from 7 Dec (with buffer off).
• Two simultaneous overlapping bookings of one item cannot both succeed, even from two offline devices.
• A staff user cannot change a setting, release an advance, or edit a late fee, even by calling the API directly.
• Refund equals security minus deductions, with balance due shown if deductions exceed security.
• The app opens, searches and creates bookings with no network, and syncs correctly when the network returns.
• A WhatsApp receipt and a WhatsApp reminder can each be sent in two taps.
• The whole system runs on free tiers with no custom domain.