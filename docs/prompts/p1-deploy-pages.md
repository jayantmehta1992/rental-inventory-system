# Phase 1 / feature/p1-deploy-pages

## Context
The app, database foundation and login are merged. This branch deploys the app and protects the free database.

## Goal
Every merge to main publishes the app to GitHub Pages, and the free database does not pause.

## Do
1. .github/workflows/deploy.yml: on push to main, install, build with VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY taken from repository Variables, upload the Pages artifact, deploy with the official Pages actions. Set the Vite base path from the repository name.
2. .github/workflows/keepalive.yml: scheduled every 3 days, plus manual trigger, calling the ping() function through the Supabase REST endpoint with the anon key from repository Variables.
3. scripts/export-data.mjs: a manual backup script that exports all tables to JSON files in a git-ignored folder. It reads the service key from the environment at run time. Document how to run it.
4. docs/DEPLOYMENT.md: step by step for the dev and prod Supabase projects, applying migrations, setting repository Variables, enabling Pages, and rolling back a bad deploy.

## Do not
No new app features. No secrets in workflows other than repository Variables for the two public values.

## Verify
Validate the workflow YAML syntax. Explain how I confirm the first deploy after merge.

## Done when
- [ ] Merge to main publishes the app at the default github.io address
- [ ] Keep-alive workflow can be triggered manually
- [ ] Export script and deployment doc exist

## Finish
Update docs/PROJECT_STATE.md, write the PR description, stop. Do not push or merge.