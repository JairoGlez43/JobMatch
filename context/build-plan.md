# Build Plan

## Guiding principle
Ship the smallest thing that works, then improve. Each phase should be demoable.
Do phases 0–5 solidly before touching Phase 6 (assisted apply) — it is the most
fragile part and learning it first only frustrates.

## Phase 0 — Foundation
- [x] Project scaffolding (Next.js 16, React 19, Tailwind v4)
- [ ] Design tokens wired up (ui-tokens.md -> globals.css) + base layout replacing the starter page
- [ ] Auth (sign up / log in / log out) via InsForge
- [ ] Data layer + first table/schema (users/profile) in InsForge

## Phase 1 — Profile (the main entry point)
- [ ] Profile UI: experience, skills, target role, salary expectations
- [ ] Save/load profile logic (through lib/, backed by InsForge)
- [ ] AI extraction: upload a base resume (PDF) and auto-fill the profile from it

## Phase 2 — Resume tailoring
- [ ] Generate a resume tailored to a specific job description (server-side AI)
- [ ] Export/download as PDF

## Phase 3 — Discovery & scoring
- [ ] Adzuna job search by role/location
- [ ] LLM match scoring vs profile, with a transparent breakdown
- [ ] Save strong matches (job inventory)

## Phase 4 — Detail & filters
- [ ] Job detail page (full description, match breakdown, apply link)
- [ ] Filter / sort / pagination on the inventory

## Phase 5 — Dashboard & analytics
- [ ] Dashboard view of matched jobs and status
- [ ] PostHog events (usage + success-rate tracking)

## Phase 6 (stretch / experimental) — Assisted apply
- [ ] Browserbase + Stagehand to help complete application forms
- [ ] Session recordings. Fragile by nature; optional.

<!-- When you start a feature, the architect skill writes its step-by-step plan.
     When you finish one, tick it here AND update progress-tracker.md. -->
