# Adding a section

A section is four small files and one line — budget an hour, most of it on the words.

1. **Copy in `src/data/`** — if the section's text is more than a few lines, put it in a data file
   (`src/data/site.ts` holds URLs and shared copy; `hero.ts` is the model). Content keeps out of markup
   and gets typechecked.
2. **`src/components/<Name>.astro`** — a `<section class="section" id="slug">` wrapping
   `<div class={\`container ${styles.inner}\`}>`, a `<SectionHeading badge="…" width={720}>` (the small
   label + `t-h2` pair), then the body. `WhatItIs.astro` is the closest current model.
3. **`src/components/<Name>.module.css`** — the section's styles, scoped. **Colours come from
   `tokens.css` only** — `scripts/colors.test.mjs` fails the build on a literal and on a light token
   without a dark twin. Sizes/positions may be literals.
4. **Place it in `src/pages/index.astro`** — one line inside `<main>`; spacing between sections is
   `--section-gap`, automatic.

## The rules a section lives under

- **Type**: the `t-*` classes in `global.css` (`t-badge`, `t-h2`, `t-h4`, `t-body`, `t-small`,
  `t-code`). New roles get new classes there, not ad-hoc `font-size`.
- **Text**: real HTML (`<ul>`, `<p>`, `<h3>`), never text baked into an image or canvas.
- **Motion**: once only, and off under `prefers-reduced-motion`. The reveal pattern is
  `WhatItIs.astro`'s script: `data-reveal` flips `pending → shown` via one IntersectionObserver
  (disconnected after it fires), the hidden start is gated on `html.js` so nothing hides without
  JavaScript, and anything already in the viewport is `shown` at once. Copy that verbatim and swap the
  selector. No infinite animation, no pointer/scroll listeners — `check` and `check:browser` both
  look for them.
- **a11y**: landmark content in order (the heading hierarchy continues `h1 → h2 → h3`), decorative
  SVG `aria-hidden`, interactive things are real elements. Contrast is a table, not a vibe: text pairs
  ≥ 4.5, boundaries ≥ 3, in both themes — if the section needs a new colour pair it goes in
  `tokens.css` with a dark twin, and the browser check's axe pass covers it.
- **Keys**: anything focusable gets the shared `:focus-visible` ring (`--c-focus`); keyboard order
  follows the DOM, so write the DOM in reading order.
- **Scripts**: an inline `<script>` is allowlisted by sha256 in `public/_headers` — after adding or
  editing one, `npm run build && npm run check` prints the new hash to swap in. Same-origin assets
  only; CSP is `default-src 'none'`.
- **Size**: `check-budget.mjs` gates HTML ≤ 60 KB gz, the page's CSS ≤ `CSS_BUDGET_GZ` gz, images
  AVIF/WebP/SVG with explicit dimensions (lazy below the first). A heavy section needs a number and a
  reason, like everything else here.

## Verification loop (before committing)

```sh
npm run build          # CSP hash for any new inline script comes out of this
npm run check          # _headers swap if a script changed, then this goes green
npm test               # colors + json-ld + budget tests
npm run lint           # oxlint
node scripts/check-budget.mjs
npm run capture        # needs Chromium — adds the section to the 1440/390 light/dark shots
```

`capture.mjs` shoots the whole page, so a new section is covered automatically; the browser suite's
"no blank sections" check covers its reveal state.

## Minimal example (not on the page)

```astro
---
// src/components/Roadmap.astro + Roadmap.module.css
import SectionHeading from './ui/SectionHeading.astro'
import styles from './Roadmap.module.css'
---
<section class="section" id="roadmap">
  <div class={`container ${styles.inner}`}>
    <SectionHeading badge="ROADMAP" width={640}>
      What's still <span class="soft">unwritten</span>
    </SectionHeading>
    <ul class={styles.list}>
      <li class="t-body">A Windows build</li>
      <li class="t-body">Streaming responses</li>
    </ul>
  </div>
</section>
```

```css
/* Roadmap.module.css */
.inner { display: flex; flex-direction: column; gap: 32px; }
.list { display: grid; gap: 12px; color: var(--c-text); padding-left: 1.2em; }
```

Then `<Roadmap />` between two sections in `index.astro` — no spacing, nav or theme work of its own.
