---
name: bloomberg-terminal
description: Amber-on-black trader-screen aesthetic — IBM Plex Mono throughout, function-key bar, command line, numbered panels, ticker tape, ASCII diagrams, status bar.
---

# Bloomberg Terminal

Pure-black canvas, amber chrome (`#ffa028`), white body, green/red ticks, cyan tickers. Monospace everywhere. Dense, function-key bar at top, scrolling ticker tape, status bar at bottom. Optional CRT scanline overlay.

## Palette
```css
:root{
  --bg:#000000; --bg-2:#0a0a0a; --panel:#0d0d0d;
  --border:#2a2a2a; --border-bright:#3a3a3a;
  --amber:#ffa028; --amber-bright:#ffb84d; --amber-dim:#a06818;
  --white:#f0f0f0; --grey:#8a8a8a; --grey-dim:#555;
  --green:#00ff66; --green-dim:#008833;
  --red:#ff3355; --red-dim:#882233;
  --cyan:#00d8ff; --magenta:#ff00aa; --yellow:#ffe800; --blue:#3c8eff;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```
```css
body{font-family:'IBM Plex Mono','Consolas','Menlo',ui-monospace,monospace;font-size:13px;line-height:1.45;background:var(--bg);color:var(--white);font-feature-settings:'tnum','zero'}
a{color:var(--cyan);text-decoration:none} a:hover{text-decoration:underline}
```

## CRT Scanline Overlay (optional)
```css
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:200;background:repeating-linear-gradient(to bottom,rgba(255,255,255,.015) 0,rgba(255,255,255,.015) 1px,transparent 1px,transparent 3px);mix-blend-mode:screen}
```

## Function-Key Bar (sticky top — F1 HELP, F2 EQTY, …)
```css
.fnbar{position:sticky;top:0;z-index:50;display:flex;flex-wrap:wrap;background:var(--amber);color:#000;font-weight:700;font-size:11px;letter-spacing:.04em;border-bottom:1px solid #000}
.fnbar .k{padding:5px 10px;border-right:1px solid #000;white-space:nowrap}
.fnbar .k strong{background:#000;color:var(--amber);padding:0 4px;margin-right:6px;display:inline-block}
.fnbar .right{margin-left:auto;display:flex}
```
```html
<nav class="fnbar">
  <span class="k"><strong>F1</strong>HELP</span><span class="k"><strong>F2</strong>EQTY</span>
  <span class="k"><strong>F3</strong>NEWS</span><span class="k"><strong>F4</strong>SECT</span>
  <span class="k"><strong>F5</strong>QUOTE</span><span class="k"><strong>F6</strong>CHART</span>
  <span class="k"><strong>F7</strong>PORT</span><span class="k"><strong>F8</strong>RV</span>
  <span class="k right"><strong>MENU</strong>HOME</span>
</nav>
```

## Command Line (with blinking caret)
```css
.cmd{background:var(--bg);border-bottom:1px solid var(--border);padding:6px 12px;display:flex;gap:14px;font-size:12px;color:var(--grey)}
.cmd .prompt{color:var(--amber);font-weight:700}
.cmd .typed{color:var(--white)}
.cmd .blink{display:inline-block;width:8px;height:14px;background:var(--amber);vertical-align:-3px;margin-left:2px;animation:blink 1s steps(2,start) infinite}
@keyframes blink{to{visibility:hidden}}
```
```html
<div class="cmd">
  <span><span class="prompt">&gt;</span> <span class="typed">SPX &lt;Index&gt; WEI &lt;GO&gt;</span><span class="blink"></span></span>
  <span>SESSION … · USER WLAW · 13MAY26 09:14:22 EDT</span>
</div>
```

## Banner Header
```css
.banner{border:1px solid var(--amber);margin-bottom:12px}
.banner .top{background:var(--amber);color:#000;padding:4px 10px;font-size:11px;font-weight:700;letter-spacing:.05em;display:flex;justify-content:space-between}
.banner .body{padding:14px;display:grid;grid-template-columns:1fr auto;gap:14px;align-items:end}
.banner h1{font-size:22px;letter-spacing:.02em;color:var(--amber);font-weight:700;line-height:1.1}
.banner h1 small{display:block;color:var(--white);font-size:12px;font-weight:400;margin-top:6px;letter-spacing:0}
.banner .stamp{text-align:right;font-size:11px;color:var(--grey);line-height:1.6}
.banner .stamp .v{color:var(--white)}
```

## Numbered Panels (amber title bars)
```css
.panel{border:1px solid var(--border);margin-bottom:12px;background:var(--panel)}
.panel > .head{background:var(--amber);color:#000;padding:3px 8px;font-size:11px;font-weight:700;letter-spacing:.05em;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #000}
.panel > .head .right{font-weight:400;font-size:10px}
.panel > .body{padding:10px 12px}
.panel.alt > .head{background:#1a1a1a;color:var(--amber);border-bottom:1px solid var(--border)}
```
Title format: `1) MAJOR US INDICES`, `2) SENTIMENT`, …

## Grid Layouts
```css
.row{display:grid;gap:12px}
.r-4{grid-template-columns:repeat(4,1fr)}
.r-2{grid-template-columns:1fr 1fr}
.r-3{grid-template-columns:repeat(3,1fr)}
.r-23{grid-template-columns:2fr 3fr}
.r-32{grid-template-columns:3fr 2fr}
```

## Index Quote Box
```css
.quote{padding:10px 12px;border:1px solid var(--border);background:var(--bg-2)}
.quote .name{font-size:11px;color:var(--amber);font-weight:700;letter-spacing:.05em}
.quote .px{font-size:24px;color:var(--white);margin-top:6px;font-weight:600}
.quote .chg{margin-top:4px;font-size:13px;font-weight:600}
.quote .note{margin-top:6px;font-size:11px;color:var(--grey);line-height:1.4}
.up{color:var(--green)} .down{color:var(--red)} .flat{color:var(--yellow)}
.key{color:var(--amber)} .dim{color:var(--grey)} .mut{color:var(--grey-dim)}
.acc{color:var(--cyan)} .mag{color:var(--magenta)}
```

## Tables (dotted dividers)
```css
table.t{width:100%;border-collapse:collapse;font-size:12px}
table.t th{text-align:left;background:#1a1a1a;color:var(--amber);font-weight:700;padding:5px 8px;border-bottom:1px solid var(--border);letter-spacing:.04em;font-size:10.5px;text-transform:uppercase}
table.t td{padding:5px 8px;border-bottom:1px dotted var(--border);vertical-align:top}
table.t tr:nth-child(even) td{background:rgba(255,255,255,0.015)}
table.t tr:hover td{background:rgba(255,160,40,0.06)}
table.t .num{text-align:right;font-variant-numeric:tabular-nums}
table.t .rk{color:var(--grey);width:30px}
table.t .tk{color:var(--cyan);font-weight:600}
```

## BN-Style Tags + Headline List
```css
.tag{display:inline-block;background:var(--amber);color:#000;padding:0 5px;font-size:10px;font-weight:700;letter-spacing:.04em;margin-right:6px}
.tag.r{background:var(--red);color:#000} .tag.g{background:var(--green);color:#000}
.tag.c{background:var(--cyan);color:#000} .tag.m{background:var(--magenta);color:#000}
.tag.w{background:var(--white);color:#000}

.hl{padding:0;margin:0;list-style:none}
.hl li{display:grid;grid-template-columns:60px 1fr auto;gap:10px;padding:6px 8px;border-bottom:1px dotted var(--border);font-size:12.5px;align-items:baseline}
.hl li:last-child{border-bottom:none}
.hl li:hover{background:rgba(255,160,40,0.06)}
.hl .tk{color:var(--cyan);font-weight:600;font-size:11px}
.hl .imp{color:var(--amber);font-size:11px;letter-spacing:.04em}
```

## Ticker Tape (scrolling)
```css
.tape{overflow:hidden;border-top:1px solid var(--border);border-bottom:1px solid var(--border);background:#050505;padding:6px 0;margin-bottom:12px;font-size:12px;white-space:nowrap}
.tape .strip{display:inline-block;padding-left:100%;animation:scroll 60s linear infinite}
.tape .item{margin-right:32px;color:var(--white)}
@keyframes scroll{0%{transform:translateX(0)}100%{transform:translateX(-100%)}}
```

## ASCII Diagrams (preserved, amber)
```css
.ascii{font-family:'IBM Plex Mono',monospace;color:var(--amber);font-size:11px;line-height:1.35;white-space:pre;padding:8px 0;overflow-x:auto}
```
Use box-drawing chars `┌─┐│└─┘◄►⇄` to render disconnect diagrams, network flows, etc.

## Bar Chart
```css
.bars{display:grid;gap:4px;font-size:11.5px}
.bars .row{display:grid;grid-template-columns:200px 1fr 60px;gap:10px;align-items:center}
.bars .bar{height:12px;background:#151515;border:1px solid var(--border)}
.bars .bar > span{display:block;height:100%;background:var(--amber)}
.bars .row.c .bar > span{background:var(--cyan)}
.bars .row.g .bar > span{background:var(--green)}
.bars .pct{text-align:right;color:var(--white)}
```

## Alerts (left-bar)
```css
.alert{border-left:3px solid var(--amber);padding:6px 10px;background:rgba(255,160,40,0.06);font-size:12.5px;margin:6px 0}
.alert.r{border-color:var(--red);background:rgba(255,51,85,0.06)}
.alert.g{border-color:var(--green);background:rgba(0,255,102,0.05)}
.alert.c{border-color:var(--cyan);background:rgba(0,216,255,0.05)}
.alert strong{color:var(--amber)}
.alert.r strong{color:var(--red)} .alert.g strong{color:var(--green)} .alert.c strong{color:var(--cyan)}
```

## Status Bar (fixed bottom)
```css
.status{position:fixed;bottom:0;left:0;right:0;background:var(--amber);color:#000;font-size:10.5px;font-weight:700;letter-spacing:.04em;padding:3px 12px;display:flex;gap:18px;justify-content:space-between;border-top:1px solid #000;z-index:100}
.status .blk{display:flex;gap:18px}
```

## Frame
```css
.frame{padding:14px 14px 60px;max-width:1480px;margin:0 auto}
```

## Markdown → HTML Mapping
- `# Title` → `.banner` with amber title and right-side `.stamp` block for metadata
- `## Heading N` → `<section class="panel">` with `N) HEADING` in `.head` (all-caps, amber bar)
- `### Subheading` → `h2.sec` (small amber uppercase) or sub-panel `.panel.alt`
- Tables → `<table class="t">`; `.num` for right-aligned numerics, `.tk` for tickers (cyan), `.rk` for rank
- Numbered theme/headline lists → `<ul class="hl">` with mono `<span class="tk">01·AI</span>` tags and `.imp` star ratings
- Blockquotes → `.alert` (default amber) or `.alert.r/g/c` variants
- ASCII art / diagrams → `<div class="ascii">…</div>` (preserve whitespace; box-drawing chars OK)
- Numerical lists → `.bars` for allocations/comparisons
- Tickers in prose → `<span class="acc">SPX</span>` (cyan). Up/down → `.up`/`.down` (green/red)
- `---` → `<hr>` styled `border-top:1px dashed var(--border)`
- Always include `.fnbar`, optional `.cmd`, `.tape`, and `.status` for chrome

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <nav class="fnbar">…</nav>
  <div class="cmd">…</div>
  <div class="frame">
    <section class="banner">…</section>
    <div class="tape"><div class="strip">…</div></div>
    <section class="row r-32"><div class="panel">…</div><div class="panel">…</div></section>
    … more panels …
  </div>
  <div class="status">…</div>
</body></html>
```
