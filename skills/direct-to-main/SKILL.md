---
name: direct-to-main
description: Put a finished change live in a repository whose AGENTS.md says `Delivery: direct-to-main` and that has no release skill of its own. Use when pushing to main, watching a deploy, or deciding whether the owner has to say yes first.
---

# Putting a change live

There are no pull requests here, even when another skill has a pull request step. A repository's own release skill replaces this one.

**Before pushing**

- The work is finished, reviewed once and tested with the checks the repository names. If a screen changed, you've looked at it running.
- Commits are Conventional Commits whose body says why and what you checked.
- Rebase on the latest `origin/main` before the final checks, and push from a clean worktree with `git push origin HEAD:main`. If `main` moved, rebase, rerun the checks and push again. Never force-push `main` or bypass a hook.

**Ask the owner first, and only, when a change:**

- deletes people's data or files, or can't be undone
- changes who can sign in, or who can see or do what
- changes what anyone pays or gets
- emails or notifies people in a new way
- breaks a version people already have
- adds or upgrades a dependency
- goes to an app store

An approved plan or an earlier yes counts. Quote it on the issue, or in the commit when there is no issue. A question or a remark is not a yes.

**After pushing**

- When a push deploys, watch it in the background with the repository's watcher.
- If it broke something, revert it straight away, or ship a small fix if that's quicker. If a revert could lose data, or a migration already ran, ask first.
- Delete the branch's remote copy if you pushed one, and tell the owner what's live, in plain words.
