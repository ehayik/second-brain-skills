---
name: progressive-summarization
description: Turn a source or note into a layered, glanceable note using Progressive Summarization. Use when asked to progressively summarise, distil, or deepen a note or highlights.
---

# Progressive Summarization

A technique from Tiago Forte (Forte Labs) for designing discoverable notes. The guiding question: "How do I make what I'm consuming right now easily discoverable for my future self?"

## Principles

- The design of the individual note matters more than tags or notebooks.
- Balance discoverability (small, compressed, easy to scan) with understanding (context, details, examples, sources).
- Summarise in layers and keep every earlier layer, so compression never loses context.

## Layers

| Layer | What to do | Format |
|---|---|---|
| 0 | The original, full-length source. Do not alter it; link or cite it. | |
| 1 | Capture the passages that seem insightful, useful or interesting. | Plain text |
| 2 | Mark the best words, phrases and sentences within Layer 1. | **bold** |
| 3 | Mark the best of the bold. Use very sparingly. | ==highlight== |
| 4 | Short, informal executive summary at the top, in the reader's own words. | Bullets |
| 5 | Remix: turn the ideas into something new (post, sketch, slide, talk). | Separate piece |

Layer 3 is always a subset of Layer 2, and Layer 2 a subset of Layer 1.

## How deep to go

The more valuable a note, the more layers it gets. Most notes should stop early.

- Use the depth the user asks for.
- With no depth given, do Layers 1-3 and offer Layer 4.
- Do Layer 5 only when asked. Ask what form it should take and what the user wants to add from their own view.
- For an existing note, add only the next layer and leave earlier layers as they are. Do this when the note is being used for something, not for its own sake.

## Choosing what to keep

- The criterion is resonance. If the user has said what interests them or what project the note serves, select for that.
- If they have not, pick what is most surprising, useful or central, and say that these are your picks so they can change them.
- Respect the user's own highlights. Build the next layer from them rather than replacing them.
- Minimise marking at every layer. A good default (adjust on request): Layer 1 about 10-20% of the source, Layers 2 and 3 each about 10-20% of the layer below. Very short sources need not shrink this much.

## Accuracy

- Layer 1 passages are verbatim from the source. Never present a paraphrase as a quote.
- If the source is a link you cannot open, ask for the text. Do not summarise from memory.
- For copyrighted web pages you fetched yourself, do not copy out long passages: use paraphrased points and short quotes, label them as paraphrase, and link the source. Text the user supplied can be excerpted.

## Note template

```markdown
# <Title that says what the note is about>

Source: <link or citation>
Captured: <date>
Deepest layer: <1-4>

## Summary (Layer 4, only if done)
- <key point in plain words>

## Notes (Layers 1-3)
<excerpts, with **bold** and ==**highlight**==, grouped under short headings if long>
```

If the user's app does not render ==highlight==, use its own highlighter or a marker they prefer.

Mark a Layer 4 summary that you wrote as a draft, since it is meant to end up in the user's own words.

## Check before delivering

- Can the gist be read at a glance from the highlights (or summary) alone?
- Does each highlight make sense with the bold text around it?
- Is the source recorded, so full context can be recovered?

## References

- https://fortelabs.com/blog/progressive-summarization-a-practical-technique-for-designing-discoverable-notes/
- https://fortelabs.com/blog/progressive-summarization-ii-examples-and-metaphors/
- https://fortelabs.com/blog/progressive-summarization-iii-guidelines/
