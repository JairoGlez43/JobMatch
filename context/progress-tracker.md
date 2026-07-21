# Progress Tracker

## Current status
Last updated: 2026-07-21
Currently working on: Phase 0 — Foundation (setting up context + heading toward auth)

## Done
- [2026-07-21] Project scaffolding — Next.js 16.2, React 19, Tailwind v4 installed and running.
- [2026-07-21] AI workflow kit installed; skills moved to `.claude/skills/` (root).
- [2026-07-21] `context/` files filled with the real JobMatch vision (from README).

## In progress
- Phase 0 foundation — next: wire ui-tokens into `app/globals.css`, replace the starter
  `page.tsx` with a real base layout, then InsForge auth.

## Next up
- Install/configure InsForge (account, keys, `.env.local`, `lib/insforge.ts` client).
- Auth: sign up / log in / log out.
- First table/schema (user profile) in InsForge.

## Known issues / debt
- `app/page.tsx` is still create-next-app boilerplate with hardcoded colors (violates
  ui-tokens rule) — to be replaced.
- ui-tokens are a STARTER set; refine as the design matures.
- InsForge official skill/MCP not yet installed (planned).

## Notes for next session
- Design tokens are defined in ui-tokens.md but NOT yet wired into globals.css.
- Working in "hint mode": guide the user to implement/understand, don't hand over full solutions.
