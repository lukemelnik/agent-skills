---
name: review
description: Review a GitHub pull request or the current branch and report what matters. Use for PR review or a full branch review.
---

# Review

**Input:** $ARGUMENTS may name a PR (number or URL), `last N commits`, a spec issue, or one concern such as security. Empty means the current branch against the default branch.

1. **Fix the range.** For a PR, take its head and base commits from `gh pr view`, fetch them by SHA and review from their merge base with `git diff` and `git show`. Never switch the checkout. For the current branch, say so first when there are uncommitted changes, since they are left out.
2. **Start one fresh `Review` agent** with the range, the PR text and the spec if there is one. For someone else's PR, or when the user wants a report, tell it to change nothing. For your own finished branch, let it fix what it finds. Without that role, use any fresh agent on a strong model.
3. **Check its findings** before you pass them on: each needs real harm, realistic steps and proof in the code. Drop the rest and anything that was there before.
4. For a PR, say where its description claims more than the diff or its checks show.

**Report** the range, then the findings, worst first. Two or three sentences each: what someone does, what goes wrong, what it costs them, and where it is in the code. If there are none, say so.
