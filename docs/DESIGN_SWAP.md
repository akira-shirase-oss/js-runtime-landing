# Design swap: what lands, what goes, what stays

The maintainer supplies jsrt's own design system: tokens, the font(s), a section layout and custom
sections. Until they land the page keeps Colophon's look, which this file maps exhaustively. When the
jsrt system arrives, work down the "Goes" lists — each entry names the file, what it is, and what
replaces it. Nothing in "Stays" is a look; it's a quality bar, and it applies to whatever design lands.

The one command that re-derives most of this: `node scripts/fonts.mjs <font>` for each new typeface,
then a read of this file's token section while pasting the maintainer's `tokens.css`.

## Fonts

| What | Where | Replaced by |
|---|---|---|
| `geist-pixel-latin.woff2` (11 KB) — Colophon's title face | `public/fonts/` | the maintainer's title font, subset+compressed by `scripts/fonts.mjs` |
| `OFL-GeistPixel.txt` — its licence | `public/fonts/` | the new font's licence file, required by `fonts.mjs` |
| `inter-latin-var.woff2` (26 KB) + `OFL-Inter.txt` — body text; Inter is generic, not Colophon's, but ships as part of the pair | `public/fonts/` | keep only if the maintainer keeps Inter; otherwise replace through `fonts.mjs` |
| Two `@font-face` blocks (family names + `src` paths) | `src/styles/global.css:6-19` | new names/paths; `fonts.mjs` prints the block |
| Two `* Fallback` faces with hand-tuned metric overrides (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`) | `src/styles/global.css:20-35` | regenerated per font by `fonts.mjs` (these are the CLS-0 part) |
| `--font-title`, `--font-text` stacks | `src/styles/global.css:39-40` | new family names, same two-variable shape |
| Title-font preload | `src/layouts/Base.astro:63-64` | `href` to the new title font; keep exactly one preload (it's the LCP) |
| Font allowlists | `scripts/check-dist.mjs:481-482` (`FONT_FAMILIES`, `FONT_FILES`) | update both sets to the new names/files |
| The "Set in Geist Pixel and Inter" imprint line | `src/components/Footer.astro:85` | new type credit |
| The type scale that sets them (`.t-hero`, `.t-h2`, `.t-badge`, `.t-body`, `.t-small`, `.t-code`) | `src/styles/global.css:136-249` | re-tuned when the fonts land; metric overrides absorb the swap so layout doesn't move |

## Colour tokens (all of `src/styles/tokens.css`, 237 lines, is Colophon's set — paste the new file, don't patch)

| Token block | Where (light; dark + forced-dark twins repeat it) | Goes because |
|---|---|---|
| `--c-brand-top` `#ffffff` → `--c-brand-bottom` `#0061ff` | `tokens.css:63-64` | **the Colophon gradient itself** |
| `--c-on-brand`, `--c-brand-button`, `--c-brand-button-text`, `--c-brand-edge`, `--c-brand-icon` | `tokens.css:65-69` | the gradient's navy companion set |
| `--c-px-*` (outline, blue, orange, green, pink, cream) | `tokens.css:55-60` | Colophon's blog pixel-art palette; **dead in jsrt already** |
| `--c-wordmark` | `tokens.css:75` | the footer's faint pixel-wordmark tone |
| `--c-focus` `#2f64e8`, `--c-focus-ring` | `tokens.css:25,85` | Colophon's blue-family focus |
| Chip palette `--c-blue*`, `--c-green*`, `--c-pink*` | `tokens.css:37-49` | Colophon status accents; used by `WhatItIs.module.css:98-125` for the card tones |
| `--c-draft-*`, `--c-figure-*`, `--c-switch-bg` | `tokens.css:52-53,78-85` | blog-only tokens, unused on this page |
| Neutral ramp `--c-bg…--c-on-ink`, `--c-tile-*`, `--c-card-edge*` | `tokens.css:9-35` | generic greys — **stay unless the maintainer's tokens re-tone them** |

Every token has a designed dark twin, not an inversion — the replacement file must keep that property
(`scripts/colors.test.mjs` enforces it).

## The hero's identity (never Colophon's gradient or panel verbatim)

| What | Where | Replaced by |
|---|---|---|
| `.brand-block` — the white→`#0061ff` gradient + hairline edge + navy ink | `src/styles/global.css:276-281` | the maintainer's hero surface treatment |
| Its use on the hero card | `src/components/Hero.astro:31` | same or removal |
| The icon field: 8 quiet Lucide-line marks at `--x/--y/--s/--r`, `--c-brand-icon`, hover-turned, static | `Hero.astro` (spans, `data-hero-field`), `Hero.module.css:20-60` | the jsrt hero motif (sandbox box, capability ticks — whatever the system says) |
| `--print-*` tokens + `@keyframes print` + `[data-print-title]` — the "receipt printer" title reveal | `global.css:42-47,282-295`, armed by `Hero.astro:23-24,51-52` | a Colophon motion motif; the new system's entrance (or none — the arm-script pattern stays for any one-shot effect) |
| `.t-hero` / `.t-h2` headline style | `global.css:136-170` | new title treatment |

## The footer wordmark (Colophon's signature — pixelated word, cap-height crop, print-in)

| What | Where | Replaced by |
|---|---|---|
| `BrandWordmark.astro` — SVG of pixel cells + `data-print` arm/go | `src/components/ui/BrandWordmark.astro` | the new footer mark, or removal |
| `wordmark-cells.ts` — generated "jsrt" grid (41×23, 224 cells) | `src/components/ui/wordmark-cells.ts` | regenerated from the new title font, or removal |
| `scripts/wordmark-from-geist-pixel.mjs` — the generator | `scripts/` | adapt to the new font (it already takes any font path), or remove |
| `.wordmark` crop (aspect 41/21, 480px wide) + `.wordmarkImg` | `src/components/Footer.module.css:117-136` | new mark's framing |
| `<BrandWordmark>` + its IntersectionObserver arming script | `src/components/Footer.astro:31-32,~80,92` | follows the mark |

## Buttons and miscellany

| What | Where | Replaced by |
|---|---|---|
| `ArrowButton` pill: ink/paper roll, `.primary/.secondary/.onBrand/.onBrandGhost`, the arrow-in-square | `src/components/ui/ArrowButton*` | re-skin in the new system; the rolling-arrow mechanism is generic |
| `--c-brand-button*` consumers | `ArrowButton.module.css:21-38,104-128` | new brand-button tokens |
| `public/og.png` + `scripts/make-og.mjs` — gradient + pixel-wordmark share card | `public/`, `scripts/` | re-rendered with the new identity (`npm run og`) |
| `public/favicon.svg`, `BrandLogo.astro` — jsrt's own mark (from its docs site, **not** Colophon's) | `public/`, `src/components/ui/` | probably stays; maintainer confirms |

## Stays — quality bars, not looks

- `src/styles/tokens.css` as the **single colour source** + `scripts/colors.test.mjs` (no colour literals
  outside it; every light token has a dark twin). New design lands by replacing the file, not by
  scattering hex through components — `check` fails on literals either way.
- `public/_headers` CSP: `default-src 'none'`, hash-allowlisted inline scripts, all security headers;
  `check-dist.mjs` recomputes required hashes and fails on stale ones.
- `scripts/check-dist.mjs`: headers+CSP, leak scan, link integrity, SEO, JSON-LD, font allowlist,
  the light rule (no infinite animation, no pointer/scroll listeners, no backdrop-filter).
- `scripts/check-csp-browser.mjs`: real-browser CSP + axe + CLS + interactions + reduced-motion +
  no-JS visibility + the `--mutate` proof.
- Reduced-motion and once-only-effects rules (`prefers-reduced-motion` gates; arm-then-reveal pattern;
  `html.js` gating of hidden start states).
- `scripts/capture.mjs`, `scripts/check-workflows.mjs`, `scripts/audit.mjs`, oxlint, `json-ld.test.mjs`,
  `scripts/budget-config.mjs` + `check-budget.mjs` + `lighthouse-budget.mjs` (this prep).
- The theme mechanism (pre-paint `localStorage`/system resolution in `Base.astro`, the toggle in
  `Nav.astro`, the view-transition circle) — mechanism, not palette.
- Page structure: `index.astro`'s section order and `src/data/*.ts` copy, until the maintainer's
  section layout lands (then `docs/SECTIONS.md` is the recipe for custom sections).
