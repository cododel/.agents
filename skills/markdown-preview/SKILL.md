---
name: markdown-preview
description: "Open local Markdown as a rendered page in the browser: a README, documentation, notes, or Issue and pull request drafts, with images and video. Use when I ask to see or preview Markdown, not to summarize it."
---

# Markdown preview

A bundled local viewer with GitHub-like styling, sidebar navigation and automatic refresh. It needs Bun,
no install or build.

```sh
bun <skill-directory>/scripts/preview.ts /path/to/README.md
bun <skill-directory>/scripts/preview.ts <folder>/reports.json
```

It picks a free loopback port (or `--port`), prints the URL and PID, and refreshes on edits. Open the URL in
the available browser. Reuse the running process instead of starting another.

It stops after five minutes without an open tab and after four hours in any case. Change this with
`--idle-timeout` and `--max-lifetime` in seconds. Stop it yourself when the review is over.

## Several files or drafts

```json
{
  "reports": [
    {"id": "readme", "kind": "markdown", "title": "README", "path": "README.md"},
    {"id": "focus-bug", "kind": "issue", "title": "Address bar loses focus", "target": "owner/repo", "path": "issue.md"},
    {"id": "focus-fix", "kind": "pr", "title": "fix(browser): keep address focus", "target": "owner/repo → main", "path": "pr.md"}
  ]
}
```

- IDs are unique and stable. `issue` and `pr` need a `target`. The title and the Markdown body are exactly
  what will be published, so keep notes out of the body.
- Paths are relative to the manifest and must stay inside its folder, including through symlinks. For a
  single file the boundary is its own folder. If it uses media from a parent folder, put a temporary
  manifest in their common folder and keep it out of Git.
- Keep drafts in the task's ignored scratch folder.

## Media and limits

- Images: PNG, JPEG, GIF, WebP, AVIF. Video: MP4, WebM, MOV, OGG. A link to MP4, WebM or MOV shows a player.
- Use a new file name when evidence changes, so older comments do not point to different content. Remove
  secrets and personal data. Local paths do not work after publishing.
- Marked and DOMPurify load from jsDelivr, so the first render needs a network. The draft is not uploaded.
- Scripts and inline CSS are removed. Leave blank lines around Markdown inside HTML blocks.
- This approximates GitHub: mentions, autolinks, diagrams and attachments may differ.

A preview does not authorize publishing.
