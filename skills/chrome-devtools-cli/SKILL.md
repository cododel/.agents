---
name: chrome-devtools-cli
description: "Use the installed `chrome-devtools` CLI for network, console, performance, Lighthouse or heap diagnostics, or repeatable browser automation from the terminal. For ordinary navigation and visual checks use the available browser tools."
---

# Chrome DevTools CLI

`chrome-devtools --help` and `chrome-devtools <command> --help` are the reference for commands and flags.
If the CLI is missing, use another tool. Ignore its update notice unless I ask to upgrade.

- **Page and element IDs.** Get the page ID from `list_pages`. Commands that take an element UID need a
  fresh `take_snapshot <pageId>`, again after navigation or DOM changes. Network and console commands do not.
- **Hidden daemon.** Any command, even `list_pages`, starts a background daemon and browser if none is
  running, and state persists between commands. Check `status` first. `start` restarts a running daemon.
  Stop the daemon at the end only if your task started it; never restart someone else's.
- **Heap snapshots.** Analysis commands need `--memoryDebugging=true`. Run `close_heapsnapshot` for every
  loaded file, including both sides of a comparison; deleting the file does not free the memory.
- **Files.** The CLI may have unrestricted file access, including `upload_file`. Write only to the task's
  folder, and upload only what I asked for.
