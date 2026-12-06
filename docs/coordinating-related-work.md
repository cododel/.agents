# One conversation, several child chats

The coordinating chat holds the product discussion and roadmap. Each child chat independently completes an agreed stage while the operator and coordinator discuss the next one. The operator can visit either chat. Detailed investigations and execution history stay with the executor. Findings affecting decisions or acceptance return to the coordinator.

## Refine and launch stages

The operator states the compound task. The coordinator investigates the project and uses [feature brief](../skills/feature-brief/SKILL.md) for unresolved material requirements or architectural choices. The roadmap identifies independent stages, dependencies and shared decisions that could require rework. Refine the nearest stages first and adapt the remaining roadmap as evidence changes within the agreed objective.

Under the [delegation mandate](../AGENTS.md#delegation), an approved assignment starts when its dependencies permit execution. The coordinator prepares it from the current agreement, clarifying superseded alternatives and open questions where the inherited history could be misread. Forking and workspace preparation follow Delegation and [Git operations](../skills/git-operations/SKILL.md).

A dependent stage can be discussed before its prerequisite is implemented. Verify the required code is present before dependent execution. The fork inherits discussion, while necessary uncommitted changes may still exist only in the original checkout. Worktrees isolate edits and may share databases, ports and other runtime resources.

For example, UI acceptance needs an executor with working browser access. Having the coordinator click through the UI while a child checks each result turns a stage into tightly coupled shared execution. Resolve the executor's capability blocker under Delegation instead; acceptance and integration remain coordinator responsibilities.

## Share findings and decisions

Research into session renewal, for example, may inform both an account-module refactor and a passkey specification. Findings can be shared before the operator chooses ownership of renewal. Implementation independent of that choice continues while dependent actions wait.

Children can report results, checks and blockers directly to the coordinator. Decisions outside the agreed implementation freedom go directly to the operator. Subsequent discussions are outside the history inherited at the fork, so the chat receiving a decision or finding affecting other stages reports it and its source. The coordinator checks it against the current agreement, preserves its status as fact, hypothesis, recommendation or operator decision, and forwards it to affected executors.

A finding conflicting with the assignment remains available as evidence. Its proposed consequences await the operator's decision. Track an already-raised question instead of asking it again. Update affected assignments from agreed decisions.

## Keep work resumable

Communication uses the authorization passed with the assignment. If delivery is unavailable, identify the undelivered report to the operator. On resumption or a progress-refresh request, the coordinator reconciles relevant child-chat results with the roadmap and repository. Background results become visible through delivered events or an explicit check.

Use an existing plan and [task journal](../skills/task-journal/SKILL.md) under that skill's creation conditions. The coordinator owns shared records and supplies their resolved paths. Git-ignored records stay in their original checkout. A distinct child task may keep its own journal under the same conditions.

## Accept and integrate results

The coordinator reviews the diff and evidence against the assignment and returns confirmed in-scope defects for repair, normally to the original executor. The operator may accept a stage directly. Acceptance applies to the reviewed state and agreed assignment. After changes, reassess only affected conclusions.

Distinguish finished implementation, acceptance and verified integration. An accepted result may still exist only in its branch. One explicit authorization for local integration into a specified task branch covers accepted stages throughout the task. Git operations owns the merge procedure. [Testing evidence](../skills/testing-evidence/SKILL.md) governs affected verification and evidence reuse.

At the overall handoff, check the combined result against the original task and subsequent operator decisions. Use [feature closeout](../skills/feature-closeout/SKILL.md) when requested or when material completion uncertainty remains. Its separate-context requirements govern independent review. Knowledge of the assignment helps the coordinator assess intent.

For bounded lookups or independent checks, a subagent may suffice. A child chat is useful when inherited decisions, direct operator interaction or continued discussion in the main chat matter.
