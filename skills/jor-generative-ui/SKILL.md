---
name: jor-generative-ui
description: "Build self-contained interactive HTML widgets or standalone visual pages for diagrams, charts, calculators, and walkthroughs without external CDN or host dependencies. Use when rich interactive visuals explain better than plain text or markdown; not for application production code."
disable-model-invocation: true
metadata:
  based-on: "original by Jorge (inspired by Antigravity generative_ui)"
---

In Codex, use `$jor-...` for these commands, or `$jor-stack:jor-...` when the skill picker shows the plugin namespace.

# Generative UI

Create self-contained, interactive `.html` artifacts (inline widgets or standalone pages) that communicate complex ideas, data, or workflows better than static text. Output works in any modern browser and adapts automatically when embedded in hosts that inject theme CSS variables.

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
- **Default UI theme (matches host container defaults with standalone `light-dark()` fallbacks):** Match the standard embed container defaults (`margin: 0`, `padding: 0`, transparent inline `<body>`, `14px` body typography) and map all 24 semantic host tokens—surfaces (`--background`, `--content`, `--card`, `--sidebar`), borders (`--card-border`, `--border`), text (`--foreground`, `--muted-foreground`, `--placeholder`, `--code-foreground`), accents and status (`--primary`/`--primary-foreground`, `--secondary`/`--secondary-foreground`, `--accent`, `--link`, `--success`, `--warning`, `--error`), and chart series (`--chart-1`..`--chart-6`)—through local `--ui-*` aliases. Inside a theming host, every token inherits the host's live theme automatically; outside a host, `light-dark()` provides accessible light/dark fallbacks:

  ```css
  :root {
    color-scheme: light dark;
    /* Surfaces */
    --ui-bg: var(--background, light-dark(#ffffff, #0f172a));
    --ui-content: var(--content, light-dark(#ffffff, #0f172a));
    --ui-surface: var(--card, light-dark(#ffffff, #1e293b));
    --ui-surface-subtle: light-dark(#f8fafc, #162032);
    --ui-sidebar: var(--sidebar, light-dark(#f8fafc, #0b1220));
    /* Borders */
    --ui-card-border: var(--card-border, var(--border, light-dark(#e5e7eb, #334155)));
    --ui-border: var(--border, var(--card-border, light-dark(#e5e7eb, #334155)));
    /* Text */
    --ui-fg: var(--foreground, light-dark(#111827, #f8fafc));
    --ui-muted: var(--muted-foreground, light-dark(#4b5563, #94a3b8));
    --ui-placeholder: var(--placeholder, light-dark(#64748b, #94a3b8));
    --ui-code-fg: var(--code-foreground, light-dark(#111827, #e2e8f0));
    /* Accents, pills & status */
    --ui-primary: var(--primary, light-dark(#2563eb, #60a5fa));
    --ui-primary-fg: var(--primary-foreground, light-dark(#ffffff, #0f172a));
    --ui-primary-soft: light-dark(#eff6ff, #172554);
    --ui-primary-soft-fg: light-dark(#1d4ed8, #93c5fd);
    --ui-secondary: var(--secondary, light-dark(#f3f4f6, #334155));
    --ui-secondary-fg: var(--secondary-foreground, light-dark(#111827, #f8fafc));
    --ui-accent: var(--accent, light-dark(#0e7490, #22d3ee));
    --ui-link: var(--link, light-dark(#2563eb, #60a5fa));
    --ui-success: var(--success, light-dark(#15803d, #4ade80));
    --ui-warning: var(--warning, light-dark(#b45309, #fbbf24));
    --ui-error: var(--error, light-dark(#dc2626, #f87171));
    --ui-callout-bg: light-dark(#fef9e7, #2b2412);
    --ui-callout-border: light-dark(#ca8a04, #a16207);
    /* Charts */
    --ui-chart-1: var(--chart-1, light-dark(#2563eb, #60a5fa));
    --ui-chart-2: var(--chart-2, light-dark(#0e7490, #22d3ee));
    --ui-chart-3: var(--chart-3, light-dark(#7c3aed, #a78bfa));
    --ui-chart-4: var(--chart-4, light-dark(#15803d, #4ade80));
    --ui-chart-5: var(--chart-5, light-dark(#b45309, #fbbf24));
    --ui-chart-6: var(--chart-6, light-dark(#db2777, #f472b6));
    /* Typography & geometry */
    --ui-font-sans: "Inter", "Google Sans", "Helvetica Neue", Helvetica, Arial, system-ui, sans-serif;
    --ui-font-mono: ui-monospace, "SFMono-Regular", Menlo, monospace;
    --ui-radius-card: 12px;
    --ui-radius-control: 8px;
    --ui-radius-pill: 999px;
    accent-color: var(--ui-primary);
  }
  :root.light { color-scheme: light; }
  :root.dark  { color-scheme: dark; }
  ```

- **Flush inline boilerplate template** (default inline widget shell):

  ```html
  <!DOCTYPE html>
  <html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="color-scheme" content="light dark" />
    <style>
      /* Include the :root tokens above */
      *, *::before, *::after { box-sizing: border-box; }
      body {
        margin: 0; padding: 0;
        background: transparent;
        color: var(--ui-fg);
        font: 14px/1.45 var(--ui-font-sans);
        -webkit-font-smoothing: antialiased;
      }
      .widget { padding: 8px 0; display: grid; gap: 12px; min-width: 0; }
      .controls {
        display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
        gap: 8px 16px; padding-bottom: 8px;
        border-bottom: 1px solid var(--ui-card-border);
        font-size: 12px;
      }
      .control-label { color: var(--ui-muted); display: flex; align-items: center; gap: 8px; min-width: 0; }
      .control-label input[type="range"] { max-width: 100%; accent-color: var(--ui-primary); }
      .readout { font-family: var(--ui-font-mono); font-variant-numeric: tabular-nums; color: var(--ui-fg); }
      .stage { width: 100%; overflow-x: auto; }
    </style>
  </head>
  <body>
    <div class="widget">
      <div class="controls">
        <label class="control-label">
          Concurrency
          <input id="workers" type="range" min="1" max="32" value="8" />
        </label>
        <span id="readout" class="readout">8 workers</span>
      </div>
      <div id="chart" class="stage"></div>
    </div>
  </body>
  </html>
  ```

- **Opt-in theme — `Paper & Sodium` (only when requested):** Do not apply this theme by default. When the user explicitly asks for the **Paper & Sodium** theme (or names Paper, Sodium, Patina, Lichen, Moss, or Carbon), read [references/paper-sodium-theme.md](references/paper-sodium-theme.md) and apply its palette tokens and visual language instead of the default theme above.
- Never overwrite host token names (such as `--background` or `--foreground`) directly on `:root`, and never reference host-internal `--vscode-*` or `--app-*` variables.
- Keep `12px` as the minimum text size everywhere, including badges and SVG `<text>` labels. Use `--ui-font-sans` (`Inter` / `Google Sans` / `Helvetica Neue` / `Helvetica` / `system-ui`) for headings and body text, and `--ui-font-mono` with `font-variant-numeric: tabular-nums` for code, indices, and live numeric readouts.
- **Canvas theme sync:** Because `getComputedStyle(document.documentElement).getPropertyValue(...)` returns the raw `light-dark(...)` string (which `CanvasRenderingContext2D` ignores), resolve `--ui-*` tokens for `<canvas>` through a real CSS color property on a DOM probe element (for example, `probe.style.color = 'var(--ui-primary)'; getComputedStyle(probe).color`) or `@property` with `syntax: '<color>'`. Redraw without resetting interactive state on `matchMedia('(prefers-color-scheme: dark)').addEventListener('change', draw)`, a `MutationObserver` watching `document.documentElement` (`attributeFilter: ['class']`), and `window.addEventListener('themechange', draw)`.

## Layout and Sizing Rules

- **Inline widgets (flush and compact):**
  - Inline embeds cap around `450px` on narrow/mobile viewports and `800px` on wide viewports; target `<= 450px` total height on both desktop and mobile (`360px` wide) so embedded frames do not clip or scroll.
  - Use a transparent `<body>` (`margin: 0; padding: 0; background: transparent;`) when embedded inline so the widget blends into the conversation; separate sections with `var(--ui-card-border)` dividers instead of wrapping everything in an outer card box.
  - Keep **no nested vertical scroll boxes** (`overflow-y: auto` fixed-height lists) inside inline widgets. If content needs scrolling lists, tabs, or multi-row toolbars, make it a **Standalone Page**.
  - **Never size top-level inline containers to viewport height** (`100vh`, `min-height: 100vh`, or `height: 100%`): auto-sized embed frames derive viewport height from content, causing collapse loops. Use explicit padding instead.
- **Standalone pages (default Interactive Concept Lab look):**
  - Use a clean, airy `background: var(--ui-bg)` canvas with generous padding (`max-width: 1120px`, `margin: 0 auto`), hairline `1px solid var(--ui-border)` cards (`background: var(--ui-surface)`, `border-radius: var(--ui-radius-card)` `12px`, `20px` padding, zero heavy drop shadows), and `--ui-surface-subtle` nested boxes (`border-radius: var(--ui-radius-control)` `8px`).
  - **Header:** Soft primary-tinted eyebrow pill (`background: var(--ui-primary-soft); color: var(--ui-primary-soft-fg); border-radius: var(--ui-radius-pill);`, e.g., `Interactive Concept Lab`), bold tight-tracked title (`24px–28px`), concise 1–2 line muted subtitle, and a subtle bottom hairline divider (`1px solid var(--ui-border)`).
  - **Numbered tab strip & next-step CTA:** Horizontally scrollable (`overflow-x: auto; white-space: nowrap`) rounded pill buttons (`1. ...`, `2. ...`, `3. ...`, `border-radius: var(--ui-radius-control)`): active tab uses solid `var(--ui-primary)` fill with `var(--ui-primary-fg)` text; inactive tabs use `var(--ui-surface)` with `1px solid var(--ui-border)` and `var(--ui-fg)` text. Include a right-aligned primary `"Next: <Next Tab> →"` button at the bottom of multi-tab pages when tabs form a guided sequence.
  - **Layout rhythm:** Choose either **stacked full-width cards** (for input/editor → stats/visualizer flows) or a **2-column split** (`1.35fr 1fr` on `>= 860px`, stacked below, for playground + side-by-side comparison). Give each card an uppercase `12px` muted section eyebrow on the left and an optional right-aligned muted qualifier or live inspector readout (e.g., *Edit freely*, *Illustrative softmax logits*, or `Token #13: "·prompt" (7 chars)`).
  - **Reusable interactive components:**
    - *Controls & presets:* Bordered monospace `<textarea>` or prompt box, range sliders with bold left label + `--ui-primary` monospace readout on right, clickable hairline-bordered preset pills, and selectable option cards whose active state uses a crisp `1.5px solid var(--ui-primary)` border.
    - *KPI stat strip & delta bar:* 2–4 column stat cards (`12px` muted label + bold monospace `tabular-nums` value) with the primary metric highlighted via a `var(--ui-primary)` border and label, plus a full-width hairline comparison strip (muted baseline on left, bold delta on right).
    - *Visualizers & bars:* For sequence/token streams, use soft pastel cycling chips tinted with `color-mix(in srgb, var(--ui-chart-N) 16%, transparent)` and `--ui-fg` text plus hover/click inspection. For distribution or progress bars, render an **explicitly filled** inner bar (`background: var(--ui-primary)` or `--ui-chart-*` inside a `--ui-surface-subtle` bordered track—never leave fills unstyled/transparent) paired with right-aligned `tabular-nums` percentages.
    - *Takeaways & callouts:* Use a warm callout banner (`background: var(--ui-callout-bg); border: 1px solid var(--ui-callout-border)`) for key contrasts or edge cases, and subtle bordered `"Why it changed:"` / `"Key insight:"` footer strips that update live with controls.
- **Responsive (`360px` mobile to desktop):**
  - **Compact mobile chrome:** Avoid stacking multiple rows of filters, dropdowns, search bars, and action buttons above content on `< 640px`; collapse secondary controls behind a toggle on narrow viewports.
  - **Fluid grids, tabs, and visuals:** Use fluid widths (`width: 100%`, `min-width: 0`), horizontally scrollable tab strips (`overflow-x: auto; white-space: nowrap`), and 1–2 column grids below `640px` expanding on wider screens. Keep wide tables, SVGs, and canvases readable via horizontal scroll (`overflow-x: auto`) or stacked cards rather than shrinking labels below `12px`.
  - **Master-detail on narrow screens:** Below `640px`, prefer a sheet/modal or Back-button detail view over burying a detail pane off-screen below a long list.
  - Keep chat prose and UI complementary; do not duplicate long chat paragraphs inside the artifact.

## Verification Checklist

- Single self-contained `.html` file with `<meta name="color-scheme" content="light dark">`, inline CSS/JS, and zero external CDN dependencies.
- Uses the default host-aware `--ui-*` tokens (or [references/paper-sodium-theme.md](references/paper-sodium-theme.md) only when explicitly requested), keeping accessible contrast across both themes and without overriding host token names on `:root`.
- Minimum font size is `>= 12px` everywhere, including SVG labels and badges.
- Inline widgets stay `<= 450px` tall on desktop and `360px` mobile, avoid viewport-height sizing (`100vh` / `height: 100%`) and nested vertical scroll boxes, and omit `height` on `<agent-embed>`.
- Output location respects host artifact conventions or `.scratch/` (locally excluded when inside a Git repo), and all interactive controls have working listeners that update DOM state cleanly.
