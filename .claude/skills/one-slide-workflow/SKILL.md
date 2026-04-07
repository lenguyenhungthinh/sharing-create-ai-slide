---
name: one-slide-workflow
description: Create or restyle Ocean Network Express (ONE) presentation slides. Use when Codex needs to build a new slide deck, revise an existing presentation, convert rough notes into slides, or improve slide structure while keeping a consistent ONE-branded look across cover pages, outline slides, content slides, and reviewer-note callouts.
---

# One Slide Workflow

## Overview

Use this skill for presentation work that should look like it belongs to Ocean Network Express. Always pair it with `$one-brand-system` so the deck inherits the same brand palette, page composition, and visual hierarchy.

Read [references/slide-patterns.md](references/slide-patterns.md) before drafting or restyling the deck.

When generating pptxgen code for a cover or section-divider slide, read [references/slide-templates.md](references/slide-templates.md) — it contains the exact, copy-ready pptxgen implementations for Page 1 (Title slide) and Page 3 (Section Title slide) extracted from the canonical `template.js`.

## Required Brand Step

Before making slide-level design decisions, apply `$one-brand-system` and follow its guidance. If there is any conflict between ad hoc deck styling and the company brand, prefer `$one-brand-system` unless the user explicitly asks for a deviation.

## Default Workflow

1. Understand the deck goal, audience, and speaking context.
2. Apply `$one-brand-system`.
3. Read [references/slide-patterns.md](references/slide-patterns.md).
4. For cover or section-divider slides, read [references/slide-templates.md](references/slide-templates.md) and use the exact pptxgen code patterns there.
5. Choose the deck structure:
   - Title or cover slide
   - Agenda or outline slide
   - Content slides
   - Closing or Q&A slide
5. Draft the deck in low-noise, presentation-ready language.
6. Apply ONE styling consistently across all slides.
7. Check density, readability, and visual rhythm before finalizing.

## Slide Composition Rules

### Title and Cover Slides

- Use a full magenta background.
- Place the main title in large white text on the left.
- Keep subtitles or meta information smaller and lighter.
- Place a large pale brand mark, typographic block, or logo area on the right.
- If you render `ONE` as text, keep it on a single line, give it enough box width to avoid wrapping, and separate it clearly from any supporting wordmark text below.
- Avoid clutter. The title slide should communicate one strong message.

### Outline or Agenda Slides

- Use a white background.
- Use a magenta title near the top.
- Add a dark horizontal rule below the top heading area.
- Keep list styling clean and left-aligned.
- Use red only if the slide contains reviewer guidance or urgent notes.

### Content Slides

- Keep backgrounds white unless the slide is intentionally acting as a section divider.
- Use magenta for slide titles and key labels.
- Use dark text for body content.
- Prefer simple hierarchy over decorative cards or heavy gradients.
- If the slide is dense, simplify layout before adding visual treatment.

### Closing Slides

- Return to the high-contrast cover-slide language.
- Use a short closing message, thank-you, or Q&A prompt.
- Keep the final slide strong and minimal.

## Writing Guidance

- Write for fast scanning during live presentation.
- Keep bullets short and speakable.
- Prefer one idea per slide when possible.
- If the source material is dense, convert paragraphs into grouped points rather than copying prose.

## Restyling Existing Decks

- Preserve the content order unless the user asks for narrative restructuring.
- Replace generic blue, purple, or gradient-heavy themes with ONE styling.
- Normalize titles, divider placement, footer treatment, and accent usage across the full deck.
- If logos or exact templates are unavailable, use the ONE visual system anyway and note the missing assets briefly.
- Fix any oversized hero text that wraps, overlaps, or collides before considering the deck finished.

## Output Checklist

- Did the workflow start from `$one-brand-system`?
- Does the cover slide feel bold and unmistakably ONE?
- Do content slides feel clean, white, structured, and easy to scan?
- Are magenta and dark neutrals doing most of the visual work?
- Is red limited to notes, warnings, or review emphasis?
- Is the deck presentation-ready instead of just aesthetically branded?
