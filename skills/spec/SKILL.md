---
name: spec
description: Interview the user on open decisions, then create a short behavior spec as a GitHub Issue, covering outcomes, anti-goals and what happens when things go wrong. Use when planning implementation work before /implement.
---

# Create Spec

A spec says what must be true for the people using the product. The agent that builds it reads the code and chooses the files, steps and structure. Publish as a GitHub Issue by default; write `specs/*.md` only when explicitly requested.

**Input:** $ARGUMENTS

For backlog placement, parent and sub-issue links and ownership, use [github-issues](../github-issues/SKILL.md).

## Length

Aim for 1,000 words and stop at 1,500, not counting an embedded prototype or a Lifecycle table. Over that, either it describes code, or it is two specs. Never cut a behavior, a decision or a risk to fit: split instead.

## Research

Read enough code to know what happens today, what the change could break, and which decisions are real. Put only the conclusions that change behavior or risk in the spec, not the research.

## Interview

Resolve the decisions only the user can make.

- Answer anything the code can answer yourself. Ask about intent, priorities and trade-offs.
- Ask one consequential question at a time, with your recommended answer and why. Batch trivial ones.
- Walk the situations in "What happens when" with the user wherever the answer is theirs: losing work, deleting, money, access, what someone else sees.
- If discussion can't settle a screen, propose a prototype and get approval.
- Stop when the remaining questions wouldn't change the behavior. If the user says to wrap up, use your recommended answers and mark them as assumptions under Decisions.

## Format

```markdown
# [What people will be able to do]

## Goal
[The outcome, in the words of someone using it. Why now, in a sentence.]

## What people see
- [Each screen or moment: what is there, and what it shows when empty, loading, offline or failed, where those apply]

## What happens when
| Situation | What must happen |
|---|---|
| [Two things at once, a refusal, a retry, no connection, a restart, missing permission, a deleted parent] | [What the person sees and what happens to their data] |

## Lifecycle
[Only for something that moves through states over time or can be retried, cancelled, interrupted or changed from several places: syncing, uploads, playback, payments, signing.]
- **States:** [each one in plain words, including failed and finished]
- **Always true:** [what holds in every state, such as "a file is in exactly one place"]
| State | [Event] | [Event] |
|---|---|---|
| [State] | [Next state and what the person sees, or "nothing changes"] | ... |

## Must never happen
- [Anti-goal: a result that makes this a failure even if everything else works]

## Not included
- [What someone might reasonably expect here and won't get, including a known limit they will notice]

## Decisions
- [Decision] — [why]. [The user's words and date, when they made it. "Assumption" when they didn't.]

## Risky steps
- [Only when there is one: a migration with every table and column it adds, a data rewrite, sign-in, permissions, billing, permanent deletion, or a contract another client depends on. How it ships and how it is undone. Include a step that is already live when this work makes it harder to undo.]

## Tasks
- **[ID]: [outcome].** [Needs [ID], only when it truly cannot start without it]

## Done when
- [ ] [Something a person or a test can observe]

## Starting points
[Optional, at most five: existing behavior to copy or a trap that is easy to miss. Hints, not instructions: where they disagree with the code, the code is right.]
```

Leave out a section with nothing to say.

## Rules

- **Behavior, not code.** No line numbers, function names, file lists, write boundaries, type fields or step-by-step instructions. They go stale, and a builder who meets a different name loses time deciding which one is right. Three things are exact and binding: "Risky steps", "Lifecycle", and an interface something outside this work depends on.
- **"What happens when" is the heart of it.** Cover every situation that applies: no connection, interrupted halfway, sent twice, refused by the server, changed or deleted elsewhere, undone or restored, permission or plan lost, very large or very many. State the rule that decides a whole group of cases before listing exceptions.
- **Be exact about states, loose about code.** Most hard bugs are an event arriving in a state nobody thought about. For anything with a lifecycle, fill in every event in every state, say who wins when two changes conflict, and decide from what is true now rather than from a flag set earlier. Leave types and files to the builder. When the product already has a state machine for this, name it, follow its rules, and list only the states, events and rules that change. Changing an existing rule is a decision to record, not a detail.
- **Tasks are outcomes someone could check,** not layers or files. Most specs need one to four. Add a dependency only when the work truly can't start, because each one forces waiting.
- **Follow the repository's product and design documents** (for example `PRODUCT.md`, `DESIGN.md`), and say in a sentence which of their rules this touches.
- **An approved prototype is binding** for layout, hierarchy, density and copy. Embed it in a collapsed `<details>` block and settle any disagreement with the text before publishing.
- New external dependencies need the user's approval, recorded under Decisions.
- If it can't start until other unfinished work lands, say so in the first line.

## Challenge, then publish

Have it challenged once with `../spec-review/SKILL.md`. Fix the gaps the code or an existing decision answers; take the rest to the user in one batch. Don't run a second round.

Create the `spec` label if needed and publish with `gh issue create --body-file`. Keep the body under GitHub's 65,536 characters. Report the URL, the "What happens when" table and any assumptions, and suggest `/implement <issue>`.
