# NOVA Slide Templates — Page 1 & Page 3

Extracted from `template.js`. Use these as the canonical pptxgen code patterns for the two most important branded slide types.

---

## Color Palette (Reference)

```js
const C = {
  navy:      "1E1B4B",   // deep indigo background (cover/section slides)
  iceBlue:   "C7D2FE",   // light indigo tint
  white:     "FFFFFF",
  accent:    "3730A3",   // dark indigo accent
  accentAlt: "EEF2FF",   // very light indigo tint
  dark:      "0F172A",   // near-black
  charcoal:  "334155",   // primary text (dark slate)
  gray:      "64748B",   // secondary text
  lightGray: "E2E8F0",   // borders / table separators
  cardBg:    "F8FAFC",   // panel backgrounds
  codeBg:    "312E81",   // code block background (deep indigo)
  codeText:  "EEF2FF",   // code block text
  paleBrand: "C7D2FE",   // pale indigo for hero marks
  note:      "DC2626",   // warnings / reviewer emphasis
  cyan:      "06B6D4",   // secondary accent for tags/highlights
  indigo:    "4F46E5",   // primary brand indigo (titles)
};
const FONT_TITLE = "Arial";
const FONT_BODY  = "Arial";
const W = 10;      // slide width (inches, 16x9)
const H = 5.625;   // slide height (inches, 16x9)
```

---

## Page 1 — Title / Cover Slide

**Design intent:** Full deep indigo background, bold white main title left-aligned, pale brand mark ("BUILD SMARTER, TOGETHER." + "NOVA" + "NOVA DIGITAL") anchored on the right. Two subtitle lines and a subdued footer.

```js
// ─── HELPERS used by both slide types ────────────────────────────────────────

function addFooter(slide) {
  slide.addText("Copyright © NOVA Digital. All Rights Reserved", {
    x: W - 4.0, y: H - 0.22, w: 3.8, h: 0.16,
    fontSize: 6.5, color: C.gray, fontFace: FONT_BODY, align: "right", margin: 0,
  });
}

// Renders the three-part pale brand hero mark (tagline, "NOVA", wordmark)
function addBrandHeroMark(slide, topY = 0.78, wordY = 2.22) {
  slide.addText("BUILD SMARTER, TOGETHER.", {
    x: 6.25, y: topY, w: 3.35, h: 0.35,
    fontSize: 16, bold: true, color: C.paleBrand, fontFace: FONT_BODY, align: "left", margin: 0,
  });
  slide.addText("NOVA", {
    x: 6.15, y: wordY, w: 3.75, h: 1.2,
    fontSize: 100, bold: true, color: C.paleBrand, fontFace: FONT_TITLE, margin: 0, fit: "shrink",
  });
  slide.addText("NOVA DIGITAL", {
    x: 6.32, y: wordY + 1.28, w: 3.2, h: 0.42,
    fontSize: 14, bold: true, color: C.paleBrand, fontFace: FONT_BODY, margin: 0, fit: "shrink",
  });
}

// ─── PAGE 1: TITLE SLIDE ──────────────────────────────────────────────────────

function makeTitleSlide(pres) {
  const slide = pres.addSlide();
  slide.background = { color: C.navy };      // full deep indigo background
  addBrandHeroMark(slide);                   // pale brand block — right side

  // Main title (large white, left side)
  slide.addText("Mastering AI Agents", {
    x: 0.6, y: 2.0, w: 5.2, h: 0.75,
    fontSize: 33, bold: true, fontFace: FONT_TITLE, color: C.white, margin: 0,
  });

  // Subtitle line
  slide.addText("for Software Engineering", {
    x: 0.6, y: 2.92, w: 5.2, h: 0.52,
    fontSize: 23, bold: false, fontFace: FONT_TITLE, color: C.accentAlt, margin: 0,
  });

  // Tool / product tag line
  slide.addText("GitHub Copilot  ·  Claude Code  ·  Claude Code on GitHub Copilot", {
    x: 0.6, y: 4.65, w: 5.3, h: 0.22,
    fontSize: 11, color: C.accentAlt, fontFace: FONT_BODY, margin: 0,
  });

  // Audience note (italic, smallest)
  slide.addText("For engineering leads and senior developers who want AI to improve team effectiveness", {
    x: 0.6, y: 4.95, w: 5.7, h: 0.28,
    fontSize: 10, italic: true, color: C.accentAlt, fontFace: FONT_BODY, margin: 0,
  });

  addFooter(slide);
  return slide;
}
```

### Title slide — layout summary

| Zone | Content | Style |
|------|---------|-------|
| Background | Full slide | Deep indigo (#1E1B4B) |
| Left (x 0.6, y 2.0) | Main title | Arial 33pt bold white |
| Left (x 0.6, y 2.92) | Subtitle | Arial 23pt light accentAlt |
| Left (x 0.6, y 4.65) | Product tags | Arial 11pt accentAlt |
| Left (x 0.6, y 4.95) | Audience note | Arial 10pt italic accentAlt |
| Right (x 6.15–9.55) | Brand hero mark | Pale (#C7D2FE): tagline + NOVA + wordmark |
| Footer | Copyright | 6.5pt gray, right-aligned |

### Adapting for a different deck title

Replace only the text strings. Do **not** change positions, font sizes, or colors unless the user explicitly asks for a variation.

```
"Mastering AI Agents"            → your deck title
"for Software Engineering"       → your subtitle
"GitHub Copilot · Claude Code…"  → your tag line or product list (or omit)
"For engineering leads…"         → your audience statement (or omit)
```

---

## Page 3 — Section Title Slide (Divider)

**Design intent:** Same full deep indigo background as the cover. The brand hero mark shifts slightly upward. A small section label ("Section N") appears above the section title, giving a clear chapter-entry feel.

```js
// ─── PAGE 3: SECTION TITLE SLIDE ─────────────────────────────────────────────

function makeSectionTitleSlide(pres, sectionNum, title, subtitle) {
  const slide = pres.addSlide();
  slide.background = { color: C.navy };          // same deep indigo as cover
  addBrandHeroMark(slide, 0.82, 2.32);           // hero mark (slightly adjusted topY/wordY)

  // Section label — small, light, letter-spaced
  slide.addText(`Section ${sectionNum}`, {
    x: 0.6, y: 1.75, w: 3.1, h: 0.28,
    fontSize: 11, bold: true, color: C.accentAlt, fontFace: FONT_BODY,
    charSpacing: 3, margin: 0,
  });

  // Section title — large white
  slide.addText(title, {
    x: 0.6, y: 2.25, w: 5.2, h: 0.95,
    fontSize: 32, bold: true, fontFace: FONT_TITLE, color: C.white, margin: 0,
  });

  // Optional subtitle — italic accentAlt
  if (subtitle) {
    slide.addText(subtitle, {
      x: 0.6, y: 3.28, w: 5.2, h: 0.38,
      fontSize: 14, color: C.accentAlt, fontFace: FONT_BODY, italic: true, margin: 0,
    });
  }

  addFooter(slide);
  return slide;
}
```

### Section title slide — layout summary

| Zone | Content | Style |
|------|---------|-------|
| Background | Full slide | Deep indigo (#1E1B4B) |
| Left (x 0.6, y 1.75) | "Section N" label | Arial 11pt bold accentAlt, charSpacing 3 |
| Left (x 0.6, y 2.25) | Section title | Arial 32pt bold white |
| Left (x 0.6, y 3.28) | Subtitle (optional) | Arial 14pt italic accentAlt |
| Right | Brand hero mark | Same as cover, topY=0.82, wordY=2.32 |
| Footer | Copyright | Same as cover |

### Difference from page 1

- `addBrandHeroMark` called with `(slide, 0.82, 2.32)` instead of defaults `(slide, 0.78, 2.22)` — the mark shifts 0.04–0.10 inches lower to avoid colliding with the taller left content block.
- No product tag line or audience note.
- "Section N" label uses `charSpacing: 3` for a deliberate chapter-heading feel.

### Adapting for a different section

```js
makeSectionTitleSlide(pres, 3, "Your Section Title", "Optional one-line subtitle");
// subtitle can be omitted (pass null or undefined)
```

---

## When to use each

| Slide | Use when |
|-------|----------|
| Title slide (page 1) | Opening the deck — once per presentation |
| Section title slide (page 3) | Introducing a new chapter or major topic shift — use one per section |

Both slides share the same visual vocabulary (deep indigo background, brand hero mark, pale accent text). This visual consistency signals "we are between content" and gives the audience a moment to reset.

### Difference from page 1

- `addBrandHeroMark` called with `(slide, 0.82, 2.32)` instead of defaults `(slide, 0.78, 2.22)` — the mark shifts 0.04–0.10 inches lower to avoid colliding with the taller left content block.
- No product tag line or audience note.
- "Section N" label uses `charSpacing: 3` for a deliberate chapter-heading feel.

### Adapting for a different section

```js
makeSectionTitleSlide(pres, 3, "Your Section Title", "Optional one-line subtitle");
// subtitle can be omitted (pass null or undefined)
```

---

## When to use each

| Slide | Use when |
|-------|----------|
| Title slide (page 1) | Opening the deck — once per presentation |
| Section title slide (page 3) | Introducing a new chapter or major topic shift — use one per section |

Both slides share the same visual vocabulary (magenta background, brand hero mark, pale accent text). This visual consistency signals "we are between content" and gives the audience a moment to reset.
