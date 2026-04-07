# NOVA Slide Templates — Page 1, Page 2 & Page 3

Canonical pptxgen code patterns for the three core NOVA Digital slide types. Use these in `template.js` as the starting point for every deck.

---

## Color Palette (Reference)

```js
const C = {
  navy:      "1E1B4B",   // deep indigo — cover/section backgrounds
  indigo:    "4F46E5",   // vivid indigo — titles, key labels
  indigoDark:"3730A3",   // dark indigo — hover, strong emphasis
  iceBlue:   "C7D2FE",   // light indigo tint — hero marks, secondary text on dark
  white:     "FFFFFF",   // page background, reversed text
  offWhite:  "F8FAFC",   // subtle panel background
  cyan:      "06B6D4",   // bright cyan — accent stripe, tags, highlights
  cyanLight: "A5F3FC",   // very light cyan — icon tints
  dark:      "0F172A",   // near-black — strong dividers
  charcoal:  "334155",   // primary body text
  gray:      "64748B",   // secondary / footer text
  lightGray: "E2E8F0",   // borders, table separators
  codeBg:    "312E81",   // code block background
  codeText:  "EEF2FF",   // code block text
  note:      "DC2626",   // warnings / reviewer emphasis only
};
const FONT_TITLE = "Arial";
const FONT_BODY  = "Arial";
const W = 10;      // slide width  (inches, 16:9)
const H = 5.625;   // slide height (inches, 16:9)
```

---

## Shared Helpers

```js
// ─── FOOTER ──────────────────────────────────────────────────────────────────
function addFooter(slide, light = false) {
  // Cyan dot separator + copyright
  slide.addText("● ", {
    x: W - 4.6, y: H - 0.22, w: 0.18, h: 0.16,
    fontSize: 5, color: C.cyan, fontFace: FONT_BODY, align: "right", margin: 0,
  });
  slide.addText("© NOVA Digital. All Rights Reserved", {
    x: W - 4.4, y: H - 0.22, w: 4.1, h: 0.16,
    fontSize: 6.5, color: light ? C.iceBlue : C.gray,
    fontFace: FONT_BODY, align: "right", margin: 0,
  });
}

// ─── CYAN ACCENT STRIPE (left edge) — used on cover/section slides ────────────
function addAccentStripe(slide) {
  slide.addShape(pres.ShapeType.rect, {
    x: 0, y: 0, w: 0.06, h: H,
    fill: { color: C.cyan },
    line: { type: "none" },
  });
}

// ─── NOVA HERO MARK (right side) — used on cover/section slides ──────────────
function addBrandHeroMark(slide, topY = 0.70, wordY = 2.10) {
  // Tagline
  slide.addText("BUILD SMARTER, TOGETHER.", {
    x: 6.3, y: topY, w: 3.4, h: 0.30,
    fontSize: 11, bold: true, color: C.iceBlue,
    fontFace: FONT_BODY, align: "left", charSpacing: 2, margin: 0,
  });
  // Cyan rule under tagline
  slide.addShape(pres.ShapeType.rect, {
    x: 6.3, y: topY + 0.34, w: 3.4, h: 0.025,
    fill: { color: C.cyan },
    line: { type: "none" },
  });
  // "NOVA" wordmark — large pale indigo
  slide.addText("NOVA", {
    x: 6.15, y: wordY, w: 3.8, h: 1.15,
    fontSize: 96, bold: true, color: C.iceBlue,
    fontFace: FONT_TITLE, margin: 0, fit: "shrink",
  });
  // "NOVA DIGITAL" sub-wordmark
  slide.addText("NOVA DIGITAL", {
    x: 6.32, y: wordY + 1.20, w: 3.3, h: 0.38,
    fontSize: 13, bold: true, color: C.iceBlue,
    charSpacing: 3, fontFace: FONT_BODY, margin: 0, fit: "shrink",
  });
}
```

---

## Page 1 — Title / Cover Slide

**Design intent:** Deep indigo canvas. Cyan accent stripe on the far left edge. White main title left-aligned with a vivid indigo subtitle. Pale NOVA brand hero mark anchored on the right.

```js
function makeTitleSlide(pres) {
  const slide = pres.addSlide();
  slide.background = { color: C.navy };

  addAccentStripe(slide);          // cyan left-edge stripe
  addBrandHeroMark(slide);         // pale brand block — right side

  // Pre-title eyebrow (optional — cyan, letter-spaced)
  slide.addText("NOVA DIGITAL  ·  SHARING SESSION", {
    x: 0.55, y: 1.55, w: 5.2, h: 0.24,
    fontSize: 9, color: C.cyan, fontFace: FONT_BODY,
    charSpacing: 2, bold: true, margin: 0,
  });

  // Main title — large white, bold
  slide.addText("Mastering AI Agents", {
    x: 0.55, y: 1.95, w: 5.3, h: 0.85,
    fontSize: 36, bold: true, fontFace: FONT_TITLE, color: C.white, margin: 0,
  });

  // Subtitle — vivid indigo (not pale, so it reads as a brand accent)
  slide.addText("for Software Engineering", {
    x: 0.55, y: 2.93, w: 5.3, h: 0.52,
    fontSize: 22, bold: false, fontFace: FONT_TITLE, color: "818CF8", margin: 0,
  });

  // Thin white rule separating title block from meta
  slide.addShape(pres.ShapeType.rect, {
    x: 0.55, y: 3.55, w: 2.8, h: 0.018,
    fill: { color: C.iceBlue },
    line: { type: "none" },
  });

  // Tool tag line
  slide.addText("GitHub Copilot  ·  Claude Code  ·  Claude Code on GitHub Copilot", {
    x: 0.55, y: 3.66, w: 5.3, h: 0.22,
    fontSize: 10, color: C.iceBlue, fontFace: FONT_BODY, margin: 0,
  });

  // Audience note (italic, smallest)
  slide.addText("For engineering leads and senior developers who want AI to improve team effectiveness", {
    x: 0.55, y: 3.95, w: 5.6, h: 0.28,
    fontSize: 9.5, italic: true, color: C.iceBlue, fontFace: FONT_BODY, margin: 0,
  });

  addFooter(slide, true);   // light footer text on dark background
  return slide;
}
```

### Title slide — layout summary

| Zone | Content | Style |
|------|---------|-------|
| Background | Full slide | Deep indigo `#1E1B4B` |
| Left edge | Cyan stripe (w=0.06) | `#06B6D4` — structural brand signal |
| Left (x 0.55, y 1.55) | Eyebrow label | 9pt bold cyan, charSpacing 2 |
| Left (x 0.55, y 1.95) | Main title | Arial 36pt bold white |
| Left (x 0.55, y 2.93) | Subtitle | Arial 22pt `#818CF8` (mid-indigo) |
| Left (x 0.55, y 3.55) | Thin rule | `#C7D2FE`, h=0.018 |
| Left (x 0.55, y 3.66) | Product tags | 10pt iceBlue |
| Left (x 0.55, y 3.95) | Audience note | 9.5pt italic iceBlue |
| Right (x 6.15–9.95) | Brand hero mark | tagline + cyan rule + NOVA + NOVA DIGITAL |
| Footer | Copyright | 6.5pt iceBlue, right-aligned, cyan dot |

### Adapting for a different deck title

Replace text strings only. Do **not** change positions, sizes, or colors unless the user requests it.

```
"Mastering AI Agents"              → your deck title
"for Software Engineering"         → your subtitle
"NOVA DIGITAL  ·  SHARING SESSION" → your eyebrow / series label (or omit)
"GitHub Copilot · Claude Code…"    → tag line or tool list (or omit)
"For engineering leads…"           → audience statement (or omit)
```

---

## Page 2 — Content Slide

**Design intent:** Clean white canvas. Vivid indigo title with a thin cyan underline rule. Dark slate body text. Top-right micro NOVA wordmark as a quiet brand anchor. Suitable for bullets, two-column layouts, or key-takeaway structures.

```js
function makeContentSlide(pres, title, bodyLines = []) {
  const slide = pres.addSlide();
  slide.background = { color: C.white };

  // Top-right NOVA micro wordmark
  slide.addText("NOVA", {
    x: W - 1.1, y: 0.18, w: 0.88, h: 0.28,
    fontSize: 14, bold: true, color: C.indigo,
    fontFace: FONT_TITLE, align: "right", margin: 0,
  });

  // Slide title — vivid indigo
  slide.addText(title, {
    x: 0.55, y: 0.42, w: W - 1.4, h: 0.52,
    fontSize: 24, bold: true, fontFace: FONT_TITLE, color: C.indigo, margin: 0,
  });

  // Cyan accent rule under title
  slide.addShape(pres.ShapeType.rect, {
    x: 0.55, y: 0.97, w: W - 1.1, h: 0.04,
    fill: { color: C.cyan },
    line: { type: "none" },
  });

  // Dark rule (slightly thicker, below the cyan rule — optional for structure)
  slide.addShape(pres.ShapeType.rect, {
    x: 0.55, y: 1.03, w: W - 1.1, h: 0.012,
    fill: { color: C.dark },
    line: { type: "none" },
  });

  // Body content area — dark slate text
  if (bodyLines.length > 0) {
    const bullets = bodyLines.map(line => ({
      text: line,
      options: { bullet: { type: "bullet" }, fontSize: 16, color: C.charcoal, fontFace: FONT_BODY },
    }));
    slide.addText(bullets, {
      x: 0.55, y: 1.20, w: W - 1.1, h: H - 1.60,
      fontFace: FONT_BODY, fontSize: 16, color: C.charcoal,
      valign: "top", margin: [0, 0, 0, 0],
    });
  }

  addFooter(slide, false);   // dark footer on white background
  return slide;
}
```

### Content slide — layout summary

| Zone | Content | Style |
|------|---------|-------|
| Background | Full slide | White `#FFFFFF` |
| Top-right | "NOVA" micro mark | 14pt bold indigo, right-aligned |
| Top (x 0.55, y 0.42) | Slide title | Arial 24pt bold indigo `#4F46E5` |
| Rule (y 0.97) | Cyan accent line (h=0.04) | `#06B6D4` — brand accent |
| Rule (y 1.03) | Dark structure line (h=0.012) | `#0F172A` |
| Body (y 1.20+) | Bullet content | 16pt `#334155` dark slate |
| Footer | Copyright | 6.5pt gray, right-aligned, cyan dot |

### Adapting for content

```js
makeContentSlide(pres, "Your Slide Title", [
  "First key point",
  "Second key point",
  "Third key point",
]);
// For two-column or custom layouts, skip bodyLines and add elements manually
// after calling the function — the title bar and footer are already in place.
```

---

## Page 3 — Section Title Slide (Divider)

**Design intent:** Same deep indigo canvas as the cover. Cyan accent stripe on left edge. Section number rendered in cyan as a large transparent-feel numeral behind the section label — gives a chapter-entry feel without clutter.

```js
function makeSectionTitleSlide(pres, sectionNum, title, subtitle) {
  const slide = pres.addSlide();
  slide.background = { color: C.navy };

  addAccentStripe(slide);                    // cyan left-edge stripe
  addBrandHeroMark(slide, 0.85, 2.35);       // hero mark (shifted down slightly)

  // Ghost section number — large, pale, behind content
  slide.addText(String(sectionNum).padStart(2, "0"), {
    x: 0.3, y: 0.8, w: 2.0, h: 1.6,
    fontSize: 120, bold: true, color: "2D2B6B",   // very dark indigo — subtle ghost
    fontFace: FONT_TITLE, margin: 0, fit: "shrink",
  });

  // Section label — cyan, letter-spaced, above title
  slide.addText(`SECTION ${sectionNum}`, {
    x: 0.55, y: 1.65, w: 4.0, h: 0.28,
    fontSize: 10, bold: true, color: C.cyan,
    fontFace: FONT_BODY, charSpacing: 4, margin: 0,
  });

  // Section title — large white
  slide.addText(title, {
    x: 0.55, y: 2.05, w: 5.3, h: 1.0,
    fontSize: 32, bold: true, fontFace: FONT_TITLE, color: C.white, margin: 0,
  });

  // Optional subtitle
  if (subtitle) {
    slide.addText(subtitle, {
      x: 0.55, y: 3.15, w: 5.3, h: 0.40,
      fontSize: 14, color: "818CF8",   // mid-indigo — matches cover subtitle tone
      fontFace: FONT_BODY, italic: true, margin: 0,
    });
  }

  addFooter(slide, true);
  return slide;
}
```

### Section title slide — layout summary

| Zone | Content | Style |
|------|---------|-------|
| Background | Full slide | Deep indigo `#1E1B4B` |
| Left edge | Cyan stripe (w=0.06) | `#06B6D4` |
| Ghost (x 0.3, y 0.8) | Section number ghost | 120pt bold `#2D2B6B` (barely visible) |
| Left (x 0.55, y 1.65) | "SECTION N" label | 10pt bold cyan, charSpacing 4 |
| Left (x 0.55, y 2.05) | Section title | Arial 32pt bold white |
| Left (x 0.55, y 3.15) | Subtitle (optional) | 14pt italic `#818CF8` |
| Right | Brand hero mark | topY=0.85, wordY=2.35 |
| Footer | Copyright | iceBlue, cyan dot |

### Adapting for a different section

```js
makeSectionTitleSlide(pres, 3, "Your Section Title", "Optional one-line subtitle");
// Omit subtitle by passing null or undefined
```

---

## When to use each

| Slide | Use when |
|-------|----------|
| Title slide (Page 1) | Opening the deck — once per presentation |
| Content slide (Page 2) | Every regular content slide — bullets, comparisons, takeaways |
| Section divider (Page 3) | Introducing a new chapter — one per section |

All three slide types share the NOVA visual vocabulary: deep indigo for high-contrast moments, vivid indigo and cyan as the brand accent pair, white for clarity, and dark slate for readability. The cyan stripe on cover/section slides acts as a consistent structural signal that distinguishes framing slides from content slides at a glance.

---

