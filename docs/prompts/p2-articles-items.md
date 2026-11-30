# Phase 2 / feature/p2-articles-items

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
A catalogue of articles with sized items, each with a unique immutable code.

## Do
1. Migration: categories(name), articles(name, category_id, color, fabric, description, tags text[], image_urls text[] unused for now, default_rent, default_security), items(code, article_id, size, home_branch_id, current_branch_id, status, rent_override, security_override, purchase_cost, purchased_on, notes), item_events(item_id, event_type, details jsonb, by_user, at). Status values: active, in_repair, in_cleaning, lost, retired. Add the standard columns on every table.
2. Code rules in the database: a trigger trims and uppercases the code, a CHECK enforces ^[A-Z0-9][A-Z0-9-]{2,29}$, a unique index covers all rows including soft-deleted ones, and a trigger blocks any later change to code.
3. RLS: active users of the branch can read; only manager and admin can insert or update; no delete policy, and a trigger blocks hard deletes.
4. RPCs (idempotent by client id, typed errors): create_article, create_item, bulk_create_items(article_id, sizes[], code_prefix) that generates codes, set_item_status(item_id, new_status, reason) that writes an item_events row, retire_item. retire_item must call item_has_future_bookings(item_id), which for now returns false and is documented as a hook for Phase 3.
5. Data layer src/data/inventory.ts. Screens: inventory list (plain list, no filters yet), add article, add item or bulk add sizes, item detail (fields, status change with reason, event log), small category management screen. A client-side code suggestion (category prefix + article + size) that the user can edit.
6. Role-aware UI: staff see read-only views, manager and admin see edit actions.

## Do not
No pieces or measurements, no search or filters beyond the plain list, no image upload, no customers or bookings.

## Rules that matter here
Items with history are retired, never deleted. Dates are plain IST dates. Money is numeric(10,2). The code is immutable after creation.

## Done when
- [ ] Duplicate codes are rejected, including a lower-case variant of an existing code
- [ ] Editing a code is rejected by the database
- [ ] A staff user cannot create or edit items (tested)
- [ ] Status changes write an event log row
- [ ] Bulk add creates one item per size with unique codes

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
