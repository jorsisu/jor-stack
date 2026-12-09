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
3. **Write one self-contained `.html` file** with inline `<style>` and inline `<script>` (no external CDN scripts, stylesheets, or font requests).
4. **Choose output location and delivery:**
   - **Where to save:** If the current host provides a dedicated artifact directory for user-facing HTML artifacts, save the file there (with user-facing artifact metadata when supported). Otherwise save it in `.scratch/generative-ui/<slug>.html` (or the user's requested path). Before writing to `.scratch/`, resolve Git's local exclude file with `git rev-parse --git-path info/exclude` and ensure `.scratch/` is listed; stop if exclusion fails, and never edit `.gitignore`.
   - **How to present:** For an **Inline Widget** in a host that supports `<agent-embed>`, embed it with `<agent-embed src="file:///..."></agent-embed>` (omit any `height` attribute). For a **Standalone Page**, or in hosts without inline HTML embeds (such as Cursor, Codex, or CLI sessions), do **not** embed inline; return a clickable `file://` link or path so the user can open it in a side pane or browser.
5. **Verify before replying.** Check the generated HTML against the checklist below.

## Theming and Styling

- **Zero external dependencies:** Use inline CSS (flexbox, grid, custom properties) instead of loading external Tailwind or charting CDNs so the artifact works offline and under strict CSP.
- **Host-aware semantic tokens with standalone fallbacks:** Read optional host CSS variables (`--background`, `--content`, `--card`, `--border`, `--card-border`, `--foreground`, `--muted-foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--accent`, `--link`, `--success`, `--warning`, `--error`, `--chart-1` through `--chart-6`) through local `--ui-*` aliases so the page matches a theming host when present and falls back cleanly in a standalone browser:

  ```css
  :root {
    color-scheme: light dark;
    --ui-bg: var(--background, #ffffff);
    --ui-surface: var(--card, #f8fafc);
    --ui-border: var(--card-border, var(--border, #e2e8f0));
    --ui-fg: var(--foreground, #0f172a);
    --ui-muted: var(--muted-foreground, #475569);
    --ui-primary: var(--primary, #2563eb);
    --ui-primary-fg: var(--primary-foreground, #ffffff);
    --ui-success: var(--success, #16a34a);
    --ui-warning: var(--warning, #d97706);
    --ui-error: var(--error, #dc2626);
    --ui-chart-1: var(--chart-1, #2563eb);
    --ui-chart-2: var(--chart-2, #0891b2);
    --ui-chart-3: var(--chart-3, #7c3aed);
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --ui-bg: var(--background, #0f172a);
      --ui-surface: var(--card, #1e293b);
      --ui-border: var(--card-border, var(--border, #334155));
      --ui-fg: var(--foreground, #f8fafc);
      --ui-muted: var(--muted-foreground, #94a3b8);
      --ui-primary: var(--primary, #60a5fa);
      --ui-primary-fg: var(--primary-foreground, #0f172a);
    }
  }
  ```

- Never overwrite host token names (such as `--background` or `--foreground`) directly on `:root`, and never reference host-internal `--vscode-*` or `--app-*` variables.
- Keep `12px` as the minimum text size everywhere, including badges and SVG `<text>` labels. Use system font stacks (`system-ui, -apple-system, sans-serif`, `ui-monospace, monospace`) for standalone readability.
- **Canvas theme sync:** For `<canvas>`, read computed `--ui-*` colors from `getComputedStyle(document.documentElement)` on draw, and redraw on both `window.addEventListener('themechange', draw)` and `window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', draw)` without resetting interactive state.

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

- Single self-contained `.html` file with inline CSS/JS and zero external CDN dependencies.
- Uses semantic `--ui-*` tokens backed by optional host variables and accessible light/dark fallbacks, with no direct `:root` overrides of host token names.
- Minimum font size is `>= 12px` everywhere, including SVG labels and badges.
- Inline widgets stay `<= 450px` tall on desktop and `360px` mobile, avoid viewport-height sizing (`100vh` / `height: 100%`) and nested vertical scroll boxes, and omit `height` on `<agent-embed>`.
- Output location respects host artifact conventions or Git-excluded `.scratch/`, and all interactive controls have working listeners that update DOM state cleanly.
