# Phase 1 / feature/p1-supabase-schema-rls

## Context
The app skeleton is merged. This branch creates the secure database foundation: branches, profiles, settings, audit log, with Row Level Security.

## Goal
A database that can be rebuilt from migrations alone, where every table is protected by RLS.

## Do
1. Add the Supabase CLI as a pinned devDependency and run npx supabase init.
2. Write migrations in supabase/migrations/ (one file per concern):
   a. extensions: btree_gist and pg_trgm.
   b. a type for roles: admin, manager, staff.
   c. branches(id uuid, name, address, phone, receipt_footer, active) plus the standard columns from the rules (branch_id where relevant, created_at, updated_at, created_by, deleted_at).
   d. profiles(user_id references auth.users, name, phone, branch_id, role, active).
   e. settings(id, branch_id nullable, key, value jsonb, updated_by, updated_at), unique on (branch_id, key). Seed defaults: buffer_days_enabled=false, buffer_days=0, late_fee_enabled=false, late_fee_per_day=0, security_required=true, deduction_approval_threshold=0, noshow_cutoff_days=2, max_offline_days=7, allow_cross_branch_booking=false, branch_transfers_enabled=false, reminder_template with a short default message.
   f. audit_log(id, branch_id, table_name, record_id, action, old_value jsonb, new_value jsonb, by_user, at).
   g. a generic trigger that maintains updated_at.
   h. helper functions (SECURITY DEFINER, with a fixed search_path): current_branch_id(), current_user_role(), is_admin(), is_active_user().
   i. RLS enabled on every table. Policies: users see only rows of their own branch; admin sees all branches; settings are readable by all active users of the branch and writable only by admin; audit_log is insert-only through triggers or functions and readable by admin only; inactive users see nothing.
   j. a public ping() function that returns the current date, callable by the anon role, for the keep-alive job later.
3. Write supabase/seed.sql that creates one sample branch and relies on the seeded settings. Do not insert users into auth tables here.
4. Write database tests in supabase/tests/ (pgTAP) covering: staff cannot read another branch's rows, a non-admin cannot change settings, an inactive user sees nothing, updated_at changes on update.
5. Document in the README: how to apply migrations to the dev project (supabase link, supabase db push), and how to run the tests locally if Docker is running.

## Do not
No inventory, booking, customer or payment tables. No frontend changes. Never run db push against the prod project. Never ask for or write service_role keys anywhere.

## Verify
If Docker is running: npx supabase start, npx supabase db reset, npx supabase test db, and show the output. If Docker is not available, say so, finish the migrations and tests, and tell me; I will apply them to the dev project myself.

## Done when
- [ ] Migrations rebuild the database from scratch
- [ ] RLS is enabled on every table and tested
- [ ] Settings defaults are seeded
- [ ] README explains applying migrations to the dev project

## Finish
Update docs/PROJECT_STATE.md, write the PR description, stop. Do not push or merge.