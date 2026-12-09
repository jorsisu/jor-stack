# Paper & Sodium Theme (Opt-in)

Use this theme **only when explicitly requested** (for example: "use the Paper & Sodium theme", "use the Paper/Sodium palette", or naming Paper, Sodium, Patina, Lichen, Moss, or Carbon). Otherwise use the default host-aware theme in [../SKILL.md](../SKILL.md).

## Semantic Tokens (`color-scheme: light dark` + `light-dark()`)

Include `<meta name="color-scheme" content="light dark">` in `<head>`. Never overwrite host token names (`--background`, `--foreground`, etc.) on `:root`.

```css
:root {
  color-scheme: light dark;
  /* Surfaces & borders */
  --ui-bg: light-dark(#F8F7F4, #121314);           /* Paper 50 / Carbon 900 */
  --ui-content: light-dark(#F8F7F4, #121314);      /* Paper 50 / Carbon 900 */
  --ui-surface: light-dark(#F2F0EB, #1E2022);      /* Paper 100 / Graphite 800 */
  --ui-surface-subtle: light-dark(#F8F7F4, #181A1C);/* Paper 50 / deep charcoal */
  --ui-sidebar: light-dark(#F2F0EB, #121314);      /* Paper 100 / Carbon 900 */
  --ui-surface-alt: light-dark(#E4EAE8, #263632);  /* Glass 100 / Moss 800 */
  --ui-card-border: light-dark(#D3D0C9, #3D3D3C);  /* Paper 200 / Neutral 700 */
  --ui-border: light-dark(#D3D0C9, #3D3D3C);       /* Paper 200 / Neutral 700 */
  --ui-border-strong: light-dark(#B4B0A7, #535758);/* Paper 300 / Glass 700 */
  /* Text */
  --ui-fg: light-dark(#121314, #F2F0EB);           /* Carbon 900 / Paper 100 */
  --ui-muted: light-dark(#5C5B56, #B4B0A7);        /* Neutral 600 / Neutral 300 */
  --ui-placeholder: light-dark(#5C5B56, #9A958A);  /* Neutral 600 / Stone 400 */
  --ui-code-fg: light-dark(#121314, #F2F0EB);      /* Carbon 900 / Paper 100 */
  /* Brand & controls */
  --ui-primary: light-dark(#345E50, #7B968D);      /* Patina 500 / Lichen 300 */
  --ui-primary-fg: light-dark(#F8F7F4, #121314);   /* Paper 50 / Carbon 900 */
  --ui-primary-soft: light-dark(#E7ECEA, #263632); /* Lichen 50 / Moss 800 */
  --ui-primary-soft-fg: light-dark(#2F4F45, #CCD7D3);/* Patina 600 / Lichen 100 */
  --ui-secondary: light-dark(#CDD8D6, #2A423B);    /* Glass 300 / Moss 700 */
  --ui-secondary-fg: light-dark(#121314, #F2F0EB); /* Carbon 900 / Paper 100 */
  --ui-accent: #F28C28;                            /* Sodium 500 */
  --ui-accent-fg: #121314;                         /* Carbon 900 */
  --ui-link: light-dark(#2F4F45, #A4B7B0);         /* Patina 600 / Lichen 200 */
  /* Status */
  --ui-success: light-dark(#345E50, #7B968D);      /* Patina 500 / Lichen 300 */
  --ui-success-bg: light-dark(#E7ECEA, #222B2A);   /* Lichen 50 / Moss 900 */
  --ui-warning: light-dark(#935B25, #F3983E);      /* Sodium 800 / Sodium 400 */
  --ui-warning-bg: light-dark(#FDEEDF, #302216);   /* Sodium 50 / dark amber */
  --ui-error: light-dark(#B43C2E, #E86F5E);        /* Harmonized rust / coral */
  --ui-error-bg: light-dark(#FDECE9, #2E1A18);
  --ui-callout-bg: light-dark(#FDEEDF, #302216);   /* Sodium 50 / dark amber */
  --ui-callout-border: light-dark(#B26C26, #935B25);/* Sodium 700 / Sodium 800 */
  /* Charts */
  --ui-chart-1: light-dark(#345E50, #7B968D);      /* Patina / Lichen */
  --ui-chart-2: #F28C28;                           /* Sodium 500 */
  --ui-chart-3: light-dark(#7B968D, #CDD8D6);      /* Lichen / Glass */
  --ui-chart-4: light-dark(#535758, #F5A95E);      /* Glass 700 / Sodium 300 */
  --ui-chart-5: light-dark(#B26C26, #A4B7B0);      /* Sodium 700 / Lichen 200 */
  --ui-chart-6: #9A958A;                           /* Stone 400 */
  /* Stratified architecture / depth layers (surface -> deep) */
  --ui-layer-1: #F2F0EB;                           /* Paper 100 (use #121314 text) */
  --ui-layer-2: #B4B0A7;                           /* Stone 300 (use #121314 text) */
  --ui-layer-3: #CDD8D6;                           /* Glass 300 (use #121314 text) */
  --ui-layer-4: #52766A;                           /* Lichen 400 (use #F8F7F4 text) */
  --ui-layer-5: #2A423B;                           /* Moss 700 (use #F2F0EB text) */
  /* Typography & geometry */
  --ui-font-display: "Inter", "Google Sans", "Helvetica Neue", Helvetica, Arial, system-ui, sans-serif;
  --ui-font-sans: "Inter", "Google Sans", "Helvetica Neue", Helvetica, Arial, system-ui, sans-serif;
  --ui-font-mono: ui-monospace, "SFMono-Regular", Menlo, monospace;
  --ui-radius-sm: 2px;
  --ui-radius: 4px;
  --ui-radius-card: 4px;
  --ui-radius-control: 4px;
  --ui-radius-pill: 4px;
  accent-color: var(--ui-primary);
}
:root.light { color-scheme: light; }
:root.dark  { color-scheme: dark; }
```

## Full Palette Ramps

Use intermediate stops when extra tints or shades are needed:

- **Neutral (Paper / Stone / Graphite / Carbon):** `50` `#F8F7F4`, `100` `#F2F0EB` (Paper), `200` `#D3D0C9`, `300` `#B4B0A7`, `400` `#9A958A` (Stone), `500` `#7B7870`, `600` `#5C5B56`, `700` `#3D3D3C`, `800` `#1E2022` (Graphite), `900` `#121314` (Carbon).
- **Glass:** `50` `#F0F3F3`, `100` `#E4EAE8`, `200` `#D7E0DE`, `300` `#CDD8D6` (Glass), `400` `#AAB3B2`, `500` `#8B9292`, `600` `#6D7373`, `700` `#535758`, `800` `#3E4142`, `900` `#303234`.
- **Sodium:** `50` `#FDEEDF`, `100` `#FBDDBF`, `200` `#F9C693`, `300` `#F5A95E`, `400` `#F3983E`, `500` `#F28C28` (Sodium), `600` `#D27C27`, `700` `#B26C26`, `800` `#935B25`, `900` `#734B24`.
- **Botanical (Lichen / Patina / Moss):** `50` `#E7ECEA`, `100` `#CCD7D3`, `200` `#A4B7B0`, `300` `#7B968D` (Lichen), `400` `#52766A`, `500` `#345E50` (Patina), `600` `#2F4F45`, `700` `#2A423B` (Moss), `800` `#263632`, `900` `#222B2A`.

## Visual Language & Signal Discipline

- **Sodium (`#F28C28`) is sparse signal, never wallpaper:** Reserve `--ui-accent` strictly for the active trace, selected path, focal node, or critical highlight (paired with Carbon `#121314` text). Keep surrounding fields and inactive elements calm in Neutral, Glass, and Botanical tones so the active path pops immediately.
- **Typography pairing:** Use `--ui-font-display` (Inter / Google Sans / Helvetica with tight tracking and crisp weight contrast) for titles and section headings, `--ui-font-sans` for brief explanations, and `--ui-font-mono` with `font-variant-numeric: tabular-nums` for numbered index badges (`01 SYSTEMS`, `L0 · WHOLE`), node/entity chips, coordinates, code, and live metrics. Keep `12px` as the minimum text size everywhere, including badges and SVG `<text>` labels.
- **Architectural geometry:** Prefer crisp `1px` borders (`--ui-border`), tight radii (`--ui-radius-sm` / `--ui-radius`, `2px–4px`), flat stepped surfaces, subtle grid/matrix or node-edge structure, and high-contrast micro-chips (Carbon/Paper neutral chips for entities, Sodium/Carbon chip for the single focal element). Avoid blurry drop shadows, neon glows, and decorative gradients.
- **Stratified depth & zoom progressions:** For layered systems, abstraction stacks, or multi-zoom diagrams (`L0` → `L5`), step smoothly across `--ui-layer-1` through `--ui-layer-5` (Paper → Stone → Glass → Lichen → Moss) rather than assigning unrelated rainbow colors.
