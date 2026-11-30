# Phase 1 / feature/p1-auth-roles

## Context
Schema and RLS are merged. This branch adds login, sessions and role-aware navigation.

## Goal
A staff member can log in, see navigation that matches their role, and log out.

## Do
1. Add supabase-js. Create src/lib/supabase.ts reading VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY. Fail with a clear message if they are missing.
2. All Supabase calls for auth go in src/data/auth.ts (sign in, sign out, get session, get profile). Components never call Supabase directly.
3. An AuthProvider with loading, signed-out, signed-in and deactivated states. If the profile is inactive, sign the user out and show a clear message.
4. Pages: Login (email and password, validation, error messages from the strings file), a Home shell with navigation, a Profile page (name, role, branch), and a Not Allowed page.
5. Route guards by role. Navigation items appear only for roles allowed to see them (admin-only items will come in later phases; add the structure now).
6. A one-time script scripts/create-first-admin.mjs that creates the first admin using the Supabase Admin API. It reads the URL and service key from the environment at run time, is run by me by hand, and the key is never written to any file.
7. Tests: guard behavior per role, deactivated user handling, login form validation (mock the data layer).
8. Document the first-admin steps in the README.

## Do not
No inventory or booking screens. No staff management UI (Phase 5). No offline or PWA code.

## Verify
npm run lint, typecheck, test, build. Show the output. Describe how I can test login manually against the dev project.

## Done when
- [ ] Login and logout work against the dev project
- [ ] A deactivated user is blocked with a clear message
- [ ] Role guards are tested
- [ ] No service key appears anywhere in the repo

## Finish
Update docs/PROJECT_STATE.md, write the PR description, stop. Do not push or merge.