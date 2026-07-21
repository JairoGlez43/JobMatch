# Architecture

## Stack
- Language: TypeScript
- Framework: Next.js 16 (App Router), React 19
- Styling: Tailwind CSS v4 + shadcn/ui (token-driven — see ui-tokens.md)
- Backend / data: InsForge (BaaS) — Postgres DB, auth, and file storage in one
- Auth: InsForge email/password (+ OAuth later if needed)
- AI: OpenAI (GPT-4o class) — match scoring, resume extraction, resume tailoring
- Jobs data: Adzuna API
- Browser automation (stretch/optional): Browserbase + Stagehand
- Analytics: PostHog

## Folder structure (where things go)
- `app/`         — routes / pages (App Router), route handlers, server actions
- `components/`  — reusable UI components (MUST mirror in ui-registry.md)
- `lib/`         — helpers, service clients (InsForge, OpenAI, Adzuna), business logic. NO UI here.
- `types/`       — shared TypeScript types
- `migrations/`  — InsForge/DB schema changes (kept in the repo for a record)

## Data flow (how a request moves through the system)
1. A UI component (in `app/` or `components/`) calls a function in `lib/`.
2. That function talks to the data/auth layer (InsForge) or an external API (OpenAI, Adzuna).
3. External data is validated at the boundary and typed via `types/`.
4. Typed results render back in the UI. Business logic never lives inside components.

## Key architectural decisions (and WHY)
- InsForge as BaaS — DB + auth + storage in one service, no server to run/deploy. Fits a solo learning build.
- Secrets stay server-side. `NEXT_PUBLIC_*` env vars are the ONLY ones exposed to the
  browser (InsForge URL + anon key). OpenAI/Adzuna keys are server-only and never prefixed `NEXT_PUBLIC_`.
- AI calls (OpenAI) run on the server (route handlers / server actions), never from the client — protects the API key.

## Non-negotiable boundaries
- No business logic inside UI components.
- All data/service access goes through `lib/`, never inline in a page/component.
- No secret key ever reaches the client bundle.
