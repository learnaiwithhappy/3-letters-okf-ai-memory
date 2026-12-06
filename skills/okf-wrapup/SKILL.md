---
name: okf-wrapup
description: End-of-session habit (/wrapup) that automatically logs completed work, refreshes docs/index.md, updates YAML status fields, and writes a clear Next Step breadcrumb into docs/log.md.
---

# `okf-wrapup` Skill — Automatic Session Logging (`/wrapup`)

When the user says **`/wrapup`** or **`/update`**:

1. **Inspect recent changes** (`git status` / `git diff --stat`) to verify what actually changed.
2. **Keep `docs/index.md` short like a restaurant menu:** Add 1-line links for any new docs and automatically update YAML `status:` (`draft` → `active`, or old superseded docs → `deprecated`).
3. **Append a dated entry to the top of `docs/log.md`** containing:
   * Concise bullets of what was shipped and which files changed
   * A bold **`Next Step:`** line so Future You (and your AI) pick right back up in 5 seconds
4. **Report a 3-line summary** showing what was logged and the exact starting point for next session.
