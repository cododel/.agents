---
name: git-operations
description: "Personal Git conventions and the ordered worktree integration procedure. Use when committing, splitting changes into commits, writing commit messages, naming branches, merging, pushing, preparing a worktree, diagnosing a push or transport failure, or finishing a task by integrating its worktree into the base («влей в базу», «заверши worktree»)."
---

# Git operations

`AGENTS.md` decides what needs my request. This file holds conventions and the traps that are easy to miss.

## Conventions

- Branches: `<type>/<short-kebab-description>` or `<type>/<task-id>/<short-kebab-description>`.
- Commits: Conventional Commits, `<type>(<scope>): <subject>`. English, imperative, lowercase start, no
  final period, one scope. Describe the resulting behavior, not the activity.
- No agent attribution or co-authorship trailers.
- One commit is one coherent outcome: a fix goes with its test, a manifest with its lockfile, an
  interface change with its required callers. Unrelated changes get separate commits. Every commit
  works without a later one repairing it.
- Stage by path or hunk and leave my other changes alone, including ones already staged.

## Merge

- Clean text is not proof. Check both sides for lost registrations, routes, config, migrations and
  callers, then run checks covering behavior from both branches.
- Never take a whole file as `ours` or `theirs` to clear markers. Regenerate generated files.
- If the branches define different product behavior, stop and ask. Leave the merge uncommitted and
  unaborted, resolve only the mechanical parts, and say what each option changes for users.
- Never stash, reset or clean my work to make room for a merge.

## Worktrees

Create one when I ask, when another agent writes in parallel, or when my uncommitted changes overlap
the task. A long task or a dirty but separable checkout is not a reason. Default path:
`../<repo-name>-<task-slug>`. Copy only the ignored files the task needs.

## Integrate a finished worktree

Only on my request. It covers the local pull, merges and task commits below, never a push or cleanup.
A readiness question or a one-way merge request does not start it.

1. Confirm the task is complete and checked, in a linked worktree on its own branch. If this is the
   primary checkout, or the base branch is unclear, stop and say so. The upstream of the working
   branch is not necessarily the base.
2. In the base's existing checkout, which must be clean: `git pull --ff-only <remote> <base>`. If the
   base diverged, merge the fetched commit; do not rebase or reset.
3. In the worktree: merge the base into the working branch and run the affected checks.
4. If the base has not moved since step 2, merge the working branch into it, normally fast-forward.
   If it moved, repeat from step 2.
5. Report both branches, final SHAs and checks, and that nothing was pushed. Keep the branch and worktree.

## Push and transport

- Push through the configured remote. Do not switch URL, account or API write path on your own.
- For an approved history rewrite use `--force-with-lease` against the expected remote SHA.
- After an unclear push or commit result, check the actual ref (`git ls-remote`, `HEAD`) before retrying.
- A push to a direct URL leaves `origin/<branch>` stale, so `[⇡]` may remain after a successful push.
  Fetch that branch; do not push again or pull to clear the marker.
- DNS or SSH agent errors inside a sandbox do not prove access is missing. Retry the same remote once
  with a TTY and without extra SSH options or short timeouts.
