# Phase 2 / feature/p2-search-filters

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Fast search across the catalogue with as-you-type suggestions and filters.

## Do
1. Migration: pg_trgm or full-text indexes supporting search on item code, article name, color, category, size and tags.
2. RPC search_items(query, filters, limit, offset) returning an item and article summary. Code matches rank first (exact, then prefix, then contains). Filters: status, category, size, rent range. Paginated.
3. UI: a global search box in the header with debounced suggestions in a dropdown, and an inventory list with a filter bar and pagination. Filter and search state lives in the URL query so a view can be reloaded or shared.
4. Include loading, empty and error states. Document a quick performance check (EXPLAIN) against a seed of about 10,000 items in the README or PROJECT_STATE.
5. Keep the search logic parameter-compatible so Phase 8 can reimplement it locally.

## Do not
No availability or date filters (Phase 3), no customer or booking search.

## Rules that matter here
Search runs through the data layer only. Queries are debounced. No unbounded result sets.

## Done when
- [ ] Typing part of a code, name, color or size finds the item
- [ ] Filters combine correctly
- [ ] Results are paginated and fast on the 10,000 item seed
- [ ] Permission-denied and empty states are handled

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
