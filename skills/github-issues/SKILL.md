---
name: github-issues
description: Track work in GitHub issues so another agent can resume it. Use to capture or triage issues, link sub-issues, claim work, post checkpoints, hand off or close.
---

# GitHub Issues

A repository's own work-queue skill wins over this one. Tracking work does not authorize building or shipping it.

## Capture

- Search open and closed issues by outcome before creating one. Reuse, or add only the missing scope.
- Use native sub-issues for parent and child; a Markdown link is only a cross-reference. A child has one parent, so check for one before attaching.
- Parentage is not order. Record real prerequisites with blocking links.
- Use the repository's labels. If it has none: `now`, `next`, `later` or `blocked`, plus `discussion` for undecided designs.

## Checkpoints

A new comment whose first line is exactly `## Resume here`, about 10 to 15 lines, that stands alone:

- date, owner, thread link, branch and worktree
- latest integrated commit and any unmerged one; what is local, pushed, deployed or released
- what is verified, with proof links, and what is still outstanding
- the next action, blockers, shared files owned and stop conditions

Post one when claiming work, after each push to the default branch or deploy, right after any production operation, and before stopping unfinished. A child with its own in-flight work needs its own.

Read only the latest one. The newest comment may not be it, and the filter keeps the rest of the thread out of context:

```sh
gh api repos/OWNER/REPO/issues/N/comments --paginate \
  --jq '[.[] | select(.body | startswith("## Resume here"))] | last | .body'
```

Never record progress by editing the issue body: that re-uploads the whole spec and can overwrite other edits. Edit it only for agreed scope changes, after re-fetching.

Reference the issue in every commit (`Refs #N`, or `Refs: none`), so landed work shows even without a checkpoint.

A silent or lost conversation does not prove its work stopped. Compare its checkpoint with the commits and branch, and coordinate before reassigning the same files. Never overwrite its uncommitted work.

## Closing

- Close only what the evidence shows: merged is not deployed or released.
- In direct-to-main repositories, close by hand after delivery is proven.
- Closed children don't prove the parent is done; check its own remaining conditions.
- Use "not planned" for rejected, parked, duplicate or replaced work, and name the successor.
- After an ambiguous write, read back before retrying.
- When moving the user's reminders into issues, confirm each issue holds the detail before removing its reminder. Remove only the items they authorized, and a list only when they say so.
