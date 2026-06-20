---
name: md-to-html
description: Convert a markdown file to a styled HTML page in one of ten visual styles. Use when the user wants to render or convert a .md file to HTML, or invokes /md-to-html. Default style is modern-dark (glassmorphism); user can pick another by name (positional or natural language).
---

# Markdown to HTML Converter

Convert a markdown file into a polished, fully self-contained HTML page in one of **ten visual styles**. Default is `modern-dark`. Detailed style design systems live in `styles/<style-name>.md` (one file per style) — read only the one you need.

## Workflow

1. **Resolve the file path.** Use the first argument; if missing, ask the user.
2. **Resolve the style.** In order of precedence:
   - Explicit second positional token matching a style name (full or partial): `/md-to-html file.md wsj` → `newspaper-wsj`.
   - Natural-language match in the user's message: "use the bloomberg terminal style", "render as botanical", "ft please". Match against the table below (case-insensitive; substring OK — "wsj"/"newspaper" → `newspaper-wsj`; "terminal"/"bloomberg" → `bloomberg-terminal`; "glassmorphism"/"modern dark"/"default" → `modern-dark`; "ft"/"financial times"/"salmon" → `ft-editorial`).
   - **If nothing matches and no style is specified, use `modern-dark` (the default).** Do NOT guess. Do NOT ask.
3. **Read the file.** Use Read. For large files that exceed the token limit, chunk by 200 lines (`offset`/`limit`) until a chunk returns fewer lines than requested. Assemble silently.
4. **Read the style reference.** `Read` `<skill-dir>/styles/<style-name>.md`. Use ONLY that style file as the visual spec — its palette, fonts, components, and markdown-mapping rules override anything you remember from other styles.
5. **Analyze the markdown structure** (headings, tables, code, blockquotes, lists, numeric data, dates).
6. **Generate the full HTML** following that style's mapping rules. Inline all CSS in a single `<style>` block. Load Google Fonts and any libraries via CDN from the style file.
7. **Write the file.** Same directory as the source, `.html` extension. If the style is NOT the default, append `_<style>` before `.html` so the default output is never clobbered: `report.md` + `swiss-minimal` → `report_swiss-minimal.html`. Default style writes plain `report.html`.
8. **Confirm** with the output path and the **style-picker prompt below**.

## Available Styles

| Name | Mood |
|---|---|
| `modern-dark` | **(default)** Modern glassmorphism dark — Inter, animated glows, glass cards, Chart.js, Mermaid, scroll-reveal |
| `swiss-minimal` | Paper-white editorial grid — signal red, hairline tables, oversized light section numbers |
| `bloomberg-terminal` | Amber-on-black trader screen — IBM Plex Mono throughout, function-key bar, ticker tape, ASCII charts |
| `editorial-dark` | Warm dark magazine longform — Newsreader serif body, warm gold accent, Roman-numeral sections, no animation |
| `tactile-paper` | Cream paper letterpress — Cormorant + Crimson, typewriter labels, handwritten margin notes, rubber stamps, ledger tables, tally-mark charts |
| `annual-report` | Ivory + navy + brass institutional — Fraunces display, Inter body, chapter numbers, strategist letter, SVG donut |
| `newspaper-wsj` | WSJ broadsheet — newsprint cream w/ dot texture, trademark red, Playfair display + Source Serif body + Barlow Condensed labels, hedcut, halftone chart |
| `ft-editorial` | FT salmon, chart-forward — Spectral serif headlines + Source Sans body, oxford blue + claret, FT chart furniture, Lex column |
| `botanical-garden` | Victorian herbarium parchment — EB Garamond + Pinyon Script, hand-drawn SVG plants, plates with Latin binomials |
| `modern-fintech` | Flat near-black product dashboard — Geist sans + Geist Mono on numerics only, electric blue, status dots, conviction badges, sparklines |

## Common Markdown → HTML Element Rules (style-agnostic baseline)

Each style file overrides component CSS, but these basic mappings hold across all styles:

| Markdown | Element |
|---|---|
| `# Title` | Top-of-page header / masthead (style-specific markup) |
| `## Section` | A new `<section>` with the style's section-head pattern |
| `### Subheading` | Style's sub-heading pattern |
| Paragraph | `<p>` inside the style's body container |
| `> blockquote` | Style's quote/alert/callout pattern |
| `\| table \|` | Style's themed `<table>` |
| ` ``` ``` ` | `<pre><code>` (and `<div class="mermaid">…</div>` only in `modern-dark`) |
| `- list` / `1. list` | `<ul>` / `<ol>` |
| `**bold**` / `*italic*` / `[text](url)` | `<strong>` / `<em>` / `<a href>` |
| `---` | Style's horizontal rule pattern |

Always:
- Escape `<`, `>`, `&` inside `<code>` and `<pre>` blocks.
- Detect document language for `<html lang>` (Chinese-language source → `zh-Hant` etc.; otherwise `en`).
- Title in `<head>` = first `# Heading` or the filename.
- Output a **single fully self-contained HTML file** — all CSS inlined, all libraries via CDN, no external assets.

## Post-Generation Prompt (always emit this after writing)

After confirming the output path, ask the user whether they'd like to try a different style. Use the format below verbatim (substituting the actual path and current style):

```
Wrote: <output path>
Style: <current-style-name>

Want to try a different look? Reply with a style name (or just the keyword in quotes):

  - swiss-minimal       — Paper-white editorial grid; signal red
  - bloomberg-terminal  — Amber-on-black trader screen; dense monospace
  - editorial-dark      — Warm dark magazine; serif body, gold accent
  - tactile-paper       — Cream letterpress; rubber stamps, handwritten notes
  - annual-report       — Ivory + navy + brass; institutional document
  - newspaper-wsj       — WSJ broadsheet on newsprint; trademark red
  - ft-editorial        — FT salmon; chart-forward, Lex column
  - botanical-garden    — Victorian herbarium; hand-drawn plants
  - modern-fintech      — Flat near-black product dashboard
  - modern-dark         — (default) Glassmorphism dark with animated glows

Or say nothing and we're done.
```

Skip the current style from the list. If the user picks one, re-run the workflow with that style and the same source file.

## Common Mistakes

- Reading multiple style files when only one is needed — read only `styles/<chosen-style>.md` per generation.
- Falling back to `modern-dark` patterns (glass cards, glows, Chart.js, Mermaid) when a different style is chosen — every other style is opaque, no glow, and most have NO Chart.js / no Mermaid (build charts inline as SVG or plain HTML bars per the style spec).
- Overwriting the default `report.html` when generating a non-default style — always append `_<style>` to non-default outputs.
- Asking the user which style to use when no style was specified — the default is `modern-dark`; just use it. The style picker comes AFTER generation.
- Skipping the post-generation style-picker prompt.
- Inventing a style name not in the table.
- Writing to the wrong directory — always match the source markdown's directory.
- Giving up on large files — always chunk-read (200 lines at a time) files that exceed the token limit; continue until a chunk returns fewer lines than requested.
- Forgetting to escape `<`, `>`, `&` inside `<code>` and `<pre>` blocks.
- **SVG default fill is black.** On any style that hand-draws SVG (botanical-garden, ft-editorial, modern-fintech, annual-report, newspaper-wsj), always set `fill="none"` on open/stroked paths — open beziers in a stroke-only group get their implied closure filled solid black, producing stray dark slivers.
