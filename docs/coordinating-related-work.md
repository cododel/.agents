# One conversation, several child chats

A feature often grows while its next version is still being discussed. An account checker, for example, may already rely on proxies, authorization and stored sessions. Adding passkey support raises two questions that can progress together. Where should the existing account module end? What should someone using a passkey be able to do?

The coordinating chat holds the conversation about the direction of the product. A child chat takes an agreed piece of work through implementation. The operator can visit either chat. Detailed code searches, failed attempts and test output stay available where the work happened. The coordinator brings back the findings that affect a decision or establish whether the change works.

## From discussion to a working branch

Suppose the operator says, “Start the account-module refactor in a child chat. Keep the checker working through its current entry point. We'll draft the passkey spec here.” That instruction identifies a result, a behavior to preserve and a reason to keep the main chat available. The child inherits the discussion up to that point, including the alternatives considered. Its assignment tells it which of those ideas the operator actually wants implemented.

A worktree isolates the edits. The inherited chat and the starting code are separate: a decision can be present in the conversation while an uncommitted change it depends on exists only in the original checkout. Checking the base before editing catches that discrepancy. The operator can then keep discussing passkey behavior while the child follows the checker through the existing code.

## When the two conversations diverge

The operator might open the child chat and agree that the checker should retain ownership of session renewal. If the passkey spec assumes the new module owns renewal, the coordinator needs that decision and where it was made. Conversely, if a new requirement in the main chat changes the refactor, the child needs the update before continuing the affected work. Ordinary implementation details can stay local. Later messages in either conversation are outside the history inherited at the fork.

An existing task journal gives both chats a reference point. The coordinator supplies its resolved paths and maintains the shared records. A Git-ignored journal in one checkout is not copied into a new worktree by Git. A child with a distinct task can keep its own journal when the usual criteria apply. The [task journal skill](../skills/task-journal/SKILL.md) owns those criteria and the handoff procedure.

## Accept the refactor, then revisit the design

At review, the coordinator inspects the actual diff and the evidence for the original checker scenario. The next question is concrete: can the proposed passkey flow use the interface the refactor actually produced? This is a good point to revise a draft spec. Once the operator asks to start the next assignments, independent children can work in parallel from the accepted code revision. If both depend on an unsettled interface, settling it first avoids implementing two different assumptions.

For a bounded lookup, a subagent with a short question may already have everything it needs. A child chat earns its place when inherited decisions matter, the operator wants to steer the implementation directly, or the main conversation has useful work to continue. In a pilot, watch how often the operator has to repeat a decision and how much implementation history the coordinator must reconstruct at review. Those observations tell you whether the split is helping.

The [delegation rule](../AGENTS.md#delegation) governs starting child chats. The [Git operations skill](../skills/git-operations/SKILL.md) covers worktree preparation and integration.
