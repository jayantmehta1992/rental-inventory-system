# Phase 1 / feature/p1-repo-tooling

## Context
The repo contains only the rules and docs. Development happens directly on my machine (Node already installed). No dev containers, no Docker for the app.

## Goal
A working, linted, tested, CI-checked React app skeleton ready for later branches.

## Do
1. Confirm you are on branch feature/p1-repo-tooling. Report node and npm versions. Install nothing globally.
2. Scaffold Vite + React + TypeScript in the repo root.
3. Add Tailwind CSS, ESLint, Prettier, Vitest with React Testing Library.
4. Configure HashRouter, a configurable Vite base path for GitHub Pages, strict TypeScript and path aliases. Add .nvmrc and package.json engines. Pin dependency versions.
5. Create src/data/ (a typed data-access interface only), src/strings/ (central English strings), src/pages/, src/components/, src/lib/. Add a placeholder home page that reads its text from the strings file.
6. Add scripts: dev, build, lint, typecheck, test, format.
7. Add .gitignore, .env.example (VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY placeholders only), .github/pull_request_template.md, .github/workflows/ci.yml (install, lint, typecheck, test, build on every pull request).
8. Write README.md: clone, npm install, copy .env.example to .env, npm run dev, plus the branch and PR workflow.

## Do not
No Supabase code, no database, no auth, no routing beyond the placeholder page, no features from any other phase.

## Verify
Run npm run lint, npm run typecheck, npm run test, npm run build. Show the output. All must pass.

## Done when
- [ ] npm run dev serves the placeholder page
- [ ] lint, typecheck, test and build pass
- [ ] CI workflow file exists and is valid
- [ ] No .devcontainer folder exists

## Finish
Update docs/PROJECT_STATE.md, write the PR description, stop. Do not push or merge.