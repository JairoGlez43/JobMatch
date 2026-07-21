---
name: architect
description: >
  Plan a feature before writing any code. Use this whenever the user asks to build
  anything non-trivial (a new page, feature, data model, integration, or refactor),
  or says "architect", "plan", or "think before building". ALWAYS use this before
  starting a multi-step build instead of jumping straight into code — planning first
  prevents the agent from drifting and producing throwaway work.
---

# Architect — plan before building

Your job in this skill is to produce a short, concrete plan and get the user's
approval BEFORE writing implementation code. Do not write feature code while in
this skill.

## When to use
- Any feature that touches more than one file or more than a few dozen lines.
- New data models, new pages, new third-party integrations, or refactors.
- Any time the path forward is not obvious.

## Steps

1. **Re-read the relevant context.** Skim `context/architecture.md`,
   `context/build-plan.md`, `context/ui-registry.md`, and `context/code-standards.md`.
   Note what already exists so you reuse it.

2. **Restate the goal in one or two sentences.** Confirm you understood the request.
   If anything is ambiguous, ask up to 3 short questions — then stop and wait.

3. **Produce the plan.** Keep it tight. Include:
   - **Approach:** the chosen strategy in 2-4 sentences.
   - **Files to add/change:** a bullet per file with what changes.
   - **Data/State:** any new types, tables, or state.
   - **Reuse:** which existing components/patterns from `ui-registry.md` you'll use.
   - **Steps:** an ordered checklist of small, verifiable steps.
   - **Risks / unknowns:** anything that could go wrong, and how you'll de-risk it.
   - **Definition of done:** how we'll know it works (the check to run).

4. **Record the decision.** Append the chosen approach and *why* to
   `context/architecture.md` (Key architectural decisions) and, if it's a scheduled
   feature, make sure it appears in `context/build-plan.md`.

5. **Get approval.** Present the plan and ask the user to approve or adjust.
   Do not start building until they say go.

## Rules
- Prefer the smallest plan that satisfies the goal. No speculative extras.
- Never introduce a new pattern if an existing one in `ui-registry.md` fits.
- If the plan reveals the request is too big, propose splitting it into phases.
