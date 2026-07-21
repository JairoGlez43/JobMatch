---
name: imprint
description: >
  Record a new or changed UI component/pattern into context/ui-registry.md so it
  gets reused instead of rebuilt. Use this IMMEDIATELY after creating or modifying
  any reusable UI component, or when the user says "imprint" or "capture this
  pattern". Always run this after UI work — skipping it is how the codebase drifts
  into duplicated, inconsistent components.
---

# Imprint — capture the pattern

Your job is to keep `context/ui-registry.md` a truthful, current inventory of the
project's reusable UI, so future work reuses instead of duplicating.

## When to use
- Right after you add a new reusable component.
- Right after you meaningfully change an existing component's API or behavior.
- After establishing a reusable layout/pattern (e.g. "list + filter bar").

## Steps

1. **Identify what's reusable.** A one-off bit of markup is not registry-worthy.
   A component or pattern other features will use IS.

2. **Update `context/ui-registry.md`:**
   - Add or edit the component's row: name, file path, purpose, key props/notes.
   - If it's a layout/pattern, add it under Patterns with a pointer to the file.
   - If it replaces something, move the old entry to Deprecated.

3. **Verify consistency:**
   - The component uses ONLY tokens from `context/ui-tokens.md` (no raw hex/px).
   - It follows `context/ui-rules.md` (has loading/empty/error/focus states as relevant).
   - If it needed a token that didn't exist, you added that token to `ui-tokens.md`.

4. **Keep it short.** The registry is a lookup table, not documentation. One line
   of notes per component is usually enough.

## Rules
- Do not invent props the component doesn't have — record it as it truly is.
- If you find you just built something that already existed, stop, delete the
  duplicate, and use the existing one; note the near-miss so it doesn't recur.
