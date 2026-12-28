---
name: contract-writer
description: "Write a requested contract or maintain agreed guarantees at a stable boundary when the task requires it. Skip plans, decision history and descriptions of existing code."
---

# Contract Writer

A living contract states what a product, API, data, security or module boundary guarantees and owns now.
It is edited in place. Why a path was chosen belongs in an [ADR](../adr/SKILL.md).

## When to write

Write only within the agreed scope. Otherwise propose the update. Prefer the existing owner
(document, schema or API). A new contract needs all four conditions.

1. The behavior or responsibility is lasting and agreed.
2. Breaking it has concrete consequences for users, compatibility or correctness.
3. Code and existing docs do not express it well enough.
4. Nothing existing can own it.

A missing file or folder is not a gap by itself. Never turn accidental behavior into a guarantee. If the
text would decide an open question, such as which module owns something, ask me first.

## How to write

- Follow the project's location, language and format. Otherwise use `docs/UI_CONTRACT.md`,
  `docs/ARCHITECTURE.md` or `docs/<AREA>_CONTRACT.md` with the [template](assets/contract-template.md).
- One owner per rule; link to it from elsewhere. Use testable wording: "must", "must not", "when X, Y".
- Leave out history, rejected options, progress and implementation steps.
- Link both ways when an ADR exists: `Decision provenance` here, `Current contract` there.
- Compare each changed rule with the code and report where the code does not comply yet.
