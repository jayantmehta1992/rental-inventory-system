# Phase 5 / feature/p5-staff-management

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
The admin creates and manages staff accounts safely.

## Do
1. Create a Supabase Edge Function create-staff (and update-staff) that verifies the caller's JWT, confirms the caller is an active admin, then uses the service role to create or update the auth user and the profiles row. The service key is read from Edge Function secrets only. Document supabase secrets set.
2. Actions: create staff (email, name, phone, role, branch, temporary password or invite), change role or branch, deactivate and reactivate, reset password.
3. Rules: an admin cannot deactivate themselves or the last remaining admin. Deactivation also revokes the user's sessions.
4. UI: a staff list with filters, an add and edit form, and a deactivate toggle. Admin only.
5. Unit-test the function's handler logic with mocked clients. Document deploying the function to dev and then prod.

## Do not
No billing or invitations by email provider beyond what Supabase Auth provides. No offline code.

## Rules that matter here
The service-role key never appears in the repo, the client, or logs.

## Done when
- [ ] A non-admin calling the function gets 403 (tested)
- [ ] The last admin cannot be deactivated
- [ ] A deactivated user is locked out at the next refresh
- [ ] No secret exists in the repo

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
