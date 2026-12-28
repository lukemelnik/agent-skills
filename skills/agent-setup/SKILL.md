---
name: agent-setup
description: "Set up a repository for AI coding agents (AGENTS.md, project skills directory, compatibility links)."
---

# Agent Setup

1. `mkdir -p .agents/skills`. Leave it empty; ask which skills the user wants.
2. Write `AGENTS.md`. Ask which delivery the repository uses, and whether to include project context.

   ```markdown
   # AGENTS.md

   Project skills are in `.agents/skills/`.

   Delivery: direct-to-main
   ```

   The other value is `Delivery: pull requests`.
3. Add symlinks only for tools this project's users actually use (ask if unknown), and gitignore their per-user settings files:

   ```bash
   ln -s AGENTS.md CLAUDE.md
   mkdir -p .claude && ln -s ../.agents/skills .claude/skills
   ```

Never overwrite an existing `AGENTS.md` or tool instruction file without asking. If `CLAUDE.md` is a regular file, offer to move its contents into `AGENTS.md`, replace it with a symlink and confirm nothing was lost.
