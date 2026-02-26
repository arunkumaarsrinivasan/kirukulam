# AGENTS.md

## Cursor Cloud specific instructions

This is a Next.js 15 portfolio site (App Router + Turbopack). Node 20.18.0 is required (`.nvmrc`).

### Quick reference

| Action | Command |
|--------|---------|
| Dev server | `NODE_OPTIONS=--no-deprecation npx next dev --turbopack -p 3000` |
| Lint | `npm run lint` |
| Build | `npm run build` |

### Gotchas

- The `package.json` `dev`/`build`/`start` scripts use `set NODE_OPTIONS=...` which is **Windows-only** syntax. On Linux, run the dev server directly with `NODE_OPTIONS=--no-deprecation npx next dev --turbopack` instead of `npm run dev`.
- A `.env.local` file with placeholder Supabase values is needed to prevent module-level crashes in `src/lib/supabase.ts` (the client is created with `!` non-null assertions). Without valid credentials, Supabase-dependent routes (`/api/contact`, `/api/analytics`, `/api/admin/contacts`) will fail at request time, but the rest of the site works fine.
- Arcjet (`ARCJET_KEY`), Notion, and GitHub integrations are optional and degrade gracefully when env vars are absent.
- There are no automated tests in this repo; `npm run lint` (ESLint) is the only code-quality check.
