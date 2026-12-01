---
name: direct-to-main
description: Trunk-based delivery without pull requests, for repositories whose AGENTS.md says `Delivery: direct-to-main`. Use when committing, reporting a finished change, asking the owner for approval, integrating or pushing to main, or watching a deploy.
---

# Direct-to-main delivery

There are no pull requests: committed proof replaces review, and the owner's explicit yes replaces the merge. The repository's own skill (named in its `AGENTS.md`) supplies the exact gates, hooks, deploy watcher and any extra approval rules. Where it is stricter or more specific than this skill, it wins.

Never open, update or merge pull requests in such a repository, even when another skill (such as `implement` or `pr`) includes a PR step; replace that step with steps 4 to 7.

## Workflow

1. **Implement** in a worktree branched from the latest `origin/main`. Keep the change small and independently shippable; do not land half-finished user-facing work. Back up the branch with `git push -u origin <branch>` at verified checkpoints.
2. **Prove** the change with the gates and proof the repository names.
3. **Commit** using the message standard below.
4. **Report and stop** in the "Final reports" format from the global instructions. Validation evidence goes in **Tested** and **Not tested**, and the push approval plus any escalation goes in **Needs from you**. Do not push until the owner explicitly approves this change, unless the repository grants an automatic push that covers it.
5. **Integrate** after approval: `git fetch origin`, rebase onto `origin/main`, resolve conflicts, then rerun the gates the repository requires after a rebase. Update the branch backup with `git push --force-with-lease`. A conflict resolution that changes behavior needs fresh approval.
6. **Push** with `git push origin HEAD:main` from a clean worktree. If rejected because `main` advanced, repeat step 5. Never force-push, delete or rewrite `main`, and never bypass hooks. Then delete the backup with `git push origin --delete <branch>`.
7. **Watch** the deploy, when pushing to `main` deploys, with the repository's watcher as a background command, and report the result.

## Commit message standard

Conventional Commits with a body that stands on its own months later. Omit irrelevant sections; Validation is always required and lists the exact checks that passed. Add an issue reference when the repository requires one.

```text
feat(projects): add songs tracklist

Context:
Projects listed songs only by file, so tracklist order was invisible.

Decision:
Add an ordered tracklist backed by the existing position column.

Rationale:
Reuses the existing ordering column instead of adding a new table.

Validation:
pnpm check, pnpm check-types, pnpm test (212 passed)

Risks / Rollout:
None; additive column with a default.
```

## Stop and ask

Escalate before pushing, with the specific risk stated, when a change:

- Deletes or irreversibly rewrites user data or stored files, or adds a destructive or narrowing migration (state exactly what data is discarded).
- Changes authentication, authorization, billing or entitlements.
- Adds or upgrades a dependency.
- Requires a conflict resolution that changes behavior.
- Pushes again, fixed or not, a change whose deploy failed, or would revert a published commit.

The owner's approval of a change whose ask named these risks is the only authorization; approval of an earlier change does not carry over.

## Asking the owner and what counts as approval

Ask in the "Needs from you" block, in the orchestrator conversation when there is one and otherwise where the owner is working. No internal task codes and no survey of options; details follow only if the owner asks.

Approval is the owner's unambiguous yes to that specific change. Relayed by an orchestrator, it is the owner's words quoted exactly, with the question they answered and the commits it covered. A summary or paraphrase is never approval, and neither is an orchestrator's own instruction, a question, a remark or a yes to something else. When a reply is unclear, ask the question again in one sentence. Never require a prescribed sentence, and never ask the owner to type or paste anything into another conversation.

A yes to a change described in plain language (what it does, what is in it, and what is explicitly out) also covers the commits made afterwards that carry out exactly that change, when the relay quotes the owner's words and question, the commits contain nothing beyond it, the usual review and gates pass, and the report and commit body record which approval covers which commits. Anything beyond the description, or any new decision found while building, needs a fresh yes.
