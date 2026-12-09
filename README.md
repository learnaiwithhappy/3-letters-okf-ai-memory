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
   * **End of session:** Type **`wrap up`** *(triggers the `okf-wrapup` skill to log what shipped and write your Next Step into `docs/log.md`)*.
   * **Start of next session (even weeks later):** Open a blank chat and type **`catch me up`**.

---

## ⚡ Create Both Skills in 10 Seconds (Copy-Paste Prompts)

Never created an AI skill before? You can either copy the ready-made [`skills/`](./skills) folder directly into your agent's skills directory, **or** paste either 1-line prompt below straight into Antigravity, Claude Code, or Cursor:

* **Create the `okf-init` skill:**
  ```text
  Create a reusable skill called okf-init that sets up AGENTS.md, docs/index.md, and docs/log.md with OKF v0.2 YAML frontmatter whenever I say "OKF this project".
  ```
* **Create the `okf-wrapup` skill:**
  ```text
  Create a reusable skill called okf-wrapup that updates docs/index.md (short like a restaurant menu), updates YAML status fields, and appends today's changes plus a bold Next Step to docs/log.md whenever I say "wrap up".
  ```

---

## What's Inside

| File | Role | Why It Matters |
| :--- | :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | **Project Rulebook** | Forces any AI to check `docs/index.md` + `docs/log.md` *before* touching code, and log milestones automatically. |
| [`docs/index.md`](./docs/index.md) | **Restaurant Menu** | Keeps startup context tiny via progressive disclosure (1 line + 1 link per doc). |
| [`docs/log.md`](./docs/log.md) | **Session Receipts** | Chronological changelog + bold **`Next Step:`** so you pick right back up in 5 seconds. |
| [`skills/okf-init/SKILL.md`](./skills/okf-init/SKILL.md) | **Bootstrap Skill** | Type **`OKF this project`** to auto-create the 3 files in any new or existing folder. |
| [`skills/okf-wrapup/SKILL.md`](./skills/okf-wrapup/SKILL.md) | **Auto-Log Skill** | Type **`wrap up`** to auto-update `index.md`, YAML `status:`, and your `Next Step:` in `log.md`. |
