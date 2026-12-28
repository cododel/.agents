---
name: project-onboarding
description: "Prepare or update a project's first-run path for a developer or operator: setup guide, environment variables, secrets and an interactive env helper. Use for onboarding from scratch or after setup changes. Not for employee onboarding or fixing one setup error."
---

# Project Onboarding

Lead with the shortest path from a clean checkout to one visible result. Trace commands and variables to
the code that uses them; treat the existing guide as a claim to check. State which checkout and directory
to use, what may stay blank, and what a blank value turns off. Update existing docs instead of adding
parallel ones.

## Environment helper

For an agreed interactive helper in a project using an env file, follow these conventions.

- TypeScript with Bun and a named `package.json` script, unless the project uses another toolchain or Bun
  would become an extra prerequisite.
- It produces the complete environment for the chosen target. Ask for every required value, including IDs
  and provider credentials. Show the choices and the default for fixed sets, and allow skipping optional
  values when the result still works.
- Hide secret input and validate it. Generate a separate secret for each role, in the format its consumer accepts.
- Copy the finished, paste-ready configuration to the clipboard, confirm only after the copy succeeds, and
  say exactly where to paste it.
- Never put values in terminal output, logs or files. If the clipboard fails, show an error and stop. Use
  another channel only if I ask.

## Updating an existing setup

- Cover both clean and existing installs: which keys to add, rename or remove, how to keep current secrets,
  and whether a migration, restart or redeploy is needed.
- A first-install secret generator must never rotate credentials during an upgrade.
- Check affected guides, env templates, helpers, CI and runbooks. Update only what the requested
  change requires. Flag any other gaps.

## Check

Run in-scope setup steps with dummy values from the documented directory. For the helper, compare the copied
keys with the template and real consumers, and test invalid input, skipping, cancellation and clipboard
failure without touching my real clipboard. Say what ran and what is left for the operator. Do not deploy.
