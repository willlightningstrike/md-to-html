# md-to-html

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that converts Markdown files into polished, fully self-contained HTML pages. Choose from **10 distinctive visual styles** — from glassmorphism dark mode to WSJ broadsheet to Victorian herbarium.

Every output is a single `.html` file with all CSS inlined and fonts/libraries loaded via CDN. No build step, no dependencies — just open it in a browser.

## Sample Output

The same Markdown file rendered in different styles:

### modern-dark (default)
> Glassmorphism dark — animated glows, glass cards, Chart.js charts, scroll-reveal animations.

![modern-dark sample](samples/modern-dark.png)

### bloomberg-terminal
> Amber-on-black trader screen — IBM Plex Mono, function-key bar, ticker tape, ASCII charts.

![bloomberg-terminal sample](samples/bloomberg-terminal.png)

### editorial-dark
> Warm dark magazine longform — Newsreader serif body, warm gold accent, Roman-numeral sections.

![editorial-dark sample](samples/editorial-dark.png)

### annual-report
> Ivory + navy + brass institutional — Fraunces display, chapter numbers, strategist letter, SVG donut.

![annual-report sample](samples/annual-report.png)

### newspaper-wsj
> WSJ broadsheet — newsprint cream, dot texture, Playfair Display + Source Serif, hedcut, halftone charts.

![newspaper-wsj sample](samples/newspaper-wsj.png)

### ft-editorial
> FT salmon palette — Spectral serif headlines, oxford blue accents, chart-forward layout, Lex column.

![ft-editorial sample](samples/ft-editorial.png)

### botanical-garden
> Victorian herbarium parchment — EB Garamond + Pinyon Script, hand-drawn SVG plants, Latin binomials.

![botanical-garden sample](samples/botanical-garden.png)

### modern-fintech
> Flat near-black product dashboard — Geist sans + Geist Mono, electric blue, status dots, sparklines.

![modern-fintech sample](samples/modern-fintech.png)

### tactile-paper
> Cream paper letterpress — Cormorant + Crimson type, handwritten margin notes, rubber stamps, tally-mark charts.

![tactile-paper sample](samples/tactile-paper.png)

### swiss-minimal
> Paper-white editorial grid — signal red, hairline tables, oversized light section numbers.

![swiss-minimal sample](samples/swiss-minimal.png)

## Installation

### One-liner (recommended)

```bash
claude install-skill https://github.com/willlightningstrike/md-to-html
```

### Manual

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/willlightningstrike/md-to-html ~/.claude/skills/md-to-html
```

## Usage

In Claude Code, run:

```
/md-to-html path/to/file.md
```

This converts the file using the default **modern-dark** style and writes the HTML alongside the source.

### Picking a style

Pass a style name as the second argument or describe it in natural language:

```
/md-to-html report.md swiss-minimal
/md-to-html report.md wsj
```

Or just ask naturally:

```
Convert notes.md to HTML using the bloomberg terminal style
```

Claude will match partial keywords — `wsj`, `terminal`, `botanical`, `ft`, `salmon`, etc.

## Available Styles

| Style | Preview |
|---|---|
| **modern-dark** (default) | Glassmorphism dark — Inter, animated glows, glass cards, Chart.js, Mermaid, scroll-reveal |
| **swiss-minimal** | Paper-white editorial grid — signal red, hairline tables, oversized light section numbers |
| **bloomberg-terminal** | Amber-on-black trader screen — IBM Plex Mono, function-key bar, ticker tape, ASCII charts |
| **editorial-dark** | Warm dark magazine longform — Newsreader serif body, warm gold accent, Roman-numeral sections |
| **tactile-paper** | Cream paper letterpress — Cormorant + Crimson, typewriter labels, handwritten margin notes, rubber stamps |
| **annual-report** | Ivory + navy + brass institutional — Fraunces display, chapter numbers, strategist letter, SVG donut |
| **newspaper-wsj** | WSJ broadsheet — newsprint cream, dot texture, Playfair Display + Source Serif, hedcut, halftone charts |
| **ft-editorial** | FT salmon, chart-forward — Spectral headlines + Source Sans body, oxford blue + claret, Lex column |
| **botanical-garden** | Victorian herbarium parchment — EB Garamond + Pinyon Script, hand-drawn SVG plants, Latin binomials |
| **modern-fintech** | Flat near-black product dashboard — Geist sans + Geist Mono, electric blue, status dots, sparklines |

## How It Works

1. **Reads** the Markdown file (chunking large files automatically).
2. **Loads** the chosen style's design-system spec from `styles/<style-name>.md`.
3. **Generates** a complete HTML page following that style's palette, typography, layout, and component rules.
4. **Writes** the output to the same directory as the source file.
   - Default style: `file.html`
   - Other styles: `file_<style-name>.html` (so default output is never overwritten)
5. **Offers** a style picker — after generation, you can try a different style on the same file without re-running the command.

## Output conventions

- All CSS is inlined in a single `<style>` block.
- Google Fonts and JS libraries (Chart.js, Mermaid where applicable) are loaded via CDN `<link>`/`<script>` tags.
- Document language is auto-detected (`en`, `zh-Hant`, etc.) and set on `<html lang>`.
- `<title>` is derived from the first `# Heading` or the filename.

## File structure

```
md-to-html/
  SKILL.md                    # Main skill definition
  styles/
    modern-dark.md            # Default style spec
    swiss-minimal.md
    bloomberg-terminal.md
    editorial-dark.md
    tactile-paper.md
    annual-report.md
    newspaper-wsj.md
    ft-editorial.md
    botanical-garden.md
    modern-fintech.md
```

## License

MIT
