---
name: feature-closeout
description: "Accept finished work against what was agreed: check every point, look for missed scenarios, fix confirmed defects and say what is left for the user. Use when asked for a closeout or acceptance («прими работу», «проведи приёмку»). Not for an ordinary diff review or a merge."
---

# Feature Closeout

A second pass after the work looks done. Its job is to find what the implementation and its tests missed.

1. **Collect the agreement.** List the agreed points, later changes and exclusions from this chat, the task
   or the project's docs. Code shows what was built, not what was agreed. If a missing point affects the
   verdict, ask me.
2. **Take the whole change.** Compare with the state before the task, including uncommitted and new files,
   not only the last commit. Leave unrelated work alone.
3. **Get one fresh look.** Give one read-only subagent the agreement and the diff, not your conclusions. It
   follows every point from the user's action to the visible result and looks for missed cases that apply:
   - going back, repeating an action, an expired button or an old link;
   - a payment that arrives late, twice or never, or a charge taken before the input is checked;
   - partial failure, a restart, and work the next step never picks up;
   - missing permission checks, and private data in links, logs or another user's session;
   - other languages, clients and existing users affected by the change.

   Then it goes the other way: every change in the diff must trace back to an agreed point or be a necessary
   part of one. It also checks that nearby behavior that worked before still works.

   If the same diff already had an independent review, reuse it and cover only the gaps. If subagents are
   unavailable, do this pass yourself and say so.
4. **Fix and recheck.** Reproduce each finding, fix what is confirmed and within the agreement, then rerun
   the affected checks. Ask me before changing agreed behavior. If I asked only for a check, change nothing.

## Report

Answer in chat, without a report file. Say first whether the work is accepted and what blocks it. Then list
what you fixed, which agreed points remain unproven, and what I need to check by hand, such as a real
payment, live Telegram or a device.
