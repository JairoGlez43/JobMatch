# Library Docs (project-specific rules)

## Golden rule
Before writing code against any third-party library, confirm the current API from its
official docs (or its installed skill/MCP). Versions change; do not rely on memory.

## Per-library rules

### InsForge (BaaS — DB, auth, storage)
- Package: `@insforge/sdk` (`npm install @insforge/sdk`).
- Init: `createClient({ baseUrl, anonKey })`. Values come from
  `NEXT_PUBLIC_INSFORGE_URL` and `NEXT_PUBLIC_INSFORGE_ANON_KEY`.
- How we use it here: one shared client created in `lib/insforge.ts`; never call the
  SDK inline in a component/page — go through `lib/`.
- Auth methods: `auth.signUp({ email, password, name })`,
  `auth.signInWithPassword({ email, password })`, `auth.getCurrentUser()`,
  `auth.signOut()`, `auth.signInWithOAuth(provider, { redirectTo })`.
- Sessions: short-lived access token + refresh token stored by the SDK in an
  `httpOnly` cookie; the SDK refreshes automatically.
- Gotchas: OAuth `redirectTo` must be in the backend's allowed redirect URLs.
- Prefer the official InsForge Claude Code skill/MCP when available (agentic-native).
- Docs: https://docs.insforge.dev · SDK: https://github.com/InsForge/InsForge-sdk-js

### Tailwind CSS v4
- v4 uses CSS-first config: tokens are declared with `@theme` in `app/globals.css`,
  not a `tailwind.config.js`. Wire the ui-tokens.md values there.
- Version lock: stays on v4 (project scaffolded on it).

### shadcn/ui
- Read official docs before adding a component; use its CLI to add, then adapt to our tokens.
- Never introduce raw colors — map component styles to ui-tokens.md.

### OpenAI / Adzuna (later phases)
- Server-side ONLY. Keys are server env vars, never `NEXT_PUBLIC_*`, never in the client bundle.

## Version lock list
- Next.js 16.x, React 19.x, Tailwind v4 — do not upgrade without a decision recorded in memory.md.
