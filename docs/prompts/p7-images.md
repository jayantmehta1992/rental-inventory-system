# Phase 7 / feature/p7-images

## Context
Earlier branches and phases are merged. Read docs/PROJECT_STATE.md for exactly what exists, and the matching phase in docs/MASTER_PROMPT.md for the full rules.

## Goal
Optional article images within the free storage limit.

## Do
1. Create a Storage bucket article-images with policies: branch users can read, manager and admin can write.
2. Compress in the browser to at most 100 KB WebP and 1200 px before upload. Maximum 3 images per article.
3. Upload, reorder and delete on the article screen. Deleting removes the file. Show lazy-loaded thumbnails in lists and a gallery on item detail.
4. Handle upload failures, and document the 1 GB limit and how to estimate usage.

## Do not
No offline caching of images (Phase 8).

## Rules that matter here
Images are always optional. Never store images in database rows.

## Done when
- [ ] Uploaded images are under 100 KB
- [ ] Staff cannot upload or delete (tested)
- [ ] Items without images still look fine

## Standard checks
- Work only on this branch. Never commit to main. Never push or merge.
- Database changes are NEW migration files. Never edit an existing migration.
- Business rules are enforced in the database. Components use src/data/ only. All text lives in src/strings/.
- Run npm run lint, npm run typecheck, npm run test and npm run build, and show the output.
- If this branch changes the database: if Docker is running, run npx supabase db reset and npx supabase test db and show the output; otherwise finish the migrations and tests and tell me to apply them to the dev project.

## Finish
Update docs/PROJECT_STATE.md, write the PR description (what changed, assumptions, how to test, migrations added), then stop. Do not push or merge.
