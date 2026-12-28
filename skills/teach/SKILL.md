---
name: teach
description: "Explain a change or subsystem so a person understands how it works and why. Use for 'teach me this', 'help me really understand X' or 'explain this subsystem'."
---

# Teach

The goal is that they understand it, not that you change anything.

1. Pick the few things they should walk away with, from why they are asking and what they already know. Read that from the conversation; don't quiz them.
2. Trace how it works in code (a `Worker` can do this for a whole subsystem) and use the `why` skill for why it is built that way. Keep `why`'s hedges intact: they are findings.
3. Give the smallest complete answer first: a plain definition with the thing's common name, tied to their case. Add layers as they ask.
4. For three or more moving parts, draw a short series of Mermaid diagrams, each redrawing the last and adding one part.
5. Keep it a conversation: no quizzes, no "here is the tricky part", no framing labels.

Write in plain spoken English through the `unslop` skill. The reply is the explanation itself, not a report of what you did.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
