---
name: task-journal
description: "Keep a task's agreed requirements and progress in files. Use when I ask for a journal, or right before handing unfinished work to another agent or session when decisions would otherwise be lost. Task length alone is not a reason."
---

# Task Journal

Store two files in the current checkout, ignored by Git: `.tmp/tasks/<task-id>/task.md` and `state.md`.
Add `/.tmp/` to the ignore list if it is missing. Reuse the task's existing journal.

- **`task.md` is what we agreed:** goal and reason, required behavior, limits, non-goals, acceptance
  criteria, and changes I confirmed with where I confirmed them. Keep open proposals in a separate section.
- **`state.md` is where the work stands:** branch and revision, what is done, what was checked and the
  result, open questions, next step. Refer to criteria in `task.md` instead of copying them.

Rules:

- Only my decisions change `task.md`. Findings and progress never loosen it.
- Update when a decision or an important result appears, not after every step. Replace outdated progress
  instead of keeping a diary.
- No secrets or large logs.
- With several agents, one owns the files and the others report to it. Give them the full paths.
- On resuming, read both files and check them against the actual checkout. A journal is a reminder, not
  proof that code or tests are still in that state.
- Leave the files in place when the task is done. Do not commit them.
