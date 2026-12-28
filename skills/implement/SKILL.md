---
name: implement
description: Build a behavior spec end to end, with a few builders on one branch, one review, then ship. Use with a GitHub issue number or specs/ path, optionally `auto`.
---

# Implement

The spec says what must be true; you decide how. You are the lead: you own the plan, product judgment, integration, commits and final claims.

**Input:** $ARGUMENTS: an issue number or spec path, optionally `auto` (pull request repositories only). Use [github-issues](../github-issues/SKILL.md) for claims, checkpoints and closing.

## Start

1. Read the whole spec and its comments, and the code it touches.
2. If it can't ship until other unfinished work lands, say so and stop, unless the user wants it built ahead.
3. Plan for yourself: the shape of the change, who does what, the riskiest part, and what will prove each "Done when". Keep the plan out of the spec.
4. Work on the current feature branch, or create `<issue-number>-<short-slug>`.

**Names in a spec are hints.** When a file, function or step doesn't match the code, follow the code and the intended behavior. Three things are binding: "Risky steps" (a migration, its rollout and its undo), "Lifecycle", and interfaces other clients depend on. If one can't be done as written, stop and ask.

**Older, longer specs:** their goals, decisions, constraints, required proof and behavior bind; file lists, steps and task graphs are background. Check what changed in the code since. A `## Working brief` comment is a reading aid; the approved body wins.

**When the spec doesn't answer something:** if nobody using the product would notice, decide and move on. Otherwise look for a stated rule, product document or existing behavior. If none answers, ask, and keep building the rest. List every such choice people would notice in the report.

**Anything with a lifecycle** (syncing, uploads, playback, payments, retries, cancelling): read [state-machines](../state-machines/SKILL.md) and the repository's guide to that system before planning.
- Extend the existing state machine through its own transitions. No side flag, second queue or status check elsewhere.
- If the work adds or changes states and the spec has no state table, write one first, with every event in every state. Fill the cells existing rules answer; ask about the rest.
- Test every cell you add or change, including events that arrive late, twice or after a restart.
- One lead or builder owns the state machine.

## Build

1. **Riskiest part first,** thin, end to end, on the real thing: a real device or simulator, database or upload.
2. **Settle shared pieces** (data shapes, interfaces between parts) before splitting.
3. **Split only truly separate parts,** usually two to four `Worker` agents at once. Give each the outcome, its spec rows, a write boundary that overlaps nobody's, the shared pieces and a focused check. For screens, include the prototype image and the design document.
4. **Quick checks while building:** compile, types and tests of the changed code. No full suites or per-part reviews.
5. Read the combined diff. Wire it together, run generators, and look for contradictions, missing registration and unhandled "What happens when" rows.

After two failed attempts at the same problem, find the cause.

Commit at points that work, staging explicit paths. Back up the branch with a normal push.

## Finish

1. **Walk the spec.** Check every "What happens when" row, "Must never happen" and "Done when" against the running product or a test. Compare changed screens with the prototype. Record results in a comment or the report. Never record progress by editing the issue body: that can undo a recorded approval.
2. **Review.** Start one fresh `Review` on the branch with the spec, before the full checks. Nothing else writes meanwhile. File each problem it left unfixed, after searching existing issues; comment on a duplicate.
3. **Full checks.** Run the repository's required checks once, on the final code, including UI and device checks.
4. **Ship,** by the repository's `Delivery:` line.
   - `direct-to-main`: follow its release skill, or [direct-to-main](../direct-to-main/SKILL.md) when it has none. That includes when to ask the user first.
   - `pull requests`: open the pull request with the [pr](../pr/SKILL.md) skill and stop. Merge (`gh pr merge --rebase --auto --delete-branch`) only when the user said `auto` or says to. Even with `auto`, ask first when the "ask first" list in [direct-to-main](../direct-to-main/SKILL.md) covers the change, when it touches migrations, secrets, environment settings, deploy files or paths the repository marks for sign-off, or when a serious review finding is unfixed. Never force-push the default branch.
5. **Report** in the "Final reports" format, with screenshots of every changed screen. Stop dev servers and simulators you started, unless the user is using them.
