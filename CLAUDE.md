# Project Operating Manual

<!--
  This file is read AUTOMATICALLY by Claude Code at the start of every session.
  It is the single source of truth for how the agent must behave in THIS project.
  Keep it short. Details live in the /context files and in the skills.

  PORTABILITY NOTE: If you later use another agent (Cursor, Codex, etc.), create an
  AGENTS.md with this same content and make CLAUDE.md contain only the line: @AGENTS.md
-->

## Read Before Anything Else

Before writing or changing ANY code, read these files in this exact order.
They are small on purpose — read all of them.

1. context/project-overview.md   — what we are building and why
2. context/architecture.md       — how the system is structured
3. context/ui-tokens.md          — design tokens (the only allowed colors/spacing)
4. context/ui-rules.md           — UI/UX rules
5. context/ui-registry.md        — components that already exist (reuse, don't rebuild)
6. context/code-standards.md     — coding conventions
7. context/library-docs.md       — project-specific rules for third-party libraries
8. context/build-plan.md         — the ordered plan of features to build
9. context/progress-tracker.md   — what is done, in progress, and next

## Rules That Never Change

- Use ONLY the design tokens in `context/ui-tokens.md`. Never hardcode hex colors,
  raw Tailwind color classes, or magic numbers for spacing/typography.
- Reuse before you rebuild. Check `context/ui-registry.md` first. If a component
  exists, use it. If you change or add one, update the registry in the same change.
- After every completed feature, update `context/progress-tracker.md`
  (and `context/ui-registry.md` if UI changed). This is not optional.
- Before using any third-party library, first read its official docs (use its
  installed skill or MCP if available), THEN read `context/library-docs.md`
  for the rules specific to this project. Do not guess an API from memory.
- STOP rule: if the same problem is still broken after ONE corrective attempt,
  do not keep trying variations. Stop and run the `recover` skill.
- Never invent facts, file paths, or APIs. If unsure, say so and verify.

## The Loop (how to work here)

1. Plan complex features first with the `architect` skill.
2. Build in small, verifiable steps.
3. After a new/changed UI component, run the `imprint` skill to record the pattern.
4. Before calling something "done" or demoing, run the `review` skill.
5. If something breaks and one fix does not solve it, run the `recover` skill.
6. Update `progress-tracker.md` after each feature.
7. For work spanning multiple sessions, use the `remember` skill to save/restore state.

## Available Skills

Skills live in `.claude/skills/`. Each has its own SKILL.md that says when to use it.

- `architect` — plan before building anything non-trivial. Think first.
- `imprint`   — after adding/changing a UI component. Capture the pattern.
- `review`    — before a demo, a merge, or when something feels off.
- `recover`   — when something breaks and one corrective attempt did not fix it.
- `remember`  — save context before ending, restore it when resuming a big feature.

## Memory

Durable cross-session notes live in `memory.md` at the project root.
The `remember` skill reads and writes it. You may read it any time for context.
