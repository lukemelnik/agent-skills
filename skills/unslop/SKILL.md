---
name: unslop
description: "Cut AI writing tells from any prose, docs, copy or replies. Use when asked to /unslop or tighten or clean up AI-sounding text."
---

# Unslop

Scan for these patterns, then rewrite. Preserve meaning and tone.

## Banned

- Words: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
- Metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel.
- "Serves as", "stands as", "boasts", "features" for "is" or "has". "Utilize" or "leverage" for "use".
- "Not just X, but Y". "From X to Y" unless both sit on a real scale.
- Trailing "-ing" phrases that add no fact ("highlighting...").
- Vague attributions ("experts believe"). Name the source or delete.
- Praise or agreement openers, chatbot closers ("Let me know if..."), generic conclusions.
- Filler ("it is important to note that", "in order to"). More than one hedge.

## Punctuation and format

- No em or en dashes, no hyphens as dashes, no parentheses in their place. Use a period or comma.
- A colon goes before a list or example, never mid-sentence as a connector.
- Sentence case headings. Straight quotes. No decorative emojis.
- No bolding every proper noun, and no bold label that restates its line.

## Sentences

- One idea each, in the active voice, with articles and verbs. Spell out arrows and abbreviations.
- Literal over figurative. Name the mechanism or number. Cut any sentence that could sit unchanged in another project's docs.
- One name per thing. Don't force ideas into threes.

*Adapted from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT; see [LICENSE-pstack.txt](LICENSE-pstack.txt)).*
