---
name: mti-style
description: Apply MTI Technology (MTI Vietnam) brand styling to presentation slides, UI mockups, and visual deliverables. Use when creating or restyling slides, documents, or artifacts to match the MTI look and feel — dark charcoal cover slides, white content pages, MTI green titles and accents, yellow highlight dots, and the MTI logo placed on every slide.
---

# MTI Style

## Overview

Use this skill to make any visual output feel recognizably MTI Technology. The dominant brand signals are:
- **MTI green** (`#00a73c`) for titles, accents, and active elements
- **Dark charcoal** (`#2e333c`) for cover backgrounds and structural headers
- **White canvas** for content slides — clean, uncluttered, businesslike
- **Yellow gold** (`#fabe00`) for sparse accent dots and highlights
- **MTI logo** (`assets/mti-logo.png`) on every slide

Read [references/brand-guidelines.md](references/brand-guidelines.md) before making design decisions. It is the source of truth for palette, layout, typography, and logo usage.

For copy-ready pptxgenjs and reveal.js code patterns, read [references/slide-patterns.md](references/slide-patterns.md).

## Logo

The MTI logo is saved at `assets/mti-logo.png` (project root).

Visual: bold "MTI" white block letters on a black square, with a green wavy line and yellow dot accents — representing connectivity and smart digital services.

- Cover slide: place top-left, ~1.1 × 1.1 inches (pptxgenjs) or `width: 90px`
- Content slide: place bottom-right or top-right, small (~0.8 × 0.8 inches)
- Fallback if file missing: bold "MTI" text in white on a black square

## Working Style

- Apply MTI brand confidently. Do not fall back to generic blue or purple corporate themes.
- Preserve existing content structure unless the user asks for a broader redesign.
- Prefer a small number of strong brand moves over many decorative accents.
- Yellow is sparingly used — one or two touches per deck, not on every slide.
- Keep outputs presentation-ready, not experimental.

## Default Workflow

1. Identify the artifact type (pptx, reveal.js, UI mockup, document).
2. Read [references/brand-guidelines.md](references/brand-guidelines.md).
3. Load [references/slide-patterns.md](references/slide-patterns.md) for code patterns.
4. Map slides to their MTI pattern:
   - Cover / title slide → dark charcoal background, green bar, logo top-left
   - Content slide → white background, green title, charcoal rule, logo bottom-right
   - Section divider → green background, large white section name, optional yellow number
   - Note / warning → red label, used sparingly
5. Apply palette, spacing, dividers, logo, and footer from the reference.
6. Check that result reads as MTI, not generic enterprise.

## Slide Composition Rules

### Cover / Title Slides
- Background: `#2e333c` charcoal (preferred) or `#000000` black
- Green accent bar on the left edge (8–12px wide, full height)
- MTI logo: top-left corner, after the accent bar
- Title: large, white, bold, left-aligned
- Green underline accent below title
- Subtitle / date: muted gray (`#8c8c8c`), smaller

### Content Slides
- Background: `#ffffff` white
- Green top bar (8px, full width) at very top edge
- Slide title: `#00a73c` green, bold, left-aligned
- Charcoal horizontal rule (`#2e333c`) below title
- Body text: `#1f1f1f` near-black
- MTI logo: bottom-right, small and unobtrusive
- Use `#fabe00` yellow only for callout dots, key stat highlights, or icon accents

### Section Divider Slides
- Background: `#00a73c` green
- Section title: large, white, bold
- Optional section number in `#fabe00` yellow (large, behind or beside text)
- MTI logo: bottom corner

### Notes / Warnings
- Use `#d92d20` red labels or borders only
- Reserve for blockers, urgent items, or reviewer attention
- Never combine red and green as co-equal accents on the same slide

## Output Checklist

- Does the artifact clearly read as MTI Technology rather than generic enterprise design?
- Is MTI green used purposefully as the primary brand signal?
- Are cover slides dark, bold, and high-contrast?
- Are content slides mostly white, structured, and easy to scan?
- Is the MTI logo present on every slide?
- Is yellow used sparingly (not on every element)?
- Is red limited to notes and warnings?
- Did you avoid generic blue palettes, heavy gradients, and overly decorative styles?
