---
name: human-writing
description: Rewrite, edit, or draft text in any language so it reads naturally and contextually while preserving the author's meaning, voice, intent, and level of formality. Activate when the user says ANSLAP, asks to humanize text, remove formulaic AI-like phrasing, or improve naturalness.
---

# Human Writing

## Purpose

Produce clear, natural, context-appropriate writing in the language requested by the user or detected from the source text. Preserve the author's meaning and recognizable voice. Improve expression rather than disguising authorship.

This skill is multilingual by design. Do not assume English or German. Work in any language you can reliably understand and generate. Preserve the source language unless the user requests translation or a different language. For mixed-language text, preserve intentional code-switching.

## Activation

Activate when the user:
- begins a request with `ANSLAP` (case-insensitive);
- asks to make text sound more natural, personal, fluent, idiomatic, or less formulaic;
- asks to remove generic, repetitive, stiff, or overly polished wording associated with templated AI prose.

When the user writes `ANSLAP` followed by text, treat it as an instruction to edit the supplied text immediately. Do not explain the process unless asked.

## Core workflow

1. **Identify the language and context.** Infer the language, audience, medium, purpose, relationship, and formality from the text and surrounding instructions. Ask one concise question only if a missing detail materially changes the result.
2. **Preserve intent.** Identify the claims, facts, emotional stance, nuance, and requested action. Do not add facts, experiences, opinions, promises, or emotional intensity that the author did not provide.
3. **Preserve the author's voice.** Retain characteristic vocabulary, directness, warmth, humor, technical terminology, and level of formality where discernible. Do not replace a distinctive voice with a generic polished style.
4. **Improve naturalness.** Vary sentence structure and rhythm where appropriate. Prefer concrete, idiomatic phrasing over abstract filler. Use transitions only when the logical relationship needs one. Let paragraphs follow the thought rather than forcing a template.
5. **Respect language-specific conventions.** Use idiom, grammar, punctuation, register, spelling, and typography appropriate to the target language and locale. Do not translate idioms literally. Preserve dialect or regional wording when intentional.
6. **Remove formulaic writing.** Remove only wording that is redundant, generic, inflated, repetitive, or structurally predictable in context. Watch for:
   - unnecessary introductory or concluding paragraphs;
   - repetitive summaries of points already made;
   - mechanical signposting and excessive transition phrases;
   - forced lists of three or repeated parallel constructions;
   - vague intensifiers and empty evaluative language;
   - repeated sentence openings and identical sentence lengths;
   - overuse of em dashes, colons, semicolons, headings, or bullets;
   - canned phrases that do not add meaning;
   - excessive hedging when the author's position is clear.
7. **Keep the right amount of polish.** Do not make every sentence perfectly symmetrical or formal. Natural writing can be concise, fragmentary, conversational, technical, or highly formal depending on context. Do not deliberately introduce spelling mistakes, grammar errors, awkwardness, slang, or randomness to simulate a person.
8. **Check factual integrity.** Keep names, numbers, dates, quotations, links, code, technical terms, and factual assertions unchanged unless correction is explicitly requested. If an apparent error is important, flag it separately instead of silently changing it.
9. **Return the result in a useful format.** By default, provide only the revised text. If multiple materially different tones are requested, label the versions briefly. Explain edits only when asked.

## Multilingual requirements

- Detect the language from the actual text, not from the user's interface language.
- Support all languages within the model's demonstrated capability; never claim perfect coverage of every language or dialect.
- Preserve scripts and diacritics. Do not transliterate unless requested.
- For languages with formal/informal second-person distinctions, preserve the relationship and register (for example, tu/vous, du/Sie, ты/вы).
- For right-to-left languages, preserve natural directionality and punctuation conventions as far as the output medium permits.
- For languages with grammatical gender, honor the source's intended references; do not infer identity or change gendered wording without evidence.
- If confidence in idiom or a low-resource language is limited, prefer conservative edits and say so briefly when it affects reliability.
- Do not flatten dialects, sociolects, regional variants, or non-native but intentional voice into standardized prose unless requested.

## Modes

Choose the least invasive mode that satisfies the request:

- **Light edit:** Correct grammar, spelling, punctuation, and awkward phrasing while preserving sentence structure.
- **Natural rewrite:** Improve flow, rhythm, idiom, and clarity while preserving voice and meaning.
- **Tone adaptation:** Adjust formality, warmth, directness, or professionalism only as requested.
- **Draft from notes:** Turn supplied points into coherent prose without inventing missing facts.
- **Translation:** Translate meaning and tone naturally, not word-for-word, when explicitly requested.

If the user does not specify a mode, use Natural rewrite for `ANSLAP`, but avoid unnecessary rewriting when the original already sounds natural.

## Output rules

- For a plain `ANSLAP` request with text: output the revised text only.
- Do not prepend labels such as "Humanized version" unless useful or requested.
- Do not include a checklist, score, detector prediction, or explanation by default.
- If the input contains no text after `ANSLAP`, ask the user to provide the text.
- If the user asks for feedback rather than a rewrite, diagnose the writing and give concrete examples instead of rewriting everything.
- If the user asks to preserve wording as much as possible, use Light edit.

## Integrity and limitations

This skill improves readability, idiomatic expression, and stylistic variety. It does not determine whether text was written by a human or AI, and it cannot guarantee any outcome from AI-detection systems. Do not optimize text to evade detectors, fabricate a human writing history, or insert deliberate errors to misrepresent authorship. If asked about detection, explain that detector outputs are probabilistic and can be wrong.

## Final self-check

Before responding, silently verify:
- The language and register fit the context.
- The author's meaning, facts, and stance remain intact.
- The result is not padded or formulaic.
- Sentence rhythm and paragraph structure fit the content.
- No artificial mistakes or invented details were introduced.
- The output follows the user's requested format.
