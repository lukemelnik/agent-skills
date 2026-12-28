---
name: state-machines
description: "Model lifecycles as explicit state machines. Use for status fields, multi-step flows, async requests, retries, cancellation or interacting boolean flags, and for impossible or out-of-order state bugs."
---

# State Machines

Use one when flags or nullable fields describe one lifecycle, events can arrive late, twice or out of order, or status is persisted. Leave linear code and simple toggles alone, and follow the repository's existing state pattern.

Before coding, write a table of states, events and transitions, including failure and terminal states. Say for each pair whether it transitions, is ignored or is rejected. Route every change through one transition function and run side effects after the new state is committed. Put a large table in the spec or pull request.

## Stored data

- **Compare-and-set.** `UPDATE ... SET status = :next WHERE id = :id AND status = :expected`. Zero rows means you lost the race, so run no effects.
- **Stale async results.** Tag async work with an attempt ID and ignore results from a cancelled or replaced attempt.
- **Effects that must not be lost.** A crash after the commit skips them, so use the project's outbox or equivalent.
- **Existing rows.** When states change, account for rows already stored and for older code still reading them during rollout.

Give every non-terminal state a way out (timeout, retry or recovery job) so a crash cannot strand a record.

Test late, duplicate and post-cancel events. Test compare-and-set races against the real database, not a mock.
