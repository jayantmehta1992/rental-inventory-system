# Project state

## What exists

- Project-specific Copilot instructions.
- A development-container definition and initial repository environment files.
- The application and database schema have not been scaffolded yet.

## Decisions and assumptions

- The dev container uses the Node 24 LTS image line and Docker outside of Docker for local Supabase containers.
- The Supabase URL and anon key are the only environment variables documented so far; `.env.example` contains placeholders only.
- Project setup commands are intentionally not configured yet.

## Known issues

- There is no application code, dependency manifest, Supabase configuration, or migration set yet.
- No remote `main` branch was available when this environment-only branch was created.

## Next steps

- Reopen the project in the dev container.
- Define the project bootstrap commands and scaffold the application in the next implementation step.
