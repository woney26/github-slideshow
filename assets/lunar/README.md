# Lunar design tokens

Lunar is a design system built from this repository's reveal.js **Moon** theme (Solarized dark, League Gothic + Lato, Monokai code). It keeps the original values, names them as tokens, adds a light theme ("Sun") and raises text-link contrast to WCAG AA.

Full reference (tokens, usage notes, components, guidelines): https://claude.ai/artifact/2c3p5fgxWE5brepJA14s2k

## Files

| File | What |
| --- | --- |
| `tokens.json` | Source of truth: colors (dark + light), type scale, spacing, radius, shadow, stroke, layout, each with a usage note. |
| `tokens.css` | The same tokens as CSS custom properties, plus the League Gothic `@font-face`. |
| `reveal-theme.css` | A reveal.js theme built on the tokens: a drop-in replacement for `theme/moon.css` and `lib/css/monokai.css`. |
| `components.css` | `.lunar-*` classes (slide, headings, link, quote, code, table, image, progress) for pages outside reveal.js. |
| `fonts/league-gothic.woff` | League Gothic (SIL Open Font License), copied from reveal.js. |

## Using the theme in the slideshow

The slideshow still uses `moon.css`; nothing changes until you opt in. To switch, replace the theme and highlighting lines in `_includes/head.html` with:

```html
<link rel="stylesheet" href="{{site.baseurl}}/assets/lunar/tokens.css">
<link rel="stylesheet" href="{{site.baseurl}}/assets/lunar/reveal-theme.css">
```

Then `solarized.theme` in `_config.yml` (`dark` or `light`) picks the theme, through the class that `_layouts/presentation.html` already puts on `<html>`.

## What differs from Moon

- Text links use `--link` (`#4aa3e2` dark, `#1f6fa8` light) instead of `#268bd2`, which is 4.08:1 on the background. `#268bd2` stays for the progress bar, controls and focus ring.
- `small` text and the slide number use `--text-muted`.
- Links get a visible keyboard focus ring.
- Monokai keyword (3.93:1) and comment (3.03:1) colors are unchanged and below AA for text.
