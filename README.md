# Editable 4-Layer SVG 1.1 Infographic Starter Templates

Clean, standard **SVG 1.1** infographic templates structured into **4 named vector layer groups** so every headline, KPI figure, card frame, and connector imports cleanly into **Figma**, **Adobe Illustrator**, **Inkscape**, and browser DOM workflows without flattened text pixels.

Live browser editor & 12 more presets: **[EditInfographic](https://editinfographi.online/)** · **[Template Gallery](https://editinfographi.online/templates/)**

---

## Why 4-Layer SVG 1.1 Instead of Flat PNGs?

Raster AI image generators bake typography directly into pixels—fixing a single misspelled label or updating `Q3` to `Q4` forces a full re-render. Standard SVG 1.1 keeps geometry and `<text>` nodes addressable in both code and vector design tools.

Every SVG file in [`templates/`](./templates/) follows a consistent 4-group hierarchy:

| Layer ID | Purpose | Figma / Illustrator Behavior |
| :--- | :--- | :--- |
| `#layer-background` | Canvas surface & subtle editorial grid | Toggle off in 1 click for transparent slide decks |
| `#layer-accents` | `1px` hairline dividers & connector rules | Independent stroke styling |
| `#layer-cards` | Disciplined Swiss-grid containers & KPI bars | Clean vector `<rect>` frames |
| `#layer-text` | Native `<text>` nodes (`tabular-nums` ready) | Double-click any label or number to edit in place |

---

## Included Starter SVGs

1. [`templates/swiss-kpi-scorecard.svg`](./templates/swiss-kpi-scorecard.svg) — 4-metric weekly/quarterly KPI scorecard (`1080×1350`)
2. [`templates/before-after-comparison.svg`](./templates/before-after-comparison.svg) — Side-by-side workflow & ROI comparison matrix (`1080×1350`)
3. [`templates/quarterly-roadmap-timeline.svg`](./templates/quarterly-roadmap-timeline.svg) — 4-milestone product roadmap timeline (`1080×1350`)

---

## Using in Figma, Illustrator, or Browser

- **Figma**: Drag any `.svg` file onto a Figma canvas (or copy raw SVG markup and press `Cmd/Ctrl + V`). Expand the frame in the left Layers panel to see `layer-background`, `layer-accents`, `layer-cards`, and `layer-text`.
- **Browser / React**: Inline the SVG or parse structured notes automatically in the [live SVG 1.1 Studio](https://editinfographi.online/nano-banana-3-svg/) and [4-Layer Inspector](https://editinfographi.online/nano-banana-3-layers/).
- **Technical Write-Up**: [Why AI Infographics Garble Text (And How DOM SVG Fixes It)](https://editinfographi.online/blog/fix-text-in-ai-infographics/)

---

## License

Released under the [MIT License](./LICENSE). Free for personal and commercial decks, documentation, and client reports.
