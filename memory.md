# Project Memory

<!-- Durable, cross-session memory. The `remember` skill reads and writes this file.
     Unlike progress-tracker.md (short-term "where are we"), this holds long-lived
     facts, decisions, and gotchas that should survive across many sessions.
     Keep entries short. Prune what is no longer true. -->

## Decisions log (what we chose and WHY)
<!-- The most valuable section. Stops old debates from restarting. -->
- [YYYY-MM-DD] [Decision] — [Why]. e.g. "Chose Server Actions over a REST API — simpler for our size."

## Hard-won lessons / gotchas
- [e.g. "Library X's date picker breaks in Safari; we use Y instead."]

## Conventions the team follows (beyond code-standards.md)
- [e.g. "Feature branches named feat/<short-name>."]

## Open questions / things to decide later
- [ ]

## Snapshot for resuming a multi-session feature
<!-- The `remember save` skill writes a detailed snapshot here; `remember restore`
     reads it. Leave this section for the skill to manage. -->
(none yet)
