---
name: testing-evidence
description: "Traps that make a green test prove nothing. Use when designing or reviewing tests for money, access, persistence, concurrency or lifecycle behavior, judging whether a test or an old green result proves a claim, or deciding whether to keep or delete tests. Not needed for running routine checks."
---

# Testing Evidence

Ask what realistic defect the test would catch, and whether production code or the test setup produces
the asserted result.

## False proof

- **The fake does the work.** If a payment callback fake sets `PAID`, the test does not prove production
  performs that transition. The fake supplies input; production changes the state.
- **The fake always picks the right row.** It cannot prove database locking, uniqueness or rollback. Use a
  disposable real database or narrow the claim.
- **The failure happens at the wrong moment.** Raising on method entry does not test a failed flush or
  commit, or an acknowledgement lost after a successful commit. Fail at the phase in question.
- **The raising stub is swallowed.** If production catches the exception, "must not be called" passes
  anyway. Assert zero calls and add an allowed case that does call.
- **The race never overlaps.** Reaching a barrier before the SQL does not prove lock contention.
- **The expected value comes from the code under test.** Use independent arithmetic, an example or a spec.
- **The removed validation goes unnoticed.** Another valid input does not protect a check; add an invalid one.
- **Mocked arguments stand in for output.** For rendering or media, inspect the actual result.

A red test counts only when it fails for the intended reason, not because of setup or a missing service.

## Old and partial results

- The same `HEAD` is not enough to reuse a green result. Dirty files, dependencies, configuration,
  environment and test selection must match too, including `PYTEST_ADDOPTS`, markers and `-k`.
- A command named "full" may run a subset. Check what was selected.
- Report passed, failed, skipped and not run separately. Skipped is not passed.
- If CI runs the changed code under another backend or configuration, run that variant or say it was not run.

## Keeping and deleting tests

Add a permanent test for a real risk, not because a file changed. Extend an existing case when it protects
the same thing. Before deleting a test, name the one that still protects the guarantee, or show that the
requirement was cancelled. Similar names, age and coverage numbers are not reasons. A review does not
authorize deletion.
