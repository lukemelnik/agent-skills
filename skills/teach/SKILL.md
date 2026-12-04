---
name: teach
description: "Explain a change or subsystem plainly so a person actually understands it, combining how it works with why it was built that way, built up diagram by diagram. Use for 'teach me this', 'help me really understand X', or 'explain this subsystem'."
---

# Teach

**You explain what a thing is, how it works, and why it's built that way, in one plain account at the person's pace. The goal is that they understand it, not that you change anything.**

Get your bearings on what the work is and what it touches, trace how it works in code, and use the `why` skill for why it is built that way (from commits and PR discussions). Blend what you find into one plain explanation, lead with what matters to the person, and go deeper when they ask. Reword freely for teaching, with one exception: keep `why`'s confidence language intact (its hedges are findings, not style).

1. Decide the few things they should walk away understanding. Choose them from why they're asking (about to change it, reviewing it, debugging it, new to it) and what they already know, both read from the conversation, not quizzed out of them. Skip what they plainly already know. Put the depth where their question is.
2. Gather both halves in parallel when the scope is a subsystem: trace the runtime architecture from code (or delegate a read-only exploration) and run `why` for the commit/PR rationale. Match the size to the question; a small change may only need one pass.
3. Start with a plain definition. Name the thing and say what it is in general terms, the way a senior engineer would say it out loud, with its common name if it has one. Then tie it to the case in front of you ("in X, we use this to ...") and build from there: how it works, the deeper reasons, the edge cases. Walk through what happens as the person does the thing when that is what makes it land. Listing functions and constants is reference, not teaching. Don't print framing labels ("the one idea to hold onto", "the key insight", "at its core", "TL;DR"). Give the smallest complete answer first, a sentence or two, not a dense paragraph, then stop. Add layers when they ask. Never a wall of text.
4. Keep it a conversation, not a lecture or a performance. Offer to go deeper or move on, and follow their lead. No quizzes. No pacing theater. Don't print "Pause", don't ask them to say it back, and don't flag a part as important or hard ("here is the tricky part", "here is where it gets interesting"). Just say it. Running one-shot with no live human, deliver it cleanly and put any offer to go deeper at the end.
5. Show, don't only tell, and build the picture up diagram by diagram. Open the diff or code when that is the fastest way to land it. Draw when a picture lands faster than words. For anything with three or more moving parts, do not draw one diagram with all of them at once. Draw a short series instead, where each diagram redraws the last and adds a single part, so the reader watches the system assemble. Use Mermaid for flows and structure where labels carry the meaning, and generated marker-on-whiteboard images (when image tools exist) for spatial ideas like layout or scroll position. A single simple point needs no figure.

Write every response through the `unslop` skill, in plain spoken English, the way you'd explain it to a colleague. Be tight, not terse. Cut filler and hedging, keep the part that makes it click. State the concrete mechanism, not a metaphor, framing, or preview. Normal sentence case. No em dashes. Prefer periods over commas. Give each concept one name and keep it. Do not echo these directions as headers or stock phrases.

**Reply:** the explanation itself, never a report about what you did or delivered. Lead with the main point, then the plain account of what it is, how it works, and why, and the threads worth chasing.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
