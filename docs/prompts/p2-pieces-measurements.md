# Phase 2 / feature/p2-pieces-measurements

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Optional pieces per item, each with its own optional measurements.

## Do
1. Migration: piece_templates(category_id, piece_name, measurement_fields text[]) and item_pieces(item_id, piece_name, measurements jsonb, replacement_value, status, notes). Standard columns and RLS (read: branch users; write: manager and admin).
2. RPC upsert_item_pieces(item_id, pieces[]) that replaces an item's pieces atomically and logs an item_events row. An item with zero pieces is valid.
3. Validation: measurement values are numbers of at least 0, stored in inches, with the unit label coming from src/strings. No measurement is mandatory. A piece name is mandatory and unique within an item.
4. UI: on item detail, add pieces from the category template (editable per piece) or add a custom piece, edit measurements, replacement value and notes. A template management screen for manager and admin (for example Lehenga: Blouse, Skirt, Dupatta).
5. Seed a few sample templates for common categories in supabase/seed.sql.

## Do not
No booking checklists (Phase 4 uses pieces), no search changes, no images.

## Rules that matter here
Measurements are optional everywhere. Piece edits go only through the RPC.

## Done when
- [ ] An item with no pieces works everywhere
- [ ] Pieces and measurements can be saved partially filled
- [ ] Staff cannot change templates or pieces (tested)
- [ ] Replacing pieces is atomic

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
