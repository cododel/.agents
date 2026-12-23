---
name: feature-brief
description: "Research a task and settle the open product or architecture choices with the user before implementation. Use when asked for a briefing or to work through open questions first («проведи брифинг», «согласуй развилки»). Not for a clear request or a routine implementation plan."
---

# Feature Brief

Research first, then ask, then write down what we agreed. A briefing does not change code.

1. **Research.** Trace the affected paths through the code, project docs and earlier decisions. For external
   services, read the current documentation. Do not ask me what the evidence can answer.
2. **Ask about real forks.** These are choices that change behavior, scope, risk, cost, data or lasting
   architecture. For each one give what you found, the workable options with their consequences, and your
   recommendation. Ask related questions together, and hold back any that depend on an earlier answer. When
   a choice is easier to judge by seeing it, show a mockup, sample text or throwaway prototype outside the
   project code. If there are no forks, say so and move on.
3. **Raise what I missed.** Consider failure and retry, existing users and data, permissions, money and
   limits. Mention only what matters for this task.
4. **Write the agreement.** Numbered points with an observable "done when", then what is out of scope. Mark
   assumptions I have not confirmed: your recommendation or my silence is not a decision. The same list is
   used later by [feature-closeout](../feature-closeout/SKILL.md).

Use the planning mode and question tool if they are available, otherwise ask in chat. Do not create a
separate brief file unless I ask. If I already asked for the implementation, start once the forks are
settled. Otherwise wait for my go-ahead.
