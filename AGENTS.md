# Claude Code Instructions

## Setup

All skills are bundled locally in `.claude/skills/` — no plugin installation required. Clone and open in Claude Code; everything works immediately.

## Skills to Use

This workspace supports two types of slide output. Use the right skill for each:

- **`pptx`** — Create `.pptx` files (PowerPoint). Use when the user wants a file they can open in PowerPoint/Keynote or share as an editable deck.
- **`revealjs`** — Create HTML presentations (reveal.js). Use when the user wants a browser-based slideshow they can present directly or host online. No install required — just open the HTML file.
- **`nova-brand-system`** & **`nova-slide-workflow`** — Organization branding skills (NOVA Digital brand). Use when applying company branding to slides or other deliverables. Users can customize these to match their own organization's brand.
- **`skill-creator`** — Use to create or modify skills, e.g., replacing `nova-brand-system` with a custom branding skill for a different organization.

## Superpowers Workflow

The full superpowers toolkit is bundled locally (`superpowers:brainstorming`, `superpowers:writing-plans`, `superpowers:executing-plans`, and 11 more). Use these for structured brainstorming, planning, and implementation workflows.

## Slide Creation Workflow (for new users)

When a user asks to create a presentation or slides, follow this order:

1. **Brainstorm** (`superpowers:brainstorming`) — Before anything else, gather:
   - Topic and key message
   - Target audience
   - Number of slides (approximate)
   - Tone (formal, casual, technical, executive)
   - Branding requirements (company colors, logo, style guide)

2. **Choose output format** — Ask the user which format they need:
   - **PowerPoint / Keynote** → use `pptx` skill (outputs `.pptx`, editable in Office apps)
   - **Browser / Web / Online presentation** → use `revealjs` skill (outputs `HTML`, opens in any browser, no install needed)
   - If unsure, recommend **revealjs** for presenting live and **pptx** for sharing/editing.

3. **Apply branding** — If using NOVA brand, invoke `nova-brand-system` and `nova-slide-workflow`. Otherwise, pick a color palette and font pairing that matches the topic (both skills have guidelines for this).

4. **Create the deck** — Follow the chosen skill's workflow exactly:
   - `pptx`: generate with pptxgenjs or edit a template
   - `revealjs`: scaffold with `create-presentation.js`, fill HTML content slide by slide, customize CSS

5. **QA — visual inspection is mandatory:**
   - `pptx`: convert to images with LibreOffice + pdftoppm, inspect every slide
   - `revealjs`: run overflow checker, capture screenshots with decktape, inspect every slide
   - Fix issues and re-verify. Do not declare success after only one pass.

6. **Handoff** — Tell the user how to use the output:
   - `pptx`: open in PowerPoint or Keynote
   - `revealjs`: open `presentation.html` in a browser; offer the inline browser editor (`edit-html.js`) for wordsmithing

**Key rules:**
- Always ask format, topic, audience, and slide count before starting — never assume.
- Never create text-only slides — every slide needs a visual element (image, icon, chart, or shape).
- Never declare success without completing at least one visual QA cycle.
- If the user provides content (notes, doc, bullet points), summarize and restructure it for slides — don't copy prose verbatim.
