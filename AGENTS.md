# Project Rulebook (`AGENTS.md`)

## Mandatory OKF Knowledge Check (Autopilot Rule)
1. **Read First:** Before proposing any code changes, refactors, or new features, always read [`docs/index.md`](./docs/index.md) and the latest entries in [`docs/log.md`](./docs/log.md).
2. **Progressive Disclosure:** Only open deeper docs or source files linked from `docs/index.md` when needed for the current task—never scan the entire repository blindly.
3. **Log on Wrap-Up:** Whenever a task or milestone finishes (or when the user says `/update` or `/wrapup`), append a dated entry to [`docs/log.md`](./docs/log.md) summarizing:
   * What changed and which files were touched
   * A clear **`Next Step:`** line so the next session can pick right back up in 5 seconds
4. **Catch Me Up:** When the user starts a fresh chat and says *"catch me up"*, read `docs/index.md` and `docs/log.md` first, summarize where we left off, and propose Step 1 immediately.
