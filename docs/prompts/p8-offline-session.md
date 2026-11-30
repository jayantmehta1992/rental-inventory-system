# Phase 8 / feature/p8-offline-session

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Safe sessions and provisional receipts while offline.

## Do
1. Keep the session usable offline up to the max_offline_days setting, measured from the last successful server contact, then require login.
2. Optional app PIN lock using WebCrypto PBKDF2 with the hash stored locally, with auto-lock after inactivity.
3. On sync, if the profile is inactive or the role changed, wipe local data and sign out. Logout clears the local database.
4. Disable admin-only actions offline with a clear message.
5. Offline bookings get a temporary reference (TMP-xxxx). Receipts made offline are marked PROVISIONAL. After sync, show the final booking number and offer to re-share the final receipt.

## Do not
No new features.

## Rules that matter here
Never cache ID proof data. A lost phone must be neutralized by deactivation at the next sync.

## Done when
- [ ] Sessions expire after the offline limit
- [ ] A deactivated user is wiped at next sync
- [ ] Provisional receipts are watermarked and replaced after sync

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
