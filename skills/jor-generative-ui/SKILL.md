---
name: jor-generative-ui
description: "Build self-contained interactive HTML widgets or standalone visual pages for diagrams, charts, calculators, and walkthroughs without external CDN or host dependencies. Use when rich interactive visuals explain better than plain text or markdown; not for application production code."
disable-model-invocation: true
metadata:
  based-on: "original by Jorge (inspired by Antigravity generative_ui)"
---

In Codex, use `$jor-...` for these commands, or `$jor-stack:jor-...` when the skill picker shows the plugin namespace.

# Generative UI

Create self-contained, interactive `.html` artifacts (inline widgets or standalone pages) that communicate complex ideas, data, or workflows better than static text. Output works in any modern browser and adapts automatically across light and dark modes (both OS `prefers-color-scheme` and host `.light`/`.dark` theme classes).

## Workflow

1. **Choose placement** from the scope and user preference (always follow an explicit user preference):
   - **Inline Widget** (`<= 450px` tall) — Single-purpose visual with **at most one compact control row** (for example, one slider or toggle bar).
   - **Standalone Page** (`> 450px` tall) — Full-page experience for multi-tab views, dashboards, wide tables, or controls plus lists.
2. **Design interactive mechanics.** Make visuals manipulable (sliders, toggles, presets, filters, live readouts, or step controls) rather than static-only diagrams.
3. **Write one self-contained `.html` file** with `<meta name="color-scheme" content="light dark">` in `<head>`, inline `<style>`, and inline `<script>` (no external CDN scripts, stylesheets, or font requests).
4. **Choose output location and delivery:**
   - **Where to save:** If the current host provides a dedicated artifact directory for user-facing HTML artifacts, save the file there (with user-facing artifact metadata when supported). Otherwise save it in `.scratch/generative-ui/<slug>.html` (or the user's requested path). When writing to `.scratch/` inside a Git repository (`git rev-parse --is-inside-work-tree`), resolve Git's local exclude file with `git rev-parse --git-path info/exclude` and ensure `.scratch/` is listed before writing; stop if exclusion fails, and never edit `.gitignore`. Outside a Git repository, skip `info/exclude` and write `.scratch/generative-ui/<slug>.html` directly.
   - **How to present:** For an **Inline Widget** in a host that supports `<agent-embed>`, embed it with `<agent-embed src="file:///..."></agent-embed>` (omit any `height` attribute). For a **Standalone Page**, or in hosts without inline HTML embeds (such as Cursor, Codex, or CLI sessions), do **not** embed inline; return a clickable `file://` link or path so the user can open it in a side pane or browser.
5. **Verify before replying.** Check the generated HTML against the checklist below.

## Theming and Styling

- **Zero external dependencies:** Use inline CSS (flexbox, grid, custom properties) instead of loading external Tailwind or charting CDNs so the artifact works offline and under strict CSP.
- **Built-in theme tokens (Paper, Glass, Stone, Sodium, Lichen, Patina, Moss, Graphite, Carbon):** Use `color-scheme: light dark` and `light-dark()` on `:root` so surfaces, text, controls, and charts adapt automatically to OS preference and host `.light`/`.dark` classes without overriding host CSS variables (such as `--background` or `--foreground`) or referencing `--vscode-*`/`--app-*`:

  ```css
  :root {
    color-scheme: light dark;
    /* Surfaces & borders */
    --ui-bg: light-dark(#F8F7F4, #121314);           /* Paper 50 / Carbon 900 */
    --ui-surface: light-dark(#F2F0EB, #1E2022);      /* Paper 100 / Graphite 800 */
    --ui-surface-alt: light-dark(#E4EAE8, #263632);  /* Glass 100 / Moss 800 */
    --ui-border: light-dark(#D3D0C9, #3D3D3C);       /* Paper 200 / Neutral 700 */
    --ui-border-strong: light-dark(#B4B0A7, #535758);/* Paper 300 / Glass 700 */
    /* Text */
    --ui-fg: light-dark(#121314, #F2F0EB);           /* Carbon 900 / Paper 100 */
    --ui-muted: light-dark(#5C5B56, #B4B0A7);        /* Neutral 600 / Neutral 300 */
    /* Brand & controls */
    --ui-primary: light-dark(#345E50, #7B968D);      /* Patina 500 / Lichen 300 */
    --ui-primary-fg: light-dark(#F8F7F4, #121314);   /* Paper 50 / Carbon 900 */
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
    --ui-font-display: Georgia, "Iowan Old Style", "Times New Roman", serif;
    --ui-font-sans: system-ui, -apple-system, sans-serif;
    --ui-font-mono: ui-monospace, "SFMono-Regular", Menlo, monospace;
    --ui-radius-sm: 2px;
    --ui-radius: 4px;
    accent-color: var(--ui-primary);
  }
  :root.light { color-scheme: light; }
  :root.dark  { color-scheme: dark; }
  ```

- **Full palette ramps (when extra tints or shades are needed):**
  - **Neutral (Paper / Stone / Graphite / Carbon):** `50` `#F8F7F4`, `100` `#F2F0EB` (Paper), `200` `#D3D0C9`, `300` `#B4B0A7`, `400` `#9A958A` (Stone), `500` `#7B7870`, `600` `#5C5B56`, `700` `#3D3D3C`, `800` `#1E2022` (Graphite), `900` `#121314` (Carbon).
  - **Glass:** `50` `#F0F3F3`, `100` `#E4EAE8`, `200` `#D7E0DE`, `300` `#CDD8D6` (Glass), `400` `#AAB3B2`, `500` `#8B9292`, `600` `#6D7373`, `700` `#535758`, `800` `#3E4142`, `900` `#303234`.
  - **Sodium:** `50` `#FDEEDF`, `100` `#FBDDBF`, `200` `#F9C693`, `300` `#F5A95E`, `400` `#F3983E`, `500` `#F28C28` (Sodium), `600` `#D27C27`, `700` `#B26C26`, `800` `#935B25`, `900` `#734B24`.
  - **Botanical (Lichen / Patina / Moss):** `50` `#E7ECEA`, `100` `#CCD7D3`, `200` `#A4B7B0`, `300` `#7B968D` (Lichen), `400` `#52766A`, `500` `#345E50` (Patina), `600` `#2F4F45`, `700` `#2A423B` (Moss), `800` `#263632`, `900` `#222B2A`.
- **Visual language & signal discipline:**
  - **Sodium (`#F28C28`) is sparse signal, never wallpaper:** Reserve `--ui-accent` strictly for the active trace, selected path, focal node, or critical highlight (paired with Carbon `#121314` text). Keep surrounding fields and inactive elements calm in Neutral, Glass, and Botanical tones so the active path pops immediately.
  - **Typography pairing:** Use `--ui-font-display` (editorial serif) for titles and section headings, `--ui-font-sans` for brief explanations, and `--ui-font-mono` with `font-variant-numeric: tabular-nums` for numbered index badges (`01 SYSTEMS`, `L0 · WHOLE`), node/entity chips, coordinates, code, and live metrics. Keep `12px` as the minimum text size everywhere, including badges and SVG `<text>` labels.
  - **Architectural geometry:** Prefer crisp `1px` borders (`--ui-border`), tight radii (`--ui-radius-sm` / `--ui-radius`, `2px–4px`), flat stepped surfaces, subtle grid/matrix or node-edge structure, and high-contrast micro-chips (Carbon/Paper neutral chips for entities, Sodium/Carbon chip for the single focal element). Avoid blurry drop shadows, neon glows, and decorative gradients.
  - **Stratified depth & zoom progressions:** For layered systems, abstraction stacks, or multi-zoom diagrams (`L0` → `L5`), step smoothly across `--ui-layer-1` through `--ui-layer-5` (Paper → Stone → Glass → Lichen → Moss) rather than assigning unrelated rainbow colors.
- **Canvas theme sync:** Because `getComputedStyle(document.documentElement).getPropertyValue(...)` returns the raw `light-dark(...)` string (which `CanvasRenderingContext2D` ignores), resolve `--ui-*` tokens for `<canvas>` through a real CSS color property on a DOM probe element (for example, `probe.style.color = 'var(--ui-primary)'; getComputedStyle(probe).color`) or `@property` with `syntax: '<color>'`. Redraw without resetting interactive state on `matchMedia('(prefers-color-scheme: dark)').addEventListener('change', draw)`, a `MutationObserver` watching `document.documentElement` (`attributeFilter: ['class']`), and `window.addEventListener('themechange', draw)`.

## Layout and Sizing Rules

- **Inline widgets (flush and compact):**
  - Target `<= 450px` total height on both desktop and mobile (`360px` wide) so embedded frames do not clip or scroll.
  - Use a transparent `<body>` (`margin: 0; padding: 0; background: transparent;`) when embedded inline so the widget blends into the conversation; separate sections with subtle dividers instead of wrapping everything in an outer card box.
  - Keep **no nested vertical scroll boxes** (`overflow-y: auto` fixed-height lists) inside inline widgets. If content needs scrolling lists, tabs, or multi-row toolbars, make it a **Standalone Page**.
  - **Never size top-level inline containers to viewport height** (`100vh`, `min-height: 100vh`, or `height: 100%`): auto-sized embed frames derive viewport height from content, causing collapse loops. Use explicit padding instead.
- **Standalone pages:**
  - Use a solid `background: var(--ui-bg)` page surface and group sections in `background: var(--ui-surface); border: 1px solid var(--ui-border)` cards with comfortable max-width and padding.
- **Responsive (`360px` mobile to desktop):**
  - Use fluid widths (`width: 100%`, `min-width: 0`), horizontally scrollable tab strips (`overflow-x: auto; white-space: nowrap`), and 1–2 column grids on narrow viewports (`< 640px`) expanding on wider screens.
  - Keep wide tables, SVGs, and canvases readable via horizontal scroll (`overflow-x: auto`) or stacked cards rather than shrinking labels below `12px`.
  - Keep chat prose and UI complementary; do not duplicate long chat paragraphs inside the artifact.

## Verification Checklist

- Single self-contained `.html` file with `<meta name="color-scheme" content="light dark">`, inline CSS/JS, and zero external CDN dependencies.
- Uses the built-in `--ui-*` palette tokens (`light-dark()` + `:root.light`/`:root.dark`), keeping accessible contrast across both themes and without overriding host token names on `:root`.
- Minimum font size is `>= 12px` everywhere, including SVG labels and badges.
- Inline widgets stay `<= 450px` tall on desktop and `360px` mobile, avoid viewport-height sizing (`100vh` / `height: 100%`) and nested vertical scroll boxes, and omit `height` on `<agent-embed>`.
- Output location respects host artifact conventions or `.scratch/` (locally excluded when inside a Git repo), and all interactive controls have working listeners that update DOM state cleanly.
