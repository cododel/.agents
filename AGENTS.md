# Global Agent Rules

Personal defaults for every project. Project rules and my explicit instructions take precedence.
Skills in this checkout are optional procedures: use one when it fits the task.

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

- User-facing product text defaults to English.
- Standalone helper scripts: TypeScript with Bun, unless the project already uses something else.
- Times: UTC+0 with the date, unless local time is clearer for the reader; then name the zone.
- YouGile: write task details and updates in the task chat, not in the task `description`.
- Stop background processes you started before handing off, unless I ask to keep them.
