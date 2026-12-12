---
name: humanize
description: "Rewrite supplied text to remove formulaic AI phrasing while keeping its facts, meaning and voice. Use for «убери AI-слоп», humanize, de-AI or voice-matching requests. Not for writing new copy or fixing only spelling."
---

# Humanize

Make the smallest rewrite that fixes the problem. Return only the final text unless I ask what changed.

## Keep

- Facts, numbers, names, quotes, sources, conditions, caveats and the degree of certainty.
- Audience, genre, required structure, terminology, and the voice of the text or the sample I gave.

Never invent experience, opinions, sources or details to sound human. Do not add slang or mess. If the text
is vague because a fact is missing, leave it vague and point out the gap.

## Usual problems

- Inflated importance: pivotal, testament, groundbreaking, seamless.
- A conclusion or slogan placed before the facts that support it.
- "Not just X, but Y", groups of three for rhythm, false "from X to Y" ranges.
- Unnamed experts, and meaning attached through an "-ing" clause.
- "Serves as" instead of "is"; a new synonym for the same thing in every sentence.
- Announcements such as "let's dive in" or "at its core"; upbeat endings with no content.
- A heading repeated by its first sentence; bold labels on every bullet; decorative emoji.
- Every sentence the same length and shape; stacked hedges; leftover chatbot phrases.

These are signals, not banned words. A list, a passive or a dash is fine where it works. If a passage still
sounds synthetic, say who did what, to what, and what changed, using only what the source contains.

Finally, compare with the original: no new claims, and no lost facts or caveats.

Adapted from [blader/humanizer](https://github.com/blader/humanizer), [MIT](LICENSE).
