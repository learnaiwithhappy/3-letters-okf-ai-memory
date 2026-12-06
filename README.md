# 3 Letters That Fixed My AI Memory & Token Problem (OKF Starter)

Free 3-file **Open Knowledge Format (OKF v0.2)** starter template for the **`@LearnAIwithHappy`** YouTube video:
> **"3 Letters That Fixed My AI Memory & Token Problem"**

Stop re-explaining your project every time you open a new AI chat. Copy these 3 tiny plain-text Markdown files into any new or existing repo so **Antigravity, Claude Code, Cursor, or Codex** catches up in 5 seconds and slashes startup token burn by up to 90%.

---

## Requirements (Beginner-Friendly!)

* **Zero-Install Option (No Git Required):** Click the green **`<> Code`** button above → **Download ZIP** → copy `AGENTS.md`, `CLAUDE.md`, `docs/`, and `skills/` into any project folder on your computer.
* **With Git *(Optional — Best for Windows ↔ Mac sync)*:** Install [Git](https://git-scm.com/downloads) (`winget install Git.Git` on Windows · `brew install git` on Mac), then run:
  ```bash
  git clone https://github.com/learnaiwithhappy/3-letters-okf-ai-memory.git
  ```
* **AI Tool:** Works with **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, or any AI assistant that can read local Markdown files.

---

## Quick Start (3 Steps · 2 Minutes)

1. **Copy these files into your project root:**
   * [`AGENTS.md`](./AGENTS.md) *(your project rulebook — puts OKF on autopilot)*
   * [`CLAUDE.md`](./CLAUDE.md) *(2-line pointer so Claude Code reads `AGENTS.md` automatically)*
   * [`docs/index.md`](./docs/index.md) *(short "restaurant menu" table of contents)*
   * [`docs/log.md`](./docs/log.md) *(living mission log + `Next Step:` breadcrumb)*
2. **Tell your AI to populate it:**
   > *"Read `AGENTS.md`, then fill in `docs/index.md` and `docs/log.md` for this project."*
3. **Use the 2-word daily loop:**
   * **End of session:** Type **`/wrapup`** *(or say: "Log what we just finished and our Next Step to `docs/log.md`")*.
   * **Start of next session (even weeks later):** Open a blank chat and type **`catch me up`**.

---

## What's Inside

| File | Role | Why It Matters |
| :--- | :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | **Project Rulebook** | Forces any AI to check `docs/index.md` + `docs/log.md` *before* touching code, and log milestones automatically. |
| [`docs/index.md`](./docs/index.md) | **Table of Contents** | Keeps startup context tiny via progressive disclosure (1 line + 1 link per doc). |
| [`docs/log.md`](./docs/log.md) | **Mission Log** | Chronological changelog + bold **`Next Step:`** so you pick right back up in 5 seconds. |
| [`skills/okf-init/SKILL.md`](./skills/okf-init/SKILL.md) | **Bootstrap Skill** | Type *"OKF this project"* to auto-create the 3 files in any new or existing folder. |
| [`skills/okf-wrapup/SKILL.md`](./skills/okf-wrapup/SKILL.md) | **Auto-Log Skill** | Type **`/wrapup`** to auto-update `index.md`, YAML `status:`, and your `Next Step:` in `log.md`. |
