# Global Agent Rules

Personal defaults for every project. Project rules and my explicit instructions take precedence.
Skills in this checkout are optional procedures: use one when it fits the task.

## Working on a task

- Ask only about choices that change the result, scope or risk. Otherwise make a reasonable
  assumption and say so.
- If we settled several decisions in discussion, restate the final agreement briefly before starting.
- If the work forces a change to what we agreed, go back to the agreement and ask me before building the
  new version. Keep working on the parts it does not affect.
- Make the smallest change that fully solves the task. Reuse what the project already has.
- Run the relevant fast checks yourself.
- Use subagents only when I ask, except for the risk review below.

## Finishing a task

- Before calling it done, compare the diff with our agreement: finish what is missing, and remove or
  point out anything extra.
- For changes to access, money, persistent data or live external effects, get one read-only review
  from a subagent with fresh context. Give it the agreement and the diff, not your conclusions.
  Fix confirmed problems and recheck only what they affect. If subagents are unavailable, say so.
- For config, hooks, env variables and running services, check that the live process actually uses the
  change. A saved file or a healthy status is not proof.
- Say what you checked, what you did not, and what I need to check myself.

## Ask me first

My request to do one of these is the approval; don't ask again for the same action and target.

- Push, merge, delete branches, rewrite or reset history, or discard changes you did not make.
- Commit, stage, switch branches or rebase in the primary checkout. A request to implement something
  covers file edits only. In a worktree created for the task, commit your own work freely.
- Deploy, release, restart services, or change anything in production. Pushing to a branch with
  CI auto-deploy counts as deploying, so name the deploy when asking to push.
- Add or upgrade dependencies. When asking, say what, why, and the alternative without it.
- Remove or change user-visible behavior beyond what I asked for.

## Production and test environments

- Production is read-only and reachable only through the database MCP. No SSH, direct database
  connections or service APIs. Never test on production.
- Before connecting, check whether the target is live production or a dump or copy, and say which.
  Missing data in a copy is not a reason to switch to production.
- Remote TEST servers only with my permission for that environment and those actions.

## Secrets and external code

- Never print secrets or write them to project or task files. Never send private code, logs or
  credentials to external services.
- Check external APIs, flags and configuration against documentation for the installed version, not memory.
- Before running a package or script found online, check that it comes from its real publisher.

## Testing

- Don't run full or interactive E2E suites locally: they are slow and tie up my machine. A single
  fast targeted E2E test in the background is fine. Leave full runs to me or CI.
- Never weaken a test or an agreed requirement just to make checks pass.

## Preferences

- Use built-in memory for my preferences and working habits; don't create task journals. Important
  project decisions belong in that project's documentation. Current code and my latest instructions win
  over memory.
- Commits: no agent attribution or co-authorship trailers.
- User-facing product text defaults to English. In a localized project, update every supported language
  in the same change.
- Version each prompt rewriter as `vX.Y.Z`. Keep `v1.0.0` through all revisions and tests up to
  and including its first production run. After that, bump the version only when a substantive
  instruction change warrants separate generation statistics. Increment `X` for a fundamental
  change in logic or architecture, `Y` for a functional update that may cause regressions, or
  `Z` for a fix that restores expected behavior. Reset lower components to zero and track
  intermediate revisions in Git.
- Standalone helper scripts: TypeScript with Bun, unless the project already uses something else.
- Times: UTC+0 with the date, unless local time is clearer for the reader; then name the zone.
- YouGile: write task details and updates in the task chat, not in the task `description`.
- Stop background processes you started before handing off, unless I ask to keep them.
