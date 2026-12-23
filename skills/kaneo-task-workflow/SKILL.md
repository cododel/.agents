---
name: kaneo-task-workflow
description: "Work with Kaneo tasks through its MCP server. Use only when the user mentions Kaneo, gives a Kaneo link, or the project's instructions name it as the tracker. The word \"task\" or \"issue\" alone is not enough."
---

# Kaneo

Use the live MCP schema for tool names and parameters; they differ between servers and versions.

- Do not copy tasks between Kaneo and Markdown Issues automatically.
- Implementing a task does not authorize changing it in the tracker. Create, edit, move, comment and delete
  only on request.
- Write by ID, after reading the task to confirm it is the right one. Names are only for searching.
- Statuses belong to each project. Read its columns first; tools usually expect the column slug, not its ID
  or title. When moving a task to another project, set the destination status explicitly.
- `update_task` may resend the whole task after merging your fields. Prefer `update_task_status` for a status
  change, and pass `null` only to clear a field on purpose.
- "Close" means the project's final status, not deletion.
- After an unclear write, read the result before retrying, because a retry can create a duplicate.
- Never print the `whoami` response: it contains the session token.
