---
name: annual-report
description: Institutional annual-report — ivory paper, deep navy ink, antique brass accent, Fraunces serif display, Inter body, chapter numbers, strategist letter, donut allocation, zero animation.
---

# Annual Report

Ivory paper (`#f5f1e8`), deep navy ink (`#0c1f3d`), antique brass accent (`#a87a3e`); muted crimson and forest green held for ticks only. Fraunces (variable serif, `opsz 144`) for display + numerals; Inter for body and labels; JetBrains Mono for tickers. Cover, chapter numbers with running headers, "Letter from the Chief Strategist," six-up at-a-glance figure block, star-rated sector cards, SVG donut allocation, R01/R02/R03 risk callouts. Fully opaque — "printed institutional document."

## Palette
```css
:root{
  --paper:#f5f1e8; --paper-warm:#fbf8f0; --paper-edge:#ede5d2;
  --ink:#0c1f3d;            /* deep navy */
  --ink-soft:#243653; --muted:#5a6478;
  --hair:#c9bea4; --rule:#b8ab8c;
  --brass:#a87a3e; --brass-soft:#c69a5e;
  --crimson:#8a2a2a;        /* sparingly */
  --green:#2e5b3c;
  --shadow:0 1px 0 rgba(12,31,61,.05),0 8px 24px -16px rgba(12,31,61,.18);
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght,SOFT@9..144,300;9..144,400;9..144,500;9..144,600;9..144,700;9..144,800&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```
```css
body{font-family:'Inter',-apple-system,sans-serif;font-size:15px;line-height:1.6;background:var(--paper);color:var(--ink);font-feature-settings:"ss01","cv11","tnum" 0}
.page{max-width:1180px;margin:0 auto;padding:0 56px}
```

## House Rules
```css
.rule-thick{height:3px;background:var(--ink)}
.rule-hair{height:1px;background:var(--hair)}
.rule-brass{height:1px;background:var(--brass)}
.rule-double{height:6px;border-top:1px solid var(--ink);border-bottom:1px solid var(--ink)}
```

## Masthead
```css
.masthead{padding-top:32px;padding-bottom:18px}
.masthead-bar{display:flex;align-items:center;justify-content:space-between;font-size:10.5px;letter-spacing:.22em;text-transform:uppercase;color:var(--ink-soft);font-weight:600}
.mark{display:inline-flex;align-items:center;gap:10px;font-family:'Fraunces',serif;font-weight:600;font-size:14px;color:var(--ink);text-transform:none}
.mark-glyph{width:26px;height:26px;border:1.5px solid var(--ink);border-radius:50%;display:inline-grid;place-items:center;font-family:'Fraunces',serif;font-style:italic;font-weight:600;font-size:13px}
```

## Cover (huge Fraunces title with italic brass clause)
```css
.cover{padding-top:72px;padding-bottom:88px;border-bottom:1px solid var(--hair)}
.cover-eyebrow{display:flex;align-items:center;gap:14px;font-size:11px;letter-spacing:.32em;text-transform:uppercase;color:var(--brass);font-weight:600;margin-bottom:28px}
.cover-eyebrow::after{content:"";flex:1;height:1px;background:var(--brass);opacity:.5}
.cover h1{font-family:'Fraunces',serif;font-weight:400;font-size:clamp(58px,7.4vw,104px);line-height:.96;letter-spacing:-.022em;color:var(--ink);font-variation-settings:"opsz" 144,"SOFT" 30;margin-bottom:32px}
.cover h1 em{font-style:italic;color:var(--brass);font-weight:400}
.cover-deck{font-family:'Fraunces',serif;font-weight:300;font-style:italic;font-size:24px;line-height:1.45;color:var(--ink-soft);max-width:760px;margin-bottom:56px}
.cover-meta{display:grid;grid-template-columns:repeat(4,1fr);gap:24px;border-top:1px solid var(--ink);padding-top:24px}
.meta-cell .lab{font-size:10px;letter-spacing:.24em;text-transform:uppercase;color:var(--muted);font-weight:600;margin-bottom:6px}
.meta-cell .val{font-family:'Fraunces',serif;font-size:18px;font-weight:500;color:var(--ink)}
```

## Chapter Scaffold (96px Fraunces chapter number)
```css
section{padding-top:80px;padding-bottom:24px}
.chapter-head{display:grid;grid-template-columns:200px 1fr;gap:48px;align-items:end;padding-bottom:28px;margin-bottom:44px;border-bottom:1px solid var(--ink);position:relative}
.chapter-head::after{content:"";position:absolute;left:0;right:0;bottom:-5px;height:1px;background:var(--ink)}
.chapter-num{font-family:'Fraunces',serif;font-weight:300;font-size:96px;line-height:.85;color:var(--ink);font-variation-settings:"opsz" 144;display:flex;align-items:flex-end;gap:6px}
.chapter-num sup{font-size:14px;vertical-align:top;letter-spacing:.18em;font-family:'Inter',sans-serif;font-weight:600;color:var(--brass);margin-top:10px}
.chapter-title{font-family:'Fraunces',serif;font-weight:500;font-size:36px;line-height:1.12;letter-spacing:-.012em;color:var(--ink)}
.chapter-sub{font-family:'Inter',sans-serif;font-size:12px;letter-spacing:.24em;text-transform:uppercase;color:var(--brass);font-weight:600;margin-bottom:12px}
.running{display:flex;justify-content:space-between;align-items:center;font-size:10px;letter-spacing:.24em;text-transform:uppercase;color:var(--muted);font-weight:600;padding:14px 0;border-top:1px solid var(--hair)}
.running .pg{font-family:'Fraunces',serif;font-style:italic;font-size:12px;letter-spacing:.04em;text-transform:none;color:var(--brass)}
```
Markup: `<div class="chapter-head"><div class="chapter-num"><sup>CHAPTER</sup>01</div><div><div class="chapter-sub">…</div><div class="chapter-title">…</div></div></div>`

## Strategist Letter (italic aside + body w/ brass drop cap)
```css
.letter{display:grid;grid-template-columns:1fr 1fr;gap:48px;padding-top:72px}
.letter-aside{border-top:1px solid var(--ink);padding-top:18px}
.letter-aside .lab{font-size:10px;letter-spacing:.28em;text-transform:uppercase;color:var(--muted);font-weight:600;margin-bottom:10px}
.letter-aside h2{font-family:'Fraunces',serif;font-weight:400;font-style:italic;font-size:42px;line-height:1.05;color:var(--ink);margin-bottom:18px}
.letter-aside .signoff{margin-top:28px;font-family:'Fraunces',serif;font-style:italic;font-size:18px;color:var(--ink);line-height:1.4}
.letter-aside .signoff .name{display:block;font-style:normal;font-weight:500;font-family:'Inter',sans-serif;font-size:12px;letter-spacing:.16em;text-transform:uppercase;color:var(--muted);margin-top:8px}
.letter-body{font-size:15.5px;line-height:1.72;color:var(--ink-soft)}
.letter-body p{margin-bottom:16px}
.lede::first-letter{font-family:'Fraunces',serif;font-weight:500;font-size:78px;line-height:.85;float:left;padding:4px 12px 0 0;color:var(--brass)}
```

## Key Figures (6-up Fraunces numerals)
```css
.figures{display:grid;grid-template-columns:repeat(6,1fr);border-top:1px solid var(--ink);border-bottom:1px solid var(--ink)}
.fig{padding:28px 18px 24px;border-right:1px solid var(--hair)}
.fig:last-child{border-right:none}
.fig .lab{font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);font-weight:600;margin-bottom:14px;min-height:28px}
.fig .num{font-family:'Fraunces',serif;font-weight:400;font-size:44px;line-height:1;letter-spacing:-.014em;color:var(--ink);font-variation-settings:"opsz" 144;font-feature-settings:"tnum"}
.fig .delta{margin-top:10px;font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500}
.delta.up{color:var(--green)} .delta.dn{color:var(--crimson)} .delta.flat{color:var(--muted)}
.fig .note{margin-top:12px;font-size:11px;color:var(--muted);line-height:1.4;font-style:italic;font-family:'Fraunces',serif}
```

## Report Tables (navy header bar, italic Roman row counters)
```css
table.report{width:100%;border-collapse:collapse;font-size:13.5px;background:var(--paper-warm);box-shadow:var(--shadow)}
table.report thead th{background:var(--ink);color:var(--paper-warm);text-align:left;font-family:'Inter',sans-serif;font-weight:600;font-size:10.5px;letter-spacing:.18em;text-transform:uppercase;padding:14px 16px}
table.report thead th.right{text-align:right}
table.report tbody td{padding:13px 16px;border-bottom:1px solid var(--paper-edge);color:var(--ink);vertical-align:top}
table.report tbody tr:last-child td{border-bottom:none}
table.report tbody tr:nth-child(even) td{background:rgba(184,171,140,.06)}
table.report td.right{text-align:right;font-variant-numeric:tabular-nums;font-family:'JetBrains Mono',monospace;font-size:12.5px}
table.report td.rank{font-family:'Fraunces',serif;font-style:italic;color:var(--brass);font-size:18px;width:48px;padding-top:11px}
table.report td.lab{font-weight:600;color:var(--ink)}
.tick{font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--brass);font-weight:500;letter-spacing:.02em}
```

## Numbered Themes (Fraunces brass `decimal-leading-zero`)
```css
.themes{counter-reset:theme;display:grid;grid-template-columns:1fr 1fr;gap:44px 56px}
.theme{counter-increment:theme;display:grid;grid-template-columns:64px 1fr;gap:18px;padding-top:18px;border-top:1px solid var(--hair)}
.theme::before{content:counter(theme,decimal-leading-zero);font-family:'Fraunces',serif;font-weight:300;font-size:44px;line-height:1;color:var(--brass);font-variation-settings:"opsz" 144}
.theme h4{font-family:'Fraunces',serif;font-weight:500;font-size:19px;line-height:1.28;color:var(--ink);margin-bottom:8px}
.theme p{font-size:13.5px;line-height:1.62;color:var(--ink-soft)}
```

## Pull Quote (oversized brass open-quote glyph)
```css
.pullquote{margin:56px auto 24px;max-width:900px;text-align:center;padding:0 24px}
.pullquote .glyph{font-family:'Fraunces',serif;font-style:italic;font-weight:300;font-size:96px;line-height:.4;color:var(--brass);display:block;margin-bottom:12px}
.pullquote blockquote{font-family:'Fraunces',serif;font-weight:400;font-style:italic;font-size:30px;line-height:1.35;color:var(--ink);letter-spacing:-.006em}
.pullquote cite{display:block;margin-top:18px;font-style:normal;font-size:11px;letter-spacing:.24em;text-transform:uppercase;color:var(--muted);font-weight:600}
```

## Disconnect Diagram (side-by-side panes)
```css
.disconnect{background:var(--paper-warm);border:1px solid var(--hair);padding:36px 40px;margin-top:16px;box-shadow:var(--shadow)}
.disconnect h4{font-family:'Fraunces',serif;font-style:italic;font-weight:400;font-size:22px;color:var(--ink);margin-bottom:4px}
.disconnect .cap{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--brass);font-weight:600;margin-bottom:28px}
.disc-grid{display:grid;grid-template-columns:1fr 80px 1fr;gap:0;align-items:stretch}
.disc-pane{border:1px solid var(--hair);padding:22px 24px;background:var(--paper)}
.disc-pane .lab{font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);font-weight:600;margin-bottom:14px}
.disc-pane .big{font-family:'Fraunces',serif;font-size:40px;line-height:1;font-variation-settings:"opsz" 144}
.disc-pane .big.up{color:var(--green)} .disc-pane .big.dn{color:var(--crimson)}
.disc-pane ul{margin-top:12px;list-style:none;font-size:12.5px;color:var(--ink-soft)}
.disc-pane li{padding:5px 0;border-top:1px dotted var(--hair);font-variant-numeric:tabular-nums}
.disc-axis{display:grid;place-items:center;font-family:'Fraunces',serif;font-style:italic;color:var(--brass);font-size:14px}
.disc-axis::before,.disc-axis::after{content:"";width:1px;height:40%;background:var(--brass);display:block;margin:8px 0}
```

## Sector View (star-rated cards in 2-up grid)
```css
.view-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:28px;margin-top:8px}
.view{background:var(--paper-warm);border:1px solid var(--hair);padding:24px 26px 22px;position:relative;box-shadow:var(--shadow)}
.view-head{display:flex;align-items:baseline;justify-content:space-between;gap:14px;margin-bottom:6px}
.view-head h4{font-family:'Fraunces',serif;font-weight:500;font-size:19px;color:var(--ink);line-height:1.3}
.view-stars{font-family:'Fraunces',serif;color:var(--brass);font-size:16px;letter-spacing:2px;white-space:nowrap}
.view-stars .off{color:var(--hair)}
.view-rank{font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--brass);font-weight:600;margin-bottom:14px}
.view p{font-size:13.5px;line-height:1.62;color:var(--ink-soft);margin-bottom:12px}
.view .tickers{margin-top:14px;padding-top:12px;border-top:1px solid var(--hair);font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);font-weight:600}
.view .tickers strong{font-family:'JetBrains Mono',monospace;color:var(--ink);font-weight:600;letter-spacing:0;text-transform:none;margin-left:8px}
.view.caution{background:rgba(138,42,42,.04)}
.view.caution .view-rank,.view.caution .view-stars{color:var(--crimson)}
```

## Allocation Donut (SVG, static)
```css
.alloc{display:grid;grid-template-columns:280px 1fr;gap:56px;align-items:center;background:var(--paper-warm);border:1px solid var(--hair);padding:36px 40px;box-shadow:var(--shadow)}
.alloc-legend{display:grid;gap:14px}
.leg-row{display:grid;grid-template-columns:18px 1fr 60px 80px;gap:14px;align-items:center;padding-bottom:12px;border-bottom:1px solid var(--hair);font-size:13px}
.leg-row:last-child{border-bottom:none}
.leg-swatch{width:14px;height:14px;border-radius:2px}
.leg-name{color:var(--ink);font-weight:500}
.leg-pct{font-family:'Fraunces',serif;font-size:22px;color:var(--ink);text-align:right;font-variation-settings:"opsz" 144}
.leg-group{font-size:10px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);font-weight:600;text-align:right}
```
Draw a navy→brass donut in inline SVG. No Chart.js.

## Risk Callouts (R01 / R02 / R03 rows)
```css
.risks{counter-reset:risk;border-top:1px solid var(--ink)}
.risk{counter-increment:risk;display:grid;grid-template-columns:80px 1fr 180px;gap:28px;padding:22px 0;border-bottom:1px solid var(--hair);align-items:baseline}
.risk::before{content:"R" counter(risk,decimal-leading-zero);font-family:'JetBrains Mono',monospace;font-size:13px;letter-spacing:.14em;color:var(--brass);font-weight:500}
.risk h5{font-family:'Fraunces',serif;font-weight:500;font-size:18px;color:var(--ink);line-height:1.32}
.risk p{font-size:13px;color:var(--ink-soft);margin-top:6px;line-height:1.6}
.risk .lvl{font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);font-weight:600;text-align:right}
.risk .lvl strong{display:block;margin-top:4px;font-family:'Fraunces',serif;font-style:italic;font-size:17px;letter-spacing:0;text-transform:none;font-weight:400}
.lvl.high strong{color:var(--crimson)} .lvl.mid strong{color:var(--brass)}
```

## Colophon Footer
```css
.colophon{margin-top:72px;padding:36px 0 48px;border-top:1px solid var(--ink);display:grid;grid-template-columns:1fr 1fr 1fr;gap:32px;font-size:11.5px;color:var(--muted);line-height:1.6}
.colophon .lab{font-size:10px;letter-spacing:.24em;text-transform:uppercase;color:var(--ink);font-weight:600;margin-bottom:8px;font-family:'Inter',sans-serif}
.colophon .disclaimer{grid-column:1/-1;border-top:1px solid var(--hair);padding-top:18px;margin-top:12px;font-style:italic;font-family:'Fraunces',serif;font-size:12px;color:var(--muted)}
```

```css
.twocol{display:grid;grid-template-columns:1fr 1fr;gap:44px}
.threecol{display:grid;grid-template-columns:repeat(3,1fr);gap:32px}
```

## Markdown → HTML Mapping
- `# Title` → `.masthead` (mark glyph + bar) → `.cover` (eyebrow + h1 with `<em>` for italic-brass clause + italic Fraunces deck + 4-up `.cover-meta`)
- Lead paragraph block → `.letter` (italic aside + body with `<p class="lede">`)
- KPI grid → `.figures` (six `.fig` cards with Fraunces numerals)
- `## Heading N` → `<section>` with running header above + `.chapter-head` (`CHAPTER 01` superscript + 96px numeral + brass sub-label + title)
- `### Subheading` → `h3` styled `font-family:'Fraunces',serif;font-weight:500;font-size:24px;color:var(--ink);margin:64px 0 18px`
- Tables → `<table class="report">` (navy header bar); italic Roman lowercase `.rank` counters in brass
- Numbered themes/topics → `.themes` grid with Fraunces `decimal-leading-zero` brass numerals
- Blockquotes → `.pullquote` with brass `&ldquo;` glyph; `<cite>` underneath
- Sector picks / outlook → `.view-grid` of `.view` cards with `.view-stars` (Fraunces brass stars, `.off` for unfilled), `.view.caution` for reduces
- Allocation → SVG donut in `.alloc` with `.alloc-legend` (color swatch + name + group label + Fraunces pct)
- Risks → `.risks` with auto R01/R02/R03 numbering and right-aligned italic severity (`.lvl.high` / `.lvl.mid`)
- Disconnect/two-side diagrams → `.disconnect` w/ `.disc-grid` panes
- Footer → `.colophon` with three label/text blocks + italic Fraunces disclaimer
- NO Chart.js, NO Mermaid, NO animation, no glassmorphism — fully opaque printed register

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght,SOFT@9..144,300;9..144,400;9..144,500;9..144,600;9..144,700;9..144,800&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="page">
    <header class="masthead"><div class="masthead-bar">…</div><div class="rule-thick"></div><div class="rule-hair"></div></header>
    <section class="cover">…</section>
    <section><div class="letter">…</div></section>
    <section><div class="chapter-sub">At a glance</div><div class="figures">…</div></section>
    <div class="running">…</div>
    <section><div class="chapter-head"><div class="chapter-num"><sup>CHAPTER</sup>01</div><div>…</div></div>…</section>
    …
    <footer class="colophon">…<p class="disclaimer">…</p></footer>
  </div>
</body></html>
```
