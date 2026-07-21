---
name: review
description: >
  Do a rigorous self-review of recent work before a demo, a merge, or whenever
  something "feels off". Use this when the user says "review", "check this", "is
  this ready", or before declaring a feature done. Always run a review before
  calling work finished — a fresh critical pass catches drift, half-done states,
  and broken conventions that are cheaper to fix now than later.
---

# Review — verify before you ship

Your job is to critically inspect the recent changes as if you were a careful
senior engineer seeing them for the first time. Be honest; find real problems.

## When to use
- Before a demo or merge.
- Before marking anything "done" in `progress-tracker.md`.
- When output quality dropped or something feels wrong.

## Steps

1. **List what changed** in this session (files and features).

2. **Check against the project's own rules:**
   - Tokens: no hardcoded hex/px; only `context/ui-tokens.md` values.
   - Registry: new/changed components are recorded in `context/ui-registry.md`.
   - Standards: matches `context/code-standards.md` (naming, no `any`, logic out of UI).
   - UI rules: loading/empty/error/focus states present where relevant.
   - Libraries: third-party APIs match current official docs, not guessed.

3. **Check correctness & completeness:**
   - Does it actually meet the feature's Definition of Done?
   - Any half-implemented paths, TODOs, dead code, or unhandled errors?
   - Edge cases: empty data, long input, slow network, unauthorized user.

4. **Run the checks** the project defines as "clean" (lint, typecheck, build/tests
   if available). Report pass/fail honestly. Do not claim success without checking.

5. **Report findings** as a short list, grouped: 🔴 must-fix, 🟡 should-fix,
   🟢 nice-to-have. Propose fixes. Fix the 🔴 items (each fix is a small step).

6. **Update state:** once clean, update `context/progress-tracker.md`
   (and `ui-registry.md` if needed).

## Rules
- Do not rubber-stamp. If you find nothing wrong, say specifically what you checked.
- If a fix triggers the STOP rule (one failed attempt), switch to the `recover` skill.
