# linkedin-carousel-builder

Build LinkedIn carousel posts as slide images (1080×1350px portrait) in Catalyst GTM brand style. Outputs PNG files ready to upload to LinkedIn as a document post.

## Reference

**Carousel format reference:** `Context/carousel-references/gtm-stack/` (Fivos Aresti "GTM Stack" — 21 slides)
**Brand system source:** `Projects/catalyst-site/app/globals.css` + component library

---

## Catalyst Carousel Design System

Translated from the Catalyst website into slide format. Three slide types, two background modes.

### Color Tokens

| Name | Hex | Use |
|------|-----|-----|
| ink | `#1A1714` | Dark slide bg, text on light |
| ink-deep | `#120F0D` | Gradient overlays |
| beige | `#EFEAE0` | Light slide bg |
| tan | `#E5DDD0` | Card bg on light slides |
| off-white | `#FFFFF9` | Text on dark slides |
| burnt-orange | `#CA4B14` | Accent, CTAs, highlight boxes |
| warm-orange | `#D4622B` | Hover / secondary accent |
| pine | `#223A35` | Alternative dark bg |
| muted | `#8A8A7A` | Secondary text |
| sage | `#D9DED4` | Subtle pill backgrounds |

### Typography

| Role | Font | Weight | Tracking |
|------|------|--------|---------|
| Headline | Noto Serif Condensed | 300 (light) | -0.05em |
| Tool name | Noto Serif Condensed | 600 | -0.04em |
| Label | Roboto Condensed | 700 (uppercase) | +0.05em |
| Body | Roboto | 400 | -0.01em |
| Author name | Roboto | 600 | tight |

### Highlight Treatment

Replace the Fivos lime box with Catalyst burnt orange:
```
background: #CA4B14
color: #FFFFF9
padding: 2px 12px
border-radius: 6px
```
Use on 1–3 key words in the cover headline and CTA slide. Avoid overusing.

### Cards

- Background: `#E5DDD0` (tan) on light slides, `rgba(255,255,249,0.08)` on dark slides
- No hard borders — use `box-shadow: 0 2px 12px rgba(26,23,20,0.10)` on light slides
- Border-radius: `12px`
- Icon images: `object-fit: contain`, padded inside the card

### Buttons / Pills (category tabs)

- Inactive: `#E5DDD0` bg, `#1A1714` text, `border-radius: 9999px`, no border
- Active: `#CA4B14` bg, `#FFFFF9` text, `border-radius: 9999px`

---

## Slide Types

### Cover Slide — dark mode (ink bg)
Sets the hook. Uses the big Noto Serif headline.

```
[Brand logo top-right — off-white]
[Author photo + name top-left]

[HEADLINE — large serif, off-white]
[Key phrase on last line — burnt orange highlight box]

[Category pills row]
[Icon grid — grouped by category]
```

### Detail Slide — light mode (beige bg)
One tool or concept per slide.

```
[Author photo + name top-left — ink]      [Brand logo top-right — ink]
[Category pills — active = orange]

[Tool icon card (tan)]  [Tool name — serif]
[Tagline — Roboto Condensed uppercase, muted]

[Screenshot or preview card — rounded, shadow]
```

### CTA/Close Slide — dark mode (ink bg)
Drives the follow. Warm editorial feel.

```
[Brand logo centered top]

[Circle headshot]
[Author name]

[CTA headline — serif, off-white]
[Key words — burnt orange highlight]
```

---

## Node.js Generator Script

Save as `/tmp/carousel-gen/generate.js`. Edit the CONFIG block, then run.

```javascript
// /tmp/carousel-gen/generate.js
// npm install puppeteer  →  node generate.js

const puppeteer = require('puppeteer');
const fs = require('fs');
const path = require('path');

// ─── CONFIGURE ────────────────────────────────────────────────────────────────
const CONFIG = {
  coverHeadline: "The 12 GTM tools\nevery B2B founder\nactually needs",
  highlightWords: ["actually needs"],        // words to get orange highlight
  authorName: "Will Leatherman",
  authorPhoto: "~/Documents/Brand/headshot.jpg",
  brandName: "Catalyst GTM",
  brandLogoLight: "~/Documents/Brand/Catalyst-Wordmark-OffWhite.svg",
  brandLogoDark:  "~/Documents/Brand/Catalyst-Wordmark-Ink.svg",
  ctaHeadline: "Follow to learn more about GTM strategy",
  ctaHighlightWords: ["GTM strategy"],
  outputDir: "~/Documents/_BASESTATION/Outputs/carousel-[topic]-[date]",
  categories: ["GTM Engineer", "SDR", "Account Executive"],
  items: [
    {
      category: "GTM Engineer",
      name: "Clay",
      logo: "https://...",            // URL or local abs path
      tagline: "DATA ORCHESTRATION",  // uppercase label style
      screenshot: "https://...",      // website screenshot or product image
    },
    {
      category: "SDR",
      name: "Apollo",
      logo: "https://...",
      tagline: "PROSPECTING & SEQUENCING",
      screenshot: "https://...",
    },
    // add more items...
  ],
};
// ─────────────────────────────────────────────────────────────────────────────

function toDataUrl(p) {
  if (!p || p.startsWith('http')) return p || '';
  const ext = path.extname(p).slice(1).replace('jpg','jpeg').replace('svg','svg+xml');
  return `data:image/${ext};base64,${fs.readFileSync(p).toString('base64')}`;
}

const authorPhotoData   = toDataUrl(CONFIG.authorPhoto);
const logoLightData     = toDataUrl(CONFIG.brandLogoLight);
const logoDarkData      = toDataUrl(CONFIG.brandLogoDark);

function applyHighlights(text, words) {
  let result = text;
  for (const w of words) {
    result = result.replace(
      new RegExp(w.replace(/[.*+?^${}()|[\]\\]/g,'\\$&'), 'gi'),
      `<span class="highlight">${w}</span>`
    );
  }
  return result;
}

function authorBar(mode = 'dark') {
  const nameColor = mode === 'dark' ? '#FFFFF9' : '#1A1714';
  const logoSrc   = mode === 'dark' ? logoLightData : logoDarkData;
  return `
    <div class="author-bar">
      <div class="author-left">
        <div class="author-photo" style="background-image:url('${authorPhotoData}')"></div>
        <span class="author-name" style="color:${nameColor}">${CONFIG.authorName}</span>
      </div>
      <div class="brand-logo"><img src="${logoSrc}" alt="${CONFIG.brandName}"/></div>
    </div>`;
}

function categoryPills(activeCategory, mode = 'light') {
  return `
    <div class="pills">
      ${CONFIG.categories.map(c => `
        <div class="pill ${c === activeCategory ? 'pill-active' : ''} ${mode === 'dark' ? 'pill-dark' : ''}">${c}</div>
      `).join('')}
    </div>`;
}

function coverSlide() {
  const groupedItems = {};
  CONFIG.categories.forEach(c => { groupedItems[c] = CONFIG.items.filter(i => i.category === c); });
  const lines = CONFIG.coverHeadline.split('\n');
  const formattedLines = lines.map((line, i) =>
    i === lines.length - 1
      ? `<span>${applyHighlights(line, CONFIG.highlightWords)}</span>`
      : `<span>${line}</span>`
  ).join('<br>');

  return `
  <div class="slide slide-dark" id="slide-cover">
    ${authorBar('dark')}
    <div class="cover-body">
      <h1 class="cover-title">${formattedLines}</h1>
      <div class="cover-categories">
        ${CONFIG.categories.map(cat => `
          <div class="cover-group">
            <div class="group-label">${cat}</div>
            <div class="icon-grid">
              ${(groupedItems[cat] || []).map(item => `
                <div class="icon-card">
                  <img src="${toDataUrl(item.logo) || item.logo}" alt="${item.name}"/>
                </div>
              `).join('')}
            </div>
          </div>
        `).join('')}
      </div>
    </div>
  </div>`;
}

function detailSlide(item) {
  return `
  <div class="slide slide-light" id="slide-${item.name.replace(/\s+/g,'-').toLowerCase()}">
    ${authorBar('light')}
    ${categoryPills(item.category, 'light')}
    <div class="detail-body">
      <div class="tool-header">
        <div class="icon-card icon-large">
          <img src="${toDataUrl(item.logo) || item.logo}" alt="${item.name}"/>
        </div>
        <div>
          <h2 class="tool-name">${item.name}</h2>
          <p class="tool-tagline">${item.tagline}</p>
        </div>
      </div>
      <div class="screenshot-card">
        <img src="${item.screenshot}" alt="${item.name} screenshot"/>
      </div>
    </div>
  </div>`;
}

function ctaSlide() {
  return `
  <div class="slide slide-dark" id="slide-cta">
    <div class="cta-logo"><img src="${logoLightData}" alt="${CONFIG.brandName}"/></div>
    <div class="cta-body">
      <div class="cta-photo" style="background-image:url('${authorPhotoData}')"></div>
      <p class="cta-name">${CONFIG.authorName}</p>
      <h2 class="cta-text">${applyHighlights(CONFIG.ctaHeadline, CONFIG.ctaHighlightWords)}</h2>
    </div>
  </div>`;
}

const CSS = `
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif:ital,wght@0,300;0,400;0,600;1,300&family=Roboto:wght@400;600;700&family=Roboto+Condensed:wght@700&display=swap');

* { margin:0; padding:0; box-sizing:border-box; }
body { background:#666; }

/* ── Slide shell ─────────────────────────────────────────────── */
.slide {
  width: 1080px;
  height: 1350px;
  position: relative;
  overflow: hidden;
  padding: 52px 64px;
  display: flex;
  flex-direction: column;
  margin-bottom: 40px;
  font-family: 'Roboto', system-ui, sans-serif;
}

.slide-dark {
  background: linear-gradient(160deg, #1A1714 0%, #120F0D 60%, #1A2E2A 100%);
  color: #FFFFF9;
}

.slide-light {
  background: #EFEAE0;
  color: #1A1714;
}

/* ── Author bar ──────────────────────────────────────────────── */
.author-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 44px;
}
.author-left { display: flex; align-items: center; gap: 16px; }
.author-photo {
  width: 60px; height: 60px; border-radius: 50%;
  background-size: cover; background-position: center;
  border: 2px solid rgba(255,255,249,0.15);
}
.author-name {
  font-family: 'Roboto', sans-serif;
  font-size: 28px; font-weight: 600;
  letter-spacing: -0.01em;
}
.brand-logo img { height: 32px; }

/* ── Highlight ───────────────────────────────────────────────── */
.highlight {
  background: #CA4B14;
  color: #FFFFF9;
  padding: 2px 12px;
  border-radius: 6px;
  display: inline;
}

/* ── Category pills ──────────────────────────────────────────── */
.pills { display: flex; gap: 14px; justify-content: center; margin-bottom: 44px; flex-wrap: wrap; }

.pill {
  padding: 14px 30px;
  border-radius: 9999px;
  background: #E5DDD0;
  color: #1A1714;
  font-family: 'Roboto', sans-serif;
  font-size: 26px;
  font-weight: 500;
  letter-spacing: -0.01em;
}

.pill-active {
  background: #CA4B14;
  color: #FFFFF9;
  font-weight: 700;
}

.pill-dark {
  background: rgba(255,255,249,0.10);
  color: rgba(255,255,249,0.70);
}

.pill-dark.pill-active {
  background: #CA4B14;
  color: #FFFFF9;
}

/* ── Cover ───────────────────────────────────────────────────── */
.cover-body { flex: 1; display: flex; flex-direction: column; justify-content: space-between; }

.cover-title {
  font-family: 'Noto Serif', serif;
  font-weight: 300;
  font-size: 88px;
  line-height: 1.08;
  letter-spacing: -0.04em;
  color: #FFFFF9;
  margin-bottom: 48px;
}

.cover-categories { display: flex; flex-direction: column; gap: 28px; }

.cover-group { display: flex; flex-direction: column; gap: 14px; }

.group-label {
  display: inline-block;
  padding: 10px 24px;
  background: rgba(255,255,249,0.08);
  border-radius: 9999px;
  font-family: 'Roboto Condensed', sans-serif;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: rgba(255,255,249,0.50);
  width: fit-content;
}

.icon-grid { display: flex; gap: 14px; flex-wrap: wrap; }

/* ── Icon cards ──────────────────────────────────────────────── */
.icon-card {
  width: 92px; height: 92px;
  border-radius: 16px;
  background: #E5DDD0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 14px;
  box-shadow: 0 2px 12px rgba(26,23,20,0.12);
}

.icon-card img { width: 100%; height: 100%; object-fit: contain; }
.icon-large { width: 120px; height: 120px; border-radius: 18px; padding: 16px; }

/* ── Detail ──────────────────────────────────────────────────── */
.detail-body { flex: 1; display: flex; flex-direction: column; gap: 24px; }

.tool-header { display: flex; align-items: center; gap: 28px; }

.tool-name {
  font-family: 'Noto Serif', serif;
  font-weight: 600;
  font-size: 80px;
  letter-spacing: -0.04em;
  color: #1A1714;
  line-height: 1;
}

.tool-tagline {
  font-family: 'Roboto Condensed', sans-serif;
  font-size: 26px;
  font-weight: 700;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: #8A8A7A;
  margin-top: 8px;
}

.screenshot-card {
  flex: 1;
  border-radius: 14px;
  overflow: hidden;
  background: #E5DDD0;
  box-shadow: 0 4px 24px rgba(26,23,20,0.10);
}

.screenshot-card img { width: 100%; height: 100%; object-fit: cover; object-position: top; }

/* ── CTA ─────────────────────────────────────────────────────── */
.cta-logo { text-align: center; padding-top: 20px; margin-bottom: 0; }
.cta-logo img { height: 36px; }

.cta-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 32px;
}

.cta-photo {
  width: 300px; height: 300px;
  border-radius: 50%;
  background-size: cover;
  background-position: center;
  border: 3px solid rgba(202,75,20,0.40);
}

.cta-name {
  font-family: 'Roboto', sans-serif;
  font-size: 34px;
  font-weight: 600;
  letter-spacing: -0.01em;
  color: rgba(255,255,249,0.80);
}

.cta-text {
  font-family: 'Noto Serif', serif;
  font-weight: 300;
  font-size: 68px;
  letter-spacing: -0.04em;
  line-height: 1.12;
  text-align: center;
  color: #FFFFF9;
  max-width: 900px;
}
`;

const slides = [
  coverSlide(),
  ...CONFIG.items.map(detailSlide),
  ctaSlide(),
];

const html = `<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>${CSS}</style>
</head>
<body>
${slides.join('\n')}
</body>
</html>`;

fs.mkdirSync(CONFIG.outputDir, { recursive: true });
fs.writeFileSync(path.join(CONFIG.outputDir, 'carousel.html'), html);
console.log(`HTML → ${CONFIG.outputDir}/carousel.html`);

(async () => {
  const browser = await puppeteer.launch({ args: ['--no-sandbox'] });
  const page = await browser.newPage();
  await page.setViewport({ width: 1080, height: 1350, deviceScaleFactor: 2 });
  await page.goto(`file://${path.join(CONFIG.outputDir, 'carousel.html')}`, { waitUntil: 'networkidle0' });

  const slideEls = await page.$$('.slide');
  for (let i = 0; i < slideEls.length; i++) {
    const fname = path.join(CONFIG.outputDir, `slide-${String(i+1).padStart(2,'0')}.png`);
    await slideEls[i].screenshot({ path: fname });
    console.log(`  ${fname}`);
  }
  await browser.close();
  console.log(`\nDone — ${slideEls.length} slides`);
})();
```

---

## Running It

```bash
mkdir -p /tmp/carousel-gen && cd /tmp/carousel-gen
npm init -y
npm install puppeteer
# paste/write generate.js with your CONFIG
node generate.js
```

Open `carousel.html` in Chrome to review before uploading. Re-run after any CONFIG edits.

---

## Uploading to LinkedIn

1. Start a LinkedIn post → **Add media** → select all slide PNGs in order
2. LinkedIn renders them as a swipeable carousel document

To combine to PDF:
```bash
# requires ImageMagick
convert slide-*.png carousel.pdf
```

---

## Will's Quick-Start CONFIG

```javascript
authorName: "Will Leatherman",
authorPhoto: "~/Documents/Brand/headshot.jpg",
brandName: "Catalyst GTM",
brandLogoLight: "~/Documents/Brand/Catalyst-Wordmark-OffWhite.svg",
brandLogoDark:  "~/Documents/Brand/Catalyst-Wordmark-Ink.svg",
outputDir: "/Users/will/Documents/_BASESTATION/Outputs/carousel-[topic]-YYYY-MM-DD",
```

Check `Brand/` for available logo variants. Use the SVG wordmark files.

---

## Carousel Topics That Work for Catalyst

| Formula | Example |
|---------|---------|
| N tools for [GTM role] | "12 GTM tools every B2B founder actually needs" |
| Mistakes [ICP] makes | "7 mistakes revenue leaders make with content" |
| Before / After | "Your GTM motion before content → after content" |
| Step-by-step | "How we build a content engine in 6 weeks" |
| Lessons / Principles | "5 things I learned running 50+ GTM programs" |

**Highlight rule:** one orange box per slide maximum. Cover + CTA only. Never mid-sentence on detail slides.
