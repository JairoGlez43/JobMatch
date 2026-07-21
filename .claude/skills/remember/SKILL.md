---
name: remember
description: >
  Save or restore working context across sessions for features that span more than
  one sitting. Use "remember save" before ending a session or when a feature isn't
  finished; use "remember restore" when returning to a multi-session feature. Also
  trigger when the user says "remember", "save context", "where were we", or "pick up
  where we left off". Always save before stopping mid-feature so the next session
  resumes cleanly instead of re-deriving everything.
---

# Remember — cross-session continuity

Two modes: `save` (write a snapshot) and `restore` (read it back and re-orient).
The snapshot lives in `memory.md` under "Snapshot for resuming a multi-session
feature", plus the ongoing state in `context/progress-tracker.md`.

## remember save
Run before ending a session on an unfinished feature.

1. **Summarize the current feature** in a few lines: goal, chosen approach.
2. **Capture exact state:**
   - What is DONE (files changed, what works).
   - What is IN PROGRESS and the very next step to take.
   - Any blocker, open question, or decision still pending.
   - Current branch / any uncommitted work.
3. **Write it** to the "Snapshot" section of `memory.md`, replacing the old snapshot.
   Also update `context/progress-tracker.md` (In progress / Next up / Notes).
4. **Record durable decisions** made this session into `memory.md` (Decisions log).
5. Confirm to the user what was saved and what the first step will be next time.

## remember restore
Run when resuming a multi-session feature.

1. **Read** the "Snapshot" section of `memory.md` and `context/progress-tracker.md`.
2. **Read** any decisions in `memory.md` relevant to this feature.
3. **Re-orient:** restate the goal, what's done, and the exact next step.
4. **Sanity-check reality vs. notes:** glance at the actual files/branch to confirm
   the snapshot still matches the codebase (things may have changed). Flag any drift.
5. Propose resuming from the recorded next step and wait for the user's go-ahead.

## Rules
- Keep snapshots short and factual — enough to resume, not a full diary.
- The snapshot is single-slot: overwrite it each save so it never goes stale.
- If restore finds the notes no longer match the code, trust the code and say so.
