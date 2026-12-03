---
name: task-journal
description: "Preserve the current agreed task separately from working state when agreed acceptance is split across decisions, when pausing or handing off would lose material context, or when the operator requests a record."
---

# Task Journal

Own the storage and maintenance procedure for one task's working memory. The records preserve the
current agreed target across context changes; they are not product contracts or new authorization.

## When to start a journal

Create the journal on operator request. Otherwise, start one without asking as soon as either
condition applies. Update the existing journal if the task already has one.

- **Acceptance is split across decisions.** Establishing what counts as complete requires combining
  the original request with later operator decisions, and no single current source captures the
  agreed result in full. Record it when the decision is made, even just before final verification.
  A complete replacement request already supplies that source.
- **A pause, handoff, or expected context loss would interrupt unfinished work.** Before the
  interruption, record any material decision, verification result, or open question needed to
  resume that cannot be recovered from the task description, current changes, and existing plan.

Briefing, duration, and counts of messages, files, steps, or subtasks do not trigger a journal on
their own.

## Location and ownership

Use the current checkout's `.tmp/tasks/<task-id>/task.md` and `state.md`. Choose a unique descriptive
ID; inspect an existing directory before reusing it and never overwrite another task. Exclude
`/.tmp/` from Git, adding the scoped ignore entry when absent under this policy. Do not stage records.
When project writes are unavailable, disclose one stable OS-temp directory keyed by checkout/task.
Pass exact resolved paths to delegates; do not infer a sibling checkout's records.

The agent creates and maintains both files without repeated approval. File ownership does not grant
permission to change agreed requirements or perform gated actions. Keep secrets and large logs out.
For a resumed legacy journal, transfer only that task's established information and preserve the old
source until the new records are checked. Do not bulk-migrate old journals or briefs.

## Two distinct records

Use `assets/task-template.md` for `task.md` and `assets/journal-template.md` for `state.md`; omit empty
sections and keep only useful detail.

- `task.md`: current agreed objective and motivation, observable behavior, material constraints,
  non-goals, acceptance criteria, and compact confirmed requirement changes with decision provenance.
  Clearly separate agreed content from unresolved proposals while briefing.
- `state.md`: current target/phase, implemented state, verification evidence and limitations,
  material assumptions/questions, active assignments, and next actions. Reference acceptance criteria
  in `task.md` rather than copying them.

Record established operator instructions and choices with their decision source; distinguish
agent interpretations and unresolved proposals. Recording or summarizing a discussion does not
establish additional agreement or authority. Do not request separate approval merely to transcribe
an established decision. Preserve the latest established target, including explicit changes,
rather than the first wording or the implementation's latest summary.

## Updates and resumption

Keep enough state to resume: established results and evidence, remaining gaps, blockers and the next
useful step. Link an existing plan rather than copying it. When the approach affects acceptance or
handoff, record its material rationale and any incomplete guarantees. No fixed outcome schema,
forecast, stage decomposition or separate planning exercise is required.

Update at meaningful changes, not after every tool call:

- Confirmed requirement changes update only affected criteria in `task.md`, with a short note of what
  changed and its decision source. Proposals remain separate until resolved; unchanged agreement stands.
- Implementation findings update `state.md`; they do not authorize weaker acceptance or new invariants.
- Changes to requirements, code, or environment mark only dependent evidence/assignments stale.
- Before a handoff or context boundary, refresh state, evidence pointers, and next actions.

After resuming, read both files and verify the live checkout and relevant runtime state. Records are
reminders, not proof that code, tests, or authorization remain current. Reconcile discrepancies with
surviving operator decisions; ask only about a missing material decision.

Keep records compact by replacing obsolete progress and resolved questions, not by deleting agreed
criteria. Preserve only rejected approaches needed to prevent repeating a significant mistake.
No transcript, duplicate implementation plan, or mandatory line/token quota is needed.

When several dependent steps are difficult to follow, use an available `update_plan` as a short
view of the active stage and next actions. It is optional for atomic work and cannot replace the
records' requirements or evidence. Update at material changes, not every tool call; reconcile after
resumption. No detailed duplicate plan or replacement infrastructure is needed when unavailable.
Completed step counts are not a completion percentage.

## Delegation and completion

Give delegates relevant requirements, constraints, sources, and acceptance references. Keep primary
record ownership with the coordinating agent; delegates return evidence without concurrently rewriting
these files. Record assignments only while useful.

At closeout, compare the current agreed criteria with implementation and verification, recording
supported, failed, and unverified outcomes in `state.md`. Do not force closeout or independent review
solely because records exist. Keep the files across responses and completion for resumption/operator
inspection; do not automatically delete, commit, or promote them to project documentation.
