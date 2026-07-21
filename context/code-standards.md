# Code Standards

## Naming
- Files: kebab-case (`job-list.tsx`, `insforge.ts`). React components: PascalCase.
- Variables/functions: camelCase; booleans start with `is`/`has`/`should`.
- Types/interfaces: PascalCase, no `I` prefix.

## Structure
- One component per file.
- No business logic in UI components — put it in `lib/`.
- All data/service access goes through `lib/`, never inline in a page/component.
- Keep functions small and single-purpose.

## Types
- No `any`. Prefer explicit types. Share cross-file types via `types/`.
- Validate external data (InsForge/OpenAI/Adzuna responses) at the boundary before trusting it.

## Errors
- Handle the error path explicitly; never swallow errors silently.
- User-facing messages are friendly; logs are detailed.
- InsForge SDK returns `{ data, error }` — always check `error` before using `data`.

## Server vs client
- Secrets never reach the client. Only `NEXT_PUBLIC_*` values may be used in client code.
- AI/job-API calls run on the server (route handlers / server actions).

## Comments
- Comment WHY, not WHAT. Code should be self-explanatory otherwise.

## Tooling / definition of "clean"
- Must pass `npm run lint` and typecheck before a feature is "done".

## Anti-patterns (do NOT do)
- No copy-pasting a component instead of reusing one from ui-registry.md.
- No inline hex colors or magic numbers — use ui-tokens.md.
- No SDK/API calls inline in components.
