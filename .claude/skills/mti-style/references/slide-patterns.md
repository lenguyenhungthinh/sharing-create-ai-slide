# MTI Slide Patterns

Reference for pptxgenjs and reveal.js implementations following MTI brand guidelines.

## Color Constants

```js
const MTI = {
  green:    '#00a73c',  // primary brand
  charcoal: '#2e333c',  // dark background / header field
  black:    '#000000',  // logo field, strong dividers
  yellow:   '#fabe00',  // accent dots / highlights (sparse)
  white:    '#ffffff',
  offWhite: '#fafafa',
  bodyText: '#1f1f1f',
  mutedText:'#595959',
  border:   '#d9d9d9',
  red:      '#d92d20',  // warnings / errors only
};
```

## pptxgenjs Patterns

### Cover Slide (dark charcoal background)

```js
const slide = pptx.addSlide();

// Dark background
slide.addShape(pptx.ShapeType.rect, {
  x: 0, y: 0, w: '100%', h: '100%',
  fill: { color: '2e333c' }
});

// Green accent bar (left edge)
slide.addShape(pptx.ShapeType.rect, {
  x: 0, y: 0, w: 0.08, h: '100%',
  fill: { color: '00a73c' }
});

// MTI Logo (top-left, after green bar)
slide.addImage({
  path: 'assets/mti-logo.png',
  x: 0.2, y: 0.2, w: 1.1, h: 1.1
});

// Main title
slide.addText('YOUR TITLE HERE', {
  x: 0.3, y: 2.0, w: 8.0, h: 1.2,
  fontSize: 40, bold: true, color: 'FFFFFF',
  fontFace: 'Inter', align: 'left'
});

// Subtitle
slide.addText('Subtitle or date', {
  x: 0.3, y: 3.4, w: 7.0, h: 0.5,
  fontSize: 18, color: '8c8c8c',
  fontFace: 'Inter', align: 'left'
});

// Green underline accent
slide.addShape(pptx.ShapeType.rect, {
  x: 0.3, y: 3.2, w: 3.5, h: 0.05,
  fill: { color: '00a73c' }
});
```

### Content Slide (white background)

```js
const slide = pptx.addSlide();

// White background (default)
// Green top bar
slide.addShape(pptx.ShapeType.rect, {
  x: 0, y: 0, w: '100%', h: 0.08,
  fill: { color: '00a73c' }
});

// Slide title
slide.addText('Slide Title', {
  x: 0.4, y: 0.2, w: 8.5, h: 0.6,
  fontSize: 24, bold: true, color: '00a73c',
  fontFace: 'Inter', align: 'left'
});

// Charcoal divider rule
slide.addShape(pptx.ShapeType.rect, {
  x: 0.4, y: 0.9, w: 9.0, h: 0.03,
  fill: { color: '2e333c' }
});

// Body content area
slide.addText('Content here', {
  x: 0.4, y: 1.1, w: 8.7, h: 4.2,
  fontSize: 16, color: '1f1f1f',
  fontFace: 'Inter', align: 'left', valign: 'top'
});

// MTI Logo (bottom-right, small)
slide.addImage({
  path: 'assets/mti-logo.png',
  x: 8.9, y: 6.8, w: 0.8, h: 0.8
});
```

### Section Divider Slide (dark gradient background, ghost number)

Design: near-black → charcoal → dark forest green diagonal gradient. Ghost outlined
section number sits right. Yellow rule between label and title. Green→yellow stripe
along the bottom. MTI logo bottom-right.

```js
const slide = pptx.addSlide();

// Dark gradient background (approximate with charcoal)
slide.addShape(pptx.ShapeType.rect, {
  x: 0, y: 0, w: '100%', h: '100%',
  fill: { color: '1a2332' }
});

// "SECTION N" label — small caps, white muted
slide.addText('SECTION ' + sectionNum, {
  x: 0.6, y: 0.45, w: 5.0, h: 0.28,
  fontSize: 9, bold: true, color: 'FFFFFF',
  fontFace: 'Inter', align: 'left', charSpacing: 5,
  transparency: 40,
});

// Yellow accent rule
slide.addShape(pptx.ShapeType.rect, {
  x: 0.6, y: 0.85, w: 0.55, h: 0.04,
  fill: { color: 'fabe00' }
});

// Section title
slide.addText(sectionTitle, {
  x: 0.6, y: 1.05, w: 7.5, h: 1.1,
  fontSize: 38, bold: true, color: 'FFFFFF',
  fontFace: 'Inter', align: 'left'
});

// Subtitle (if any)
if (subtitle) {
  slide.addText(subtitle, {
    x: 0.6, y: 2.25, w: 7.5, h: 0.45,
    fontSize: 14, color: 'FFFFFF',
    fontFace: 'Inter', align: 'left', italic: true
  });
}

// Ghost section number — large, outline effect (use light color + low opacity)
slide.addText(String(sectionNum).padStart(2, '0'), {
  x: 5.8, y: 0.4, w: 4.0, h: 4.5,
  fontSize: 200, bold: true, color: '00a73c',
  fontFace: 'Inter', align: 'right', valign: 'middle',
  transparency: 80,
});

// Bottom stripe — green to yellow (use two adjacent rects to simulate)
slide.addShape(pptx.ShapeType.rect, {
  x: 0, y: 5.55, w: 7, h: 0.07,
  fill: { color: '00a73c' }
});
slide.addShape(pptx.ShapeType.rect, {
  x: 7, y: 5.55, w: 3, h: 0.07,
  fill: { color: 'fabe00' }
});

// MTI Logo (bottom-right)
slide.addImage({
  path: 'assets/mti-logo.png',
  x: 8.9, y: 4.9, w: 0.7, h: 0.7
});
```

## reveal.js Patterns

### CSS Variables (add to presentation styles)

```css
:root {
  --mti-green:    #00a73c;
  --mti-charcoal: #2e333c;
  --mti-black:    #000000;
  --mti-yellow:   #fabe00;
  --mti-white:    #ffffff;
  --mti-body:     #1f1f1f;
  --mti-muted:    #595959;
}
```

### Cover Slide HTML

```html
<section data-background-color="#2e333c" class="mti-cover">
  <div class="mti-accent-bar"></div>
  <img src="assets/mti-logo.png" class="mti-logo-cover" alt="MTI Logo">
  <h1 class="mti-title">YOUR TITLE HERE</h1>
  <div class="mti-title-underline"></div>
  <p class="mti-subtitle">Subtitle · Date · Presenter</p>
</section>
```

### Content Slide HTML

```html
<section class="mti-content">
  <div class="mti-top-bar"></div>
  <h2 class="mti-slide-title">Slide Title</h2>
  <hr class="mti-rule">
  <ul>
    <li>Point one</li>
    <li>Point two</li>
  </ul>
  <img src="assets/mti-logo.png" class="mti-logo-small" alt="MTI">
</section>
```

### reveal.js CSS

```css
/* MTI Cover */
.mti-cover .mti-accent-bar {
  position: absolute; left: 0; top: 0;
  width: 12px; height: 100%;
  background: #00a73c;
}
.mti-cover .mti-logo-cover {
  position: absolute; top: 24px; left: 24px;
  width: 90px; height: 90px;
}
.mti-cover .mti-title {
  color: #ffffff; font-size: 2.6em;
  text-align: left; font-weight: 700;
  margin-top: 1.2em;
}
.mti-cover .mti-title-underline {
  width: 240px; height: 4px;
  background: #00a73c; margin: 0.3em 0;
}
.mti-cover .mti-subtitle {
  color: #8c8c8c; font-size: 1em;
  text-align: left;
}

/* MTI Content */
.mti-content .mti-top-bar {
  position: absolute; top: 0; left: 0;
  width: 100%; height: 8px;
  background: #00a73c;
}
.mti-content .mti-slide-title {
  color: #00a73c; font-size: 1.6em;
  text-align: left; font-weight: 700;
  margin-top: 0.6em;
}
.mti-content .mti-rule {
  border: none; border-top: 2px solid #2e333c;
  margin: 0.4em 0 0.8em;
}
.mti-content .mti-logo-small {
  position: absolute; bottom: 16px; right: 16px;
  width: 52px; height: 52px;
}
.mti-content ul li { color: #1f1f1f; text-align: left; }
```

### Section Divider HTML

```html
<section class="section-divider" data-section-num="02">
  <p class="section-label">Section 2</p>
  <div class="section-number">02</div>
  <div class="section-divider-rule"></div>
  <h2>Section Title Here</h2>
  <p class="section-subtitle">Optional subtitle</p>
  <img src="assets/mti-logo.png" class="mti-logo-divider" alt="MTI"
       onerror="this.style.display='none'">
  <div class="slide-footer">Copyright © MTI Technology Co., Ltd. All Rights Reserved</div>
</section>
```

### Section Divider CSS

```css
.reveal .slides section.section-divider {
  background: linear-gradient(135deg, #1a2332 0%, #2e333c 60%, #1e3a2f 100%) !important;
  color: #ffffff;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 52px 72px;
  overflow: hidden;
}

/* Ghost outlined section number — right side */
.reveal .slides section.section-divider::before {
  content: attr(data-section-num);
  position: absolute;
  right: 6%; top: 50%;
  transform: translateY(-50%);
  font-size: 260pt;
  font-weight: 900;
  line-height: 1;
  color: transparent;
  -webkit-text-stroke: 2px rgba(0, 167, 60, 0.25);
  pointer-events: none;
  user-select: none;
  letter-spacing: -8px;
}

/* Bottom green→yellow gradient stripe */
.reveal .slides section.section-divider::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0;
  width: 100%; height: 6px;
  background: linear-gradient(90deg, #00a73c 0%, #fabe00 100%);
}

/* "SECTION N" label — small caps white */
.section-label,
.reveal .slides section.section-divider p.section-label {
  font-size: 8.5pt;
  color: #ffffff !important;
  font-weight: 700;
  letter-spacing: 5px;
  text-transform: uppercase;
  margin-bottom: 10px;
  position: relative;
  z-index: 1;
}

/* Hide the redundant .section-number div (number shown via ::before) */
.section-number { display: none; }

/* Yellow rule between label and title */
.section-divider-rule {
  width: 48px; height: 3px;
  background: #fabe00;
  margin: 12px 0 18px;
  position: relative; z-index: 1;
}

.reveal .slides section.section-divider h2 {
  color: #ffffff;
  font-size: 38pt;
  max-width: 68%;
  line-height: 1.15;
  position: relative; z-index: 1;
}

/* Subtitle — pure white */
.section-subtitle,
.reveal .slides section.section-divider p.section-subtitle {
  font-size: 14pt;
  color: #ffffff !important;
  margin-top: 14px;
  font-style: italic;
  position: relative; z-index: 1;
}

/* Logo — bottom-right, slightly faded */
.mti-logo-divider {
  position: absolute;
  bottom: 22px; right: 52px;
  width: 44px; height: 44px;
  object-fit: contain;
  z-index: 1;
  opacity: 0.7;
}

/* Footer override for section dividers */
.section-divider .slide-footer {
  left: 72px;
  color: rgba(255,255,255,0.35);
  z-index: 1;
}
```
