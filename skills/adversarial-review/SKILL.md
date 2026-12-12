---
name: adversarial-review
description: "Try to break a complex algorithm, business workflow, security boundary or release through concrete counterexamples. Use for adversarial acceptance, vulnerability research in owned systems, checking an implementation against its contracts, or a rollout readiness review. Not for an ordinary diff review or a known error."
---

# Adversarial Review

Look for a reachable case that breaks an important guarantee. Read-only unless I also ask for fixes.

## Method

1. Name the guarantees that matter and where each comes from: a contract, my decision, an ownership or
   access rule. Code and tests show what happens, not what was agreed. Do not invent requirements.
2. Trace the real entry point to the observable result. Try rule combinations, retries, concurrent
   actions, partial failure, restart, and a late or lost external response.
3. At every handoff between components, check that the next one will actually pick up the state left
   behind, and that a "ready" flag cannot be set on an incomplete result.
4. Use an independent expected result: a small reference solution, enumeration, or an invariant. A copy
   of the production formula proves nothing.

For a high-risk release or a disputed conclusion, use a reviewer with fresh context. Give it the
requirements and the code, not your conclusions. Scale the number of reviewers to the risk.

## Security

State who the attacker is and what they control. Separate three claims: the weakness exists, this actor
can reach it, and the result breaks something protected. An internal call or a scanner alert supports only
the first. Use synthetic data and disposable targets, with the smallest proof that shows the impact.

## Blockers and verdict

Call something a blocker only with a reachable scenario, existing guards checked, and either a
reproduction or an independent second confirmation. Otherwise report it as a risk or an evidence gap.

When I ask for a release or contract verdict, use one of:

- `NOT READY`: a proven contract violation, a confirmed blocker, or a material risk I have not accepted.
- `UNVERIFIED`: nothing proven broken, but required evidence is missing.
- `READY WITH ACCEPTED RISKS`: only risks I explicitly accepted remain.
- `READY`: all material guarantees are supported.

## Report

For each finding: what breaks, under which conditions, the consequence, how to reproduce it, and where to
fix it. Say what was not covered. No findings is a valid result. Findings do not need a minimum count.
If fixes are requested, check the original attack and the legitimate paths again afterwards.
