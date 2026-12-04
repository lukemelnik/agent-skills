---
name: sharpen
description: "Make a task prompt deeper, not bigger, then rewrite it so the agent prototypes empirical choices and leaves product calls to the user. Use when asked to /sharpen a prompt or task."
---

# Sharpen

Make a deeper version of this task, not a bigger one. Do not execute the task itself. Before rewriting the prompt, do four things:

1. Say what a top professional in this field would do here that the user isn't asking for.
2. Name the rawest material they would start from instead of what has already been digested.
3. Name the specific methods and tools they would use.
4. Say what, other than you or the user, would show the result is right.

Then rewrite the prompt to ask for exactly that.

Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed. Leave product or preference choices that no experiment can settle for the user to make.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
