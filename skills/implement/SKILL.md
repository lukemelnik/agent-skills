---
name: implement
description: Build a behavior spec end to end - one lead plans from the code, a few builders work at once on one branch with quick checks, then one review, one full test and one push or PR merge. Use with a GitHub issue number or specs/ path, optionally `auto`.
---

# Implement

Take a spec to shipped code. The spec says what must be true; you decide how. The lead (you) owns the plan, product judgment, integration, commits and final claims.

> Production work: respect the spec's decisions, "Must never happen", "Not included", and project instructions. Never add or upgrade a dependency without the user's approval.

**Input:** $ARGUMENTS — a GitHub issue number or spec path, optionally followed by `auto`. Without `auto`, stop for approval before shipping. With `auto`, ship without stopping unless a risk trigger fires (see Finish).

For issue claims, checkpoints and verified closure, use [github-issues](../github-issues/SKILL.md).

## Start

1. Read the whole spec and its comments, the project instructions and the code it touches.
2. If it can't ship until other unfinished work lands, say so and stop, unless the user wants it built ahead. Finished code that waits goes stale.
3. Write yourself a short plan: the shape of the change, who does what, the riskiest part, and the checks that will prove each "Done when". Keep it out of the spec.
4. Reuse the current feature branch or create `<issue-number>-<short-slug>`, so review can find the spec. Push the default branch only in the direct-to-main ship step below.

**Names in a spec are hints.** When a file, function or step in it doesn't match the code, follow the code and the intended behavior, and carry on. The exceptions are binding: "Risky steps" (a migration, its rollout and its undo), "Lifecycle" (states, events, what is always true and who wins) and interfaces other clients depend on. If one of those can't be done as written, stop and ask.

**Older, longer specs** list files, steps, write boundaries and task graphs. Their goals, decisions, constraints, required proof and behavior still bind; the rest is background. Before building:

1. Reuse the issue's `## Working brief` comment if it has one. Otherwise write one in the short format from `../spec/SKILL.md`.
2. Carry over every behavior, constraint, known limit and risk, or list it under "Left out" with the reason. Check what changed in the code since the spec was written, because some of it may no longer be true.
3. Challenge it once with `../spec-review/SKILL.md`, then post it as a comment. Don't edit the issue body: that can undo a recorded approval.

The brief is your reading, not an approval. The approved body wins wherever they differ on behavior. Anything the brief adds is undecided until the user answers it, so take those questions to them and build the rest meanwhile. Use the body's task names in records and commits.

**Anything with a lifecycle** (syncing, uploads, playback, payments, signing, retries, cancelling): read [state-machines](../state-machines/SKILL.md) and the repository's own guide to that system before planning.
- Extend the state machine that is already there, through its own transitions. Never work around it with a separate flag, a second queue or a status check somewhere else.
- If the spec has no state table and the work adds or changes states, write one first, with every event in every state. Cells the existing rules answer are yours to fill; the rest are questions for the user.
- Test every cell you add or change, including events that arrive late, twice or after a restart.
- One lead or one builder owns the state machine. Others use it.

**When the spec doesn't answer something:** if nobody using the product would notice, decide and move on. If they would, look for a stated rule, product document or existing behavior that answers it. If none does, ask, batching questions and continuing with everything else. List every such choice people would notice in the report. The repository's approval rules decide which ones you may make yourself, and one they don't allow blocks an automatic push.

## Build

1. **Do the riskiest part first,** end to end and as thin as possible, on the real thing: a real device or simulator, a real database, a real upload. A wrong design shows up here or late.
2. **Settle the shared pieces** (data shapes, interfaces between parts) yourself before splitting the work.
3. **Split only where parts are truly separate.** Two to four `Code` agents at once is the normal limit; one is fine. Give each the outcome, the relevant spec rows, a write boundary that overlaps nobody else's, the shared pieces, and a focused check. You choose the boundaries from the code as it is now. For screens, include the prototype image and the project's design document.
4. **Quick checks only while building:** compile, types, and the tests for the code being changed. No full suites, and no separate review per part.
5. Read the combined diff when the builders finish. Wire it together, run generators, and look for contradictions between parts, missing registration and unhandled "What happens when" rows.

After two failed attempts at the same problem, stop retrying and find the cause.

Commit at points that work, staging explicit paths. Follow the repository's commit rules. Back up the branch with a normal push. Don't rebase until Finish.

## Finish

### 1. Walk the spec

Check every "What happens when" row, "Must never happen" and "Done when" against the running product or a test. Record what you confirmed in a comment or the final report, not by ticking boxes in the issue body, since an edit there can undo a recorded approval. For screens, compare screenshots side by side with the prototype. Give this to fresh `Verify` agents when it is large.

### 2. Review once, then fix everything together

Run the canonical `review` skill once on the branch with the spec, before the full gates. Then:

1. If several findings share a cause, such as a missing rule, fix the rule, not each case.
2. Fix every `fix` finding in one pass and commit.
3. Re-check only the fix commits: launch one fresh `ReviewCorrectness` over the fix-commit range with the list of findings they address. It answers only whether each fix resolves its finding and whether the fix introduces a regression; it does not hunt the rest of the branch.
4. A fix that fails the re-check gets one more attempt and re-check. If that fails too, stop and rethink the design or take the decision to the user. Don't start another round.

Never run a second full review. Discard `dropped` findings and anything new the re-check raises outside the fix commits.

For each `issue` finding, search existing issues first (`gh issue list --search`) and comment on a duplicate rather than opening another. Without `auto`, list proposed issues at the check-in for approval; with `auto`, create them.

### 3. Prepare to ship

Run the repository's complete required gates once, on the final code, including its UI and device checks. This is the one full test.

- **Direct-to-main:** `git fetch` and rebase onto `origin/<default>` before those gates. If the default branch moves afterwards, rebase and rerun what the repository's rules ask for, or all of them when it has none. If a conflict requires choosing between behaviors, stop and report it. Give any conflict resolution you make the same narrow re-check as a fix.
- **PR:** push the branch normally and invoke the canonical PR skill, passing the spec path or issue number (`Closes #N` for issues). Do not rebase locally.

### 4. Check-in

Without `auto`, stop here. Report the outcome, review results, gates, proposed issues, and what shipping will do, then wait for approval.

With `auto`, stop the same way only when a risk trigger fires:
- the diff changes payment, billing, authentication, or permission behavior (moving a check without changing who can do what, with tests proving the same outcomes, is not a change), or touches database migrations or data deletion, dependencies or lockfiles, secrets or environment configuration, or deploy/infrastructure files
- the diff touches paths that repository instructions mark as requiring sign-off
- a `fix` finding with impact score 8+ remains unresolved

### 5. Ship

- **Direct-to-main:** from the feature branch, `git push origin HEAD:<default>`. If it is rejected because the default branch moved, fetch, rebase, rerun the gates, and retry, up to 3 attempts in total before stopping. Then delete the remote feature branch with `git push origin --delete <branch>`.
- **PR:** `gh pr merge --rebase --auto --delete-branch`. If the branch must be brought up to date, use `gh pr update-branch --rebase`. Only for real conflicts, rebase locally, resolve, rerun gates, and `git push --force-with-lease` the feature branch; this is expected on your own feature branch.
- Never force-push the default branch.

### 6. Report

Report the shipped commit or PR URL, implemented outcome, material spec changes, review and fix-loop results, created issues, verification/gates, and any honest manual verification or blockers. Never claim verification that did not run. For UI changes, include final screenshots of every changed screen (web and/or iOS) in the report.

Before finishing, stop dev servers and shut down simulators this task started unless the user is still using them.
