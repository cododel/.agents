---
name: issue-writer
description: "Record deferred work as a local Issue file in the repository, check whether an existing Issue is still relevant, or close it. Use only when I ask to record, postpone, review or close. Finding debt during other work calls for a brief mention, not a file."
---

# Issue Writer

Follow the project's own list, folder and format when it has one. Otherwise use
`docs/issues/YYYY-MM-DD-<english-slug>.md`. The date is when the Issue was opened and the name never changes.

## Record

Look for an existing Issue about the same outcome first. Write enough to resume without this chat: where,
what should change, how to tell it is done, and the reason for postponing if I gave one.

```markdown
# {Outcome}

**Status:** Open
**Priority:** {Critical | High | Medium | Low}
**Severity:** {same scale; only for defects and harmful limitations}

{Where it applies, what should change, how to tell it is done.}
```

- Status is `Open`, `Implementing` or `Closed`, and lives only in the body. Priority is urgency, severity
  is harm; do not derive one from the other, and omit what is unknown.
- File names and field values are English. The text follows the project's documentation language.
- Separate symptoms from a suspected cause. Do not invent causes, paths or a reason for postponing.
- A limitation I accepted stays `Open`. Record the decision and what would make us revisit it.

Then return to the active task without starting on the Issue.

## Review and close

- A relevance question is read-only. Check the current code and history. A renamed error string is not a
  fix, and no recent occurrences is not proof of one. Say whether it is fixed here or in the deployed version.
- Close only when the completion condition is verified, whatever the status field says. Keep the file.
- Delete only when I ask. First check that nothing links to it, nothing unique is lost, and its current
  text is committed. If the file has uncommitted changes, ask.
