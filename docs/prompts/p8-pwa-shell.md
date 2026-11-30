# Phase 8 / feature/p8-pwa-shell

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
An installable app with a fast, cached shell.

## Do
1. Add vite-plugin-pwa with registerType prompt. Manifest (name, short name, icons including maskable, theme colour, standalone display), with scope and start_url respecting the GitHub Pages base path. Generate simple placeholder icons from an SVG.
2. Precache the app shell and add a runtime cache for images (cache first, limited size and age). No caching of Supabase API calls here.
3. An update banner: New version available, tap to refresh.
4. Call navigator.storage.persist(). An install button where supported, and an iOS Add to Home Screen instructions page.
5. An offline fallback page for routes not yet cached.

## Do not
No local database, no sync, no offline writes.

## Rules that matter here
The service worker must never serve stale API data. Test the install on Android and iOS.

## Done when
- [ ] The app installs and opens standalone
- [ ] The shell loads offline
- [ ] A new deploy triggers the update banner
- [ ] Lighthouse PWA checks pass (report them)

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
