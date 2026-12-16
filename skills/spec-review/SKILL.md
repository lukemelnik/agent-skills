---
name: spec-review
description: Challenge a behavior spec before anyone builds it, by looking for situations it doesn't answer, contradictions and hidden risks. Use before publishing or building, or when asked to review a spec.
---

# Spec Review

Find what would surprise the owner after it is built. Do not implement, and do not design the implementation. Read `../spec/SKILL.md` first: it defines the format.

## Independent reviewer

If you were asked to review, you are the reviewer: skip this section. If you wrote the spec, delegate to exactly one reviewer without this conversation's history, on the strongest model available:

```text
Use the spec-review skill to challenge this spec; do not implement it.
Inputs: <draft, path or issue>, <repository path>, and the decisions already made.
Read ../spec/SKILL.md first, and read the code to check what really happens today.
```

If delegation is unavailable, apply the same questions and say the review was not independent.

## Questions

Check against the code as it is now. When the spec is older than recent changes to the same behavior, read those changes first.

1. **What isn't answered?** Walk each thing a person can do through: no connection, interrupted halfway, sent twice, refused, changed or deleted elsewhere, undone or restored, permission or plan lost, very large or very many, an older version of the app. Report a case only when it can really happen and the answer isn't implied by a stated rule.
2. **Can someone lose work, money, access or privacy?** Trace what happens to their data in each case.
3. **Does it contradict itself,** an existing decision, the product or design rules, or what the code does today?
4. **Is a decision hidden?** Something the builder would have to choose that people would notice.
5. **Is a risky step missing or vague?** Migrations, data rewrites, sign-in, permissions, billing, permanent deletion, contracts other clients use.
6. **Is it too prescriptive?** Flag file names, steps and structure that tell the builder how, dependencies that aren't real, and anything that can go without changing the outcome. "Risky steps", "Lifecycle" and interfaces other clients use should be exact, so never flag those.
7. **Could someone check "Done when"** by watching the product or running a test?
8. **If it has a lifecycle,** does every event have an answer in every state, including late, repeated, after a restart and after a cancel? Does it fit the state machine the product already has? Work with a lifecycle and no state table isn't ready.
9. **For a brief drawn from a longer spec:** which behavior, limit, protection or risk was dropped without saying so?

Don't ask for implementation detail, file lists or a task graph. Leaving those out is intended.

## Output

```markdown
Spec review: <N must answer, M worth fixing, K can go>

Must answer
- **[Situation]** What could happen: ... Suggested answer: ... Who decides: owner | the code or an existing decision already answers it (<evidence>)

Worth fixing
- ...

Can go
- ...

Ready to build? <yes/no>, <reason>
```

"Must answer" is only for lost work, money, access or privacy, or behavior people would clearly notice. One round: the author fixes and publishes without a second review.
