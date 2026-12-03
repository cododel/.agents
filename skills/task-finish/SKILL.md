---
name: task-finish
description: "Explicit local integration and closeout only. Verify readiness and integrate the linked worktree into its base without push. Excludes closeout alone and ordinary one-way merges."
---

# Task Finish

Finish the agreed task, then integrate its linked worktree locally.
Invoking this skill requests both stages for the current agreed task; it does not
request executing the workflow when merely creating, editing or discussing this skill.

1. Read [git-operations](../git-operations/SKILL.md) and its
   [Worktree integration route](../git-operations/references/worktree-integrate.md).
   Establish the route's linked-worktree gate, targets and ownership before repairs or
   integration. Preserve its blockers and authority boundaries; do not substitute a
   primary-checkout workflow or guess an unresolved base branch.
2. Run [feature-closeout](../feature-closeout/SKILL.md) for the agreed task.
   Proceed to step 3 only after `PREPARED` for the local handoff. If authorization, targets
   and prerequisites still hold, continue without waiting for a new request.
   The frozen final audit requires a separate explicit request.
3. Execute the Worktree integration route in its prescribed order, including its
   task-owned commits, synchronization and verification. Reuse still-valid closeout
   evidence under the owning procedures.

Do not push, deploy, delete branches/worktrees or rewrite history in this workflow.
Report closeout status and the integration route's result, including decisive checks,
final branch SHAs and any blocker. Claim completion only when both stages succeeded;
state that the result is local and unpushed.
