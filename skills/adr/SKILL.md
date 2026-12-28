---
name: adr
description: "Record a significant architecture decision when requested or required by the project, or review existing ADRs. Skip routine choices and descriptions of current behavior."
---

# Architecture Decision Records

An ADR preserves what I chose and why, as of that date. Current rules belong in a
[contract](../contract-writer/SKILL.md).

## Record

- Write one only when I actually made the choice and the reason is known. Code, dependencies and commits
  show that something was built, not who decided it or why. If the reason is missing, ask or skip it;
  never reconstruct it.
- It is worth recording when reversal is expensive, the choice crosses a stable boundary, sets a
  precedent, or rejected alternatives would otherwise be forgotten.
- Write when requested or required by project rules for the agreed work.
  Otherwise suggest it. Reviews and plans are read-only.
- One decision per record; one paragraph can be enough. Search existing ADRs first.
- Keep the decision date separate from the recording date. If it is unknown, write `Unknown`.
- Follow the project's convention. Otherwise use `docs/adr/ADR-YYYYMMDD-<english-slug>.md` and the
  [template](assets/adr-template.md).

## Change

The reasoning in an accepted ADR is never rewritten, even after it is deprecated. Only status, links and
short dated notes may change. A new choice gets a new ADR, and the old one becomes `Superseded` with links
both ways. Use `Deprecated` when the area is gone without a successor.

## Review

Read-only. Check broken or one-way links, live ADRs that contradict each other, reasoning edited after
acceptance (check Git history), and records without a real reason. Code that differs from an ADR may be a
bug or an unrecorded decision: ask which. An important choice without an ADR is a question for me, not a defect.

## From an Issue

Keep the source Issue unless I ask to remove it. Before removing it, confirm the exact current text is in
a commit and record `Source issue at commit: <sha>:<path>` in the ADR. Do not commit just to satisfy this.
