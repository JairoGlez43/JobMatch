# JobMatch

An AI-powered job-search assistant. JobMatch discovers job listings, scores how
well each one matches your professional profile, and generates a resume tailored to
a specific role — so applying to many jobs stops being a manual, scattered mess.

> **Note:** This is a personal learning build. The concept and feature set are
> inspired by the JavaScript Mastery "JobMatch" tutorial, but the code here is my
> own implementation, written to understand each piece rather than to copy it.

## Status

In active development. See the roadmap for what's done and what's next.

## Features

- **Profile setup** — capture experience, skills, target role, and salary expectations.
- **AI profile extraction** — upload a base resume (PDF) and auto-fill the profile from it.
- **Job discovery** — pull relevant listings from a jobs API (Adzuna) and, optionally,
  authenticated sources via a cloud browser.
- **Match scoring** — an LLM parses each listing against your profile and ranks it by
  a match percentage, with a transparent breakdown of why.
- **Job inventory** — a filterable, sortable dashboard of matched jobs and their status.
- **Job detail** — per-role view with the full description, match breakdown, and apply links.
- **Resume tailoring** — generate a resume customized to a specific job description.
- **(Stretch / experimental) Assisted apply** — drive a real browser session to help
  complete application forms. Fragile by nature; built last, kept optional.

## Tech stack

| Area               | Choice                                | Why |
|--------------------|---------------------------------------|-----|
| Framework          | Next.js (App Router)                  | Full-stack React, server actions, one deploy |
| Language           | TypeScript                            | Type safety across a growing codebase |
| Styling            | Tailwind CSS + shadcn/ui              | Fast, consistent, token-driven UI |
| AI                 | OpenAI (GPT-4o class model)           | Match scoring, extraction, resume tailoring |
| Backend (BaaS)     | InsForge                              | Postgres DB, auth, and file storage in one |
| Jobs data          | Adzuna API                            | Job listings by role/location |
| Browser automation | Browserbase + Stagehand (optional)    | Authenticated discovery & assisted apply |
| Analytics          | PostHog                               | Usage and success-rate tracking |

## Architecture (high level)

```
app/          Routes and pages (App Router)
components/    Reusable UI (design-system components live here)
lib/           Business logic + service clients (no UI here)
types/         Shared TypeScript types
migrations/    Database schema changes
```

Data flow: UI components call functions in `lib/` -> those talk to InsForge (data/auth)
and to the AI/job APIs -> typed results (`types/`) render back in the UI. Business logic
never lives inside components.

## Getting started

### Prerequisites
- Node.js (LTS)
- Git
- Accounts/keys for the services below (all have free tiers)

### 1. Clone
```bash
git clone https://github.com/JairoGlez43/jobmatch.git
cd jobmatch
```

### 2. Install
```bash
npm install
```

### 3. Environment variables
Create a `.env.local` file in the project root:
```bash
# Backend (InsForge)
NEXT_PUBLIC_INSFORGE_URL=
NEXT_PUBLIC_INSFORGE_ANON_KEY=

# AI
OPENAI_API_KEY=

# Jobs data
ADZUNA_APP_ID=
ADZUNA_APP_KEY=

# Analytics (optional to start)
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=

# Browser automation (optional / stretch feature)
BROWSERBASE_API_KEY=
BROWSERBASE_PROJECT_ID=
```
> Never commit `.env.local`. It's already covered by `.gitignore`.

### 4. Run
```bash
npm run dev
```
Open http://localhost:3000.

## How it works (user flow)

1. Set up your profile (or upload a resume PDF to auto-fill it).
2. Search for jobs by target role and location.
3. JobMatch scores each result against your profile and saves strong matches.
4. Review matches in the dashboard; open any role for the full breakdown.
5. Generate a tailored resume for a role and apply via its link.

## Roadmap

- [ ] **Phase 0 — Foundation:** project setup, design tokens, base layout, auth, DB schema
- [ ] **Phase 1 — Profile:** profile UI, save logic, AI extraction from resume PDF
- [ ] **Phase 2 — Resume:** tailored resume PDF generation
- [ ] **Phase 3 — Discovery:** Adzuna search, match scoring, job inventory
- [ ] **Phase 4 — Detail & filters:** job detail page, filter/sort/pagination
- [ ] **Phase 5 — Dashboard & analytics:** dashboard, PostHog events
- [ ] **Phase 6 (stretch) — Assisted apply:** Browserbase/Stagehand, session recordings

## Learning notes

This repo is built to be understood, not just to run. Design decisions and lessons
are recorded as I go (see `context/` and `memory.md` from the AI workflow kit).

## Credits

Concept inspired by the JavaScript Mastery JobMatch tutorial. Implementation, bugs,
and detours are my own.

## License

[Choose one — e.g. MIT]