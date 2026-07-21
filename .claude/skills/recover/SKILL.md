---
name: recover
description: >
  Structured recovery when something is broken and one corrective attempt did NOT
  fix it. Use this the moment you hit the STOP rule — the same error persists after
  one fix — or when the user says "recover", "it's still broken", or "stop guessing".
  Always switch to this instead of trying more random variations; repeated blind
  attempts usually make things worse and waste the session.
---

# Recover — stop guessing, diagnose properly

You are here because a fix did not work. Do NOT try another quick variation. Slow
down and diagnose from evidence.

## When to use
- The same problem persists after ONE corrective attempt.
- You're about to try a third random change hoping it works.

## Steps

1. **STOP editing.** No more speculative changes until you understand the cause.

2. **State the symptom precisely.** What is the exact error / wrong behavior?
   Copy the real error message. What did you expect vs. what happened?

3. **Gather evidence, don't assume:**
   - Read the actual error/stack trace fully.
   - Check the official docs (skill/MCP/web) for the API involved — you may be
     using a stale or wrong signature.
   - Re-read the relevant `context/` file (architecture, library-docs, code-standards).
   - Reproduce the problem in the smallest possible case.

4. **Form 2-3 hypotheses** for the root cause. Rank them by likelihood.

5. **Test the top hypothesis with ONE targeted change.** If it disproves the
   hypothesis, revert it and try the next. Change one variable at a time.

6. **If still stuck after this pass:** consider reverting to the last known-good
   state (git) rather than layering more changes on a broken base. Present the
   situation and options to the user honestly instead of thrashing.

7. **Record the fix.** Once solved, add the cause + fix to `memory.md`
   (Hard-won lessons) so it never costs a session again.

## Rules
- One change at a time. Always know what you're testing and why.
- Reverting is not failure; it is often the fastest path forward.
- Never claim it's fixed without reproducing the success.
