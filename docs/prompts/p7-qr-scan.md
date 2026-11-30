# Phase 7 / feature/p7-qr-scan

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
QR labels for dresses and camera scanning.

## Do
1. Printable label sheet for selected items: QR of the code plus the code, article name and size, with a print stylesheet.
2. A scanner component using html5-qrcode with permission handling, torch if available, and a fallback to typing. Use it in the booking wizard item step and the global search.
3. Clear messages for camera denied and for unknown codes.

## Do not
No offline, no images.

## Rules that matter here
Camera access needs HTTPS, which GitHub Pages provides. The scanned value goes through normal code validation.

## Done when
- [ ] Labels print legibly
- [ ] Scanning fills the code field and validates it
- [ ] A denied camera falls back to manual entry

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
