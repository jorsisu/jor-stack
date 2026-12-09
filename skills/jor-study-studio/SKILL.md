---
name: jor-study-studio
description: "Turn course notes, technical passages, or thread concepts into self-contained interactive HTML study artifacts—either compact inline concept widgets or a standalone Study Studio with explanations, examples, analogies, live playgrounds, tables, flashcards, and scenario quizzes. Use for study guides, interactive explanations, flashcards, or quizzes on pasted material; not for plain-text codebase or PR walkthroughs."
disable-model-invocation: true
metadata:
  based-on: "original by Jorge (study-studio)"
---

In Codex, use `$jor-...` for these commands, or `$jor-stack:jor-...` when the skill picker shows the plugin namespace.

# Jor Study Studio

Transform technical notes and explanations into active-learning HTML artifacts that combine conceptual clarity with hands-on experimentation and recall checks.

## Workflow

1. **Read `jor-generative-ui` first.** Read [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) and follow its self-contained HTML, semantic theming, responsive sizing, output-path, and delivery rules.
2. **Choose the mode** from the user's request:
   - **Inline Concept Widget** — Use when explaining a single concept/passage quickly in chat.
   - **Standalone Study Studio** — Use when the user asks for a study guide/studio, submits multiple topics, wants flashcards/quizzes, or asks to combine concepts from the thread.
3. **Design simple, hands-on interactive mechanics** (never static-only diagrams). Give each concept one clear cause-and-effect loop the learner can play with immediately using a few direct controls or one-click presets.
4. **Verify before replying.** Check the generated HTML against both [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) and the checklist below, then present the explanation with the embed or file link appropriate for the host.

## Mode 1: Inline Concept Widget

- Write a concise, structured explanation in chat (key concepts, edge cases, practical takeaway).
- Create one self-contained `.html` file following [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) (save in the host's user-facing artifact directory when available, otherwise `.scratch/study-studio/<slug>.html`—ensuring `.scratch/` is locally excluded via `git rev-parse --git-path info/exclude` when inside a Git repository). Embed inline with `<agent-embed src="file:///..."></agent-embed>` only when the host supports inline embeds; otherwise provide a clickable `file://` link.
- Keep height `<= 450px` on both desktop and mobile (`360px` wide) with at most **one compact control row**, transparent `<body>` when embedded, no outer card wrapper, no viewport-height sizing (`100vh`/`height: 100%`), and no nested scroll boxes.
- Make the widget focus on the passage's core mechanism: e.g., scenario/state pills (`Fits`, `Edge 1`, `Edge 2`, `Mitigation`), a toggleable comparison, or a live breakdown bar.

## Mode 2: Standalone Study Studio

- Create a full-page self-contained `.html` file following [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) (artifact directory when available, otherwise `.scratch/study-studio/<slug>.html`, locally excluded from Git when inside a repo). Do **not** embed inline; link to it in chat so the user opens it in a side pane or browser.
- Use solid `var(--ui-bg)` surface styling, bordered `var(--ui-surface)` panels, and a horizontally scrollable (`overflow-x: auto; white-space: nowrap`) tab strip.
- Include these sections:
  1. **Header + Mastery Pill**: Title, one-line scope, and live counters (`Cards: X/N | Quiz: Y/M`).
  2. **One Tab per Topic**, each containing:
     - **Brief Clear Explanation**: 3–4 crisp bullets capturing the core mental model, edge behaviors, and failure modes.
     - **Concrete Example**: A tangible, step-by-step walkthrough with real inputs/outputs (labeled *Illustrative* if numbers/outputs are synthetic).
     - **Natural Analogy** *(when helpful — do not force)*: An everyday mental-model parallel that makes the mechanism click intuitively; skip if no analogy fits cleanly.
     - **Interactive Playground**: Built per [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) — keep it simple, intuitive, and playable in seconds:
       - Focus on **one core cause-and-effect mechanic** per topic and start in a ready-to-play default state (no empty setup required).
       - Limit controls to **1–3 direct controls** (for example, a slider, a toggle, or a short editable input), plus an optional compact row of **2–4 one-click scenario presets** (such as `Normal`, `Edge Case`, `Fix`).
       - Avoid filter bars, search inputs, multi-dropdown toolbars, or dashboard-style parameter grids unless filtering or searching is the concept being studied; when multiple edge cases or fixes matter, expose them as one-click preset buttons instead of compound filters.
       - Pair every interaction with immediate visual feedback and a concise live `"Why it changed"` readout so the outcome explains itself without extra decoding.
     - **Supporting Tables / Visual Reinforcement**: Comparison matrices, decision tables, or breakdown bars that anchor limits, trade-offs, and behaviors.
  3. **Active Recall Tab (`Flashcards & Quiz`)**:
     - **Click-to-Flip Flashcards**: Cover definitions, exact API/system behaviors, edge cases, and "why" questions; include Prev/Next controls and a `"Mark as Reviewed"` toggle wired to the mastery pill.
     - **Scenario-Based Multiple-Choice Quiz**: Write realistic engineering situations ("What happens if...", "Why did this pass dev and fail in prod?") rather than word-matching trivia. Show instant per-question feedback with explanations, live score, and a Reset button.

## Content & Grounding Rules

- Anchor every edge case, stop reason, limit, and mitigation to the source notes.
- Label synthetic examples (such as sample token counts, dollar estimates, or mock outputs) clearly as **illustrative** unless exact figures were provided or verified.
- Keep chat prose and UI complementary: do not duplicate long paragraphs inside the artifact.

## Verification Checklist

- Self-contained `.html` file with `<meta name="color-scheme" content="light dark">`, inline CSS/JS (no external CDN dependency), and the `--ui-*` semantic theme variables from [../jor-generative-ui/SKILL.md](../jor-generative-ui/SKILL.md) supporting light/dark modes without overriding host tokens directly on `:root`.
- Minimum text size is `12px` everywhere, including SVG labels and badges.
- Placement and output path match mode and host (inline `<agent-embed>` without `height` only when supported and `<= 450px`; clickable `file://` link for standalone Study Studios or non-embed hosts; `.scratch/` excluded locally before writing inside a repo).
- Each Interactive Playground stays focused and easy to play: 1–3 direct controls (plus an optional row of 2–4 one-click presets), no off-topic filter/search/dropdown clutter, a ready-to-play initial state, and a live `"Why it changed"` readout.
- All interactive tabs, sliders, inputs, flashcards, and quiz buttons have working event listeners and update DOM state cleanly.

## Iterating on This Skill

Apply a user's request for a new study pattern (e.g., spaced-repetition ratings, Feynman "explain it back" prompts, or fill-in-the-blank code exercises) to the current study artifact only. Update this `SKILL.md` only when the user explicitly asks to change the skill itself, and edit only in the `jor-stack` source repository following [../jor-writing-for-agents/SKILL.md](../jor-writing-for-agents/SKILL.md)—never edit an installed plugin cache.
