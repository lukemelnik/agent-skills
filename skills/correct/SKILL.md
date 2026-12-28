---
name: correct
description: "Make mistakes agents repeat impossible, and audit or prune agent instruction prose (AGENTS.md, rules, skills). Use for /correct, /no-prose, or shrinking instructions."
---

# Correct

Change the repository so the next agent can't make the mistake. Assume it sees only the files it opened, copies the nearest example and takes the shortest path that compiles.

## Find

For mistakes, read recent commits, reverts, review comments, instruction files and workaround comments; a class counts once it has happened twice. For a prose audit, list every agent-facing file in scope (the repository unless told otherwise) with its size, and sort each claim: restates code, enforceable, or judgment.

## Fix at the highest level that works

1. **Architecture.** One owner per piece of state, one way per task. Hide internals, replace hand-synced lists, delete old ways and dead code.
2. **Types.** Make the bad state impossible to write.
3. **Lint or CI check** whose error names the file, type or function to use instead. If the pattern is already common, fail only when a change adds more.
4. **Test** the behavior. Fix or delete a test that passes when the behavior breaks or fails when only internals change.
5. **Prose** last, only for judgment calls.

Prove each new check fails on a real past mistake and runs the same locally and in CI. An exception sits on the offending line with a reason, an expiry date and a human's approval. One commit per class, most frequent first.

## Prune

Delete prose that restates code or an existing check, and prose a new check replaces. Don't delete a safety, operational or security rule until code enforces it and you have seen it fail. Always-loaded files keep only what checks cannot catch; task-specific judgment moves to skills.

If asked to prove the remaining prose earns its place, run the same real tasks in fresh agents with and without it, hidden from them that it is a comparison, set the keep rule beforehand, and check transcripts for what they actually opened.

## Rule table

Keep a table in the agent instruction file pairing each rule with what enforces it. A repeated unenforced rule gets fixed at a higher level. Drop a rule once its mistake can't happen.

**Reply:** each class or claim with its evidence, the level you picked and why a higher one didn't work.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
