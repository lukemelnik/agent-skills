---
name: pr
description: Write a pull request body that explains why, then create or update the PR. Use when opening or updating a pull request for the current branch.
---

# Pull request

**Input:** $ARGUMENTS may name a spec file or issue number. Otherwise use the issue the branch's commits name, or a spec file the branch changed; ask only when there are several. With no spec, write from the commits and diff without asking questions.

The diff is the source of truth, not the spec. Never claim unfinished work or checks that didn't run. Say where the work departs from the spec.

## Body

Drop empty sections. Put `Closes #N` in when there is an issue.

```markdown
Closes #N

## Goal
The outcome, in a sentence or two.

## Non-goals
What this deliberately leaves out.

## Approach
Why this way, and what was ruled out.

## What changed
By task or area, with file references.

## Where to focus
What deserves a close look.

## Verification
What you ran and saw.

## Risks and rollback
What could break, how to roll out and undo.
```

Under "Where to focus", always flag changes to sign-in or permissions, billing, migrations, public API, webhooks, uploads or signed URLs, notifications or email, and deleting or exporting user data.

## Create or update

Asking for this skill is approval: don't ask for confirmation. Stop and say why on the default branch, with no commits to show, or with uncommitted changes that would be left out.

Push the branch, never the default branch. Update the branch's PR if it has one, otherwise create it (`--body-file`). Report the URL.
