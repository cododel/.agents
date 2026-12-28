---
name: feature-closeout
description: "Use for requested feature acceptance («прими работу», «проведи приёмку»). Check the entire change against intent in both directions. Skip routine diff reviews and merges."
---

# Feature Closeout

1. **Recover the agreement.** Collect the requested outcome, acceptance criteria, constraints,
   exclusions and later decisions from the conversation, task and project docs. The code shows what
   was built. Ask only if a missing decision affects the verdict.
2. **Inspect the whole change.** Compare with the state before the task, including uncommitted and
   new files. Distinguish unrelated work and leave it alone.
3. **Get one independent review.** Give a read-only subagent the agreement and diff. Withhold your
   conclusions. Reuse a review of the same state and cover only gaps. If subagents are unavailable,
   do this pass yourself and say so.
   - Trace each agreed point from the initiating action to an observable result. Identify missing
     or unverified outcomes. Check relevant edge cases such as retries, duplicate or late payments,
     partial failure, restarts, permissions, data exposure, other clients and languages.
   - Trace every change back to an agreed point or a necessary implementation detail. Check that
     unrelated behavior still works. Flag extras even if they seem useful.
4. **Respect the assignment.** A check alone is read-only. When delivery or fixes are also requested,
   reproduce findings, fix confirmed issues within scope and recheck affected paths. Ask before
   changing agreed behavior.

Report in chat. Lead with the verdict and blockers. Say what changed, what remains unproven and
what only I can check, such as a live Telegram flow, real payment or physical device.
