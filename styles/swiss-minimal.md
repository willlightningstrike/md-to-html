---
name: swiss-minimal
description: Paper-white editorial grid in International Typographic style — pure white, signal red accent, hairline tables, oversized light section numbers, mono figures.
---

# Swiss Minimal

Pure white background, near-black ink, one signal-red accent. 12-column grid; every section uses a `sec-num | content` rhythm with oversized light numerals over a 32px black rule. Hairline borders, tabular figures right-aligned, no animation.

## Palette
```css
:root{
  --paper:#ffffff;
  --ink:#0a0a0a; --ink-2:#1a1a1a;
  --muted:#737373;
  --hair:#e5e5e5; --hair-2:#d4d4d4;
  --accent:#e10600;       /* signal red */
  --accent-soft:#fdecea;
  --up:#0a8a3a; --down:#e10600; --warn:#b45309;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
```
```css
body{font-family:'Inter Tight','Helvetica Neue',sans-serif;font-feature-settings:'ss01','cv11','tnum';font-size:15px;line-height:1.55;color:var(--ink);background:var(--paper)}
.mono{font-family:'JetBrains Mono',ui-monospace,monospace;font-feature-settings:'tnum'}
```

## Frame & Top Bar
```css
.frame{max-width:1240px;margin:0 auto;padding:32px 40px 120px;border-left:1px solid var(--hair);border-right:1px solid var(--hair);min-height:100vh}
.topbar{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;padding-bottom:18px;border-bottom:1px solid var(--ink);font-size:11px;text-transform:uppercase;letter-spacing:.14em;font-weight:600}
.topbar .center{text-align:center} .topbar .right{text-align:right;color:var(--muted)}
```

## Masthead (12-col grid)
```css
.masthead{display:grid;grid-template-columns:repeat(12,1fr);gap:24px;padding:48px 0 56px;border-bottom:1px solid var(--ink)}
.masthead .eyebrow{grid-column:1/span 12;font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);font-weight:600}
.masthead h1{grid-column:1/span 9;font-size:clamp(40px,6vw,84px);line-height:.95;letter-spacing:-.035em;font-weight:800;margin-top:12px}
.masthead h1 .accent{color:var(--accent)}
.masthead .meta{grid-column:10/span 3;margin-top:18px;font-size:12px;color:var(--muted);border-left:1px solid var(--hair);padding-left:16px}
.masthead .meta dt{text-transform:uppercase;letter-spacing:.12em;font-size:10px;color:var(--ink);font-weight:700;margin-top:10px}
.masthead .meta dt:first-child{margin-top:0}
.masthead .meta dd{font-size:13px;margin-top:2px}
```

## Section Scaffold — `sec-num` + `sec-head` + `body`
Each `## Heading` becomes a numbered section. Number is shown as oversized light numeral `01`, `02`, … above a 32px black rule, with an uppercase label below.

```css
section{display:grid;grid-template-columns:repeat(12,1fr);gap:24px;padding:72px 0;border-bottom:1px solid var(--hair)}
section .sec-num{grid-column:1/span 2;font-size:13px;letter-spacing:.18em;text-transform:uppercase;font-weight:700}
section .sec-num .big{display:block;font-size:64px;line-height:1;letter-spacing:-.04em;font-weight:300;margin-bottom:8px}
section .sec-num .rule{display:block;width:32px;height:2px;background:var(--ink);margin-bottom:14px}
section .sec-head{grid-column:3/span 10}
section h2{font-size:clamp(28px,3.4vw,46px);line-height:1.02;letter-spacing:-.025em;font-weight:700;margin-bottom:8px}
section .lede{font-size:18px;line-height:1.5;color:var(--ink-2);max-width:62ch;margin-top:14px}
section .body{grid-column:3/span 10;margin-top:36px}
.cols-2{display:grid;grid-template-columns:1fr 1fr;gap:48px}
.cols-3{display:grid;grid-template-columns:repeat(3,1fr);gap:32px}
```

Section markup:
```html
<section>
  <div class="sec-num"><span class="big">01</span><span class="rule"></span>Market<br>Overview</div>
  <div class="sec-head"><h2>…</h2><p class="lede">…</p></div>
  <div class="body">…</div>
</section>
```

## Index Strip (4-up KPIs)
```css
.indices{display:grid;grid-template-columns:repeat(4,1fr);border-top:1px solid var(--ink);border-bottom:1px solid var(--ink);margin-top:8px}
.indices .cell{padding:24px 20px;border-right:1px solid var(--hair)}
.indices .cell:last-child{border-right:none}
.indices .label{font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--muted);font-weight:600}
.indices .value{font-size:34px;letter-spacing:-.02em;font-weight:700;margin-top:10px;line-height:1}
.indices .delta{margin-top:8px;font-size:13px;font-weight:600}
.delta.up{color:var(--up)} .delta.down{color:var(--down)}
.indices .note{font-size:11px;color:var(--muted);margin-top:14px;line-height:1.4}
```

## Numbered Topic List (red mono `decimal-leading-zero`)
```css
.topics{counter-reset:topic;border-top:1px solid var(--ink)}
.topic{display:grid;grid-template-columns:64px 1fr;gap:24px;padding:24px 0;border-bottom:1px solid var(--hair);counter-increment:topic}
.topic::before{content:counter(topic,decimal-leading-zero);font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:500;color:var(--accent);letter-spacing:.05em;padding-top:4px}
.topic h3{font-size:17px;line-height:1.3;letter-spacing:-.01em;font-weight:700;margin-bottom:6px}
.topic p{font-size:14px;color:var(--ink-2);line-height:1.55}
```

## Hairline Tables
```css
.tbl{width:100%;border-collapse:collapse;font-size:13px;border-top:1px solid var(--ink);border-bottom:1px solid var(--ink)}
.tbl th{text-align:left;font-weight:700;font-size:10px;text-transform:uppercase;letter-spacing:.14em;padding:14px 12px 10px;border-bottom:1px solid var(--ink);color:var(--ink);vertical-align:bottom}
.tbl td{padding:12px;border-bottom:1px solid var(--hair);vertical-align:top;font-size:13px}
.tbl tr:last-child td{border-bottom:none}
.tbl .num{text-align:right;font-variant-numeric:tabular-nums;font-family:'JetBrains Mono',monospace;font-size:12.5px}
.tbl .rank{width:36px;font-family:'JetBrains Mono',monospace;color:var(--muted);font-size:11px}
.up{color:var(--up)} .down{color:var(--down)} .warn{color:var(--warn)}
```

## Pull Quote (red left rule)
```css
.pull{border-left:3px solid var(--accent);padding:8px 0 8px 24px;margin:32px 0;font-size:22px;line-height:1.35;letter-spacing:-.015em;font-weight:500;color:var(--ink);max-width:60ch}
```

## Callouts (bordered with corner tag)
```css
.callout{border:1px solid var(--ink);padding:18px 20px;margin-top:18px;font-size:14px}
.callout .tag{display:inline-block;font-size:10px;letter-spacing:.18em;text-transform:uppercase;background:var(--ink);color:#fff;padding:3px 8px;margin-bottom:10px;font-weight:700}
.callout.warn{border-color:var(--warn)} .callout.warn .tag{background:var(--warn)}
.callout.up{border-color:var(--up)} .callout.up .tag{background:var(--up)}
```

## Allocation = Plain Horizontal Bars (no Chart.js)
```css
.alloc{display:grid;gap:6px;margin-top:8px}
.alloc .row{display:grid;grid-template-columns:200px 1fr 50px;gap:14px;align-items:center;font-size:13px}
.alloc .bar{height:14px;background:var(--hair);position:relative}
.alloc .bar > span{position:absolute;left:0;top:0;bottom:0;background:var(--ink)}
.alloc .row.attack .bar > span{background:var(--ink)}
.alloc .row.core .bar > span{background:var(--accent)}
.alloc .row.defense .bar > span{background:var(--muted)}
.alloc .pct{font-family:'JetBrains Mono',monospace;text-align:right;font-weight:600}
```

## Calendar Table (mono dates, red importance)
```css
.cal{width:100%;border-collapse:collapse;font-size:13px;border-top:1px solid var(--ink);border-bottom:1px solid var(--ink)}
.cal td{padding:14px 12px;border-bottom:1px solid var(--hair);vertical-align:top}
.cal tr:last-child td{border-bottom:none}
.cal .date{font-family:'JetBrains Mono',monospace;font-size:12px;width:130px;color:var(--ink);font-weight:600}
.cal .imp{width:90px;text-align:right;color:var(--accent);font-weight:700;letter-spacing:.05em;font-size:11px}
```

## Star Rating (square dots)
```css
.stars{display:inline-flex;gap:3px;vertical-align:middle;margin-left:8px}
.stars span{width:8px;height:8px;background:var(--ink);display:inline-block}
.stars span.off{background:var(--hair-2)}
```

## Footer
```css
footer{margin-top:80px;padding-top:24px;border-top:1px solid var(--ink);display:grid;grid-template-columns:1fr 1fr 1fr;gap:24px;font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
footer .right{text-align:right}
.disclaimer{margin-top:24px;font-size:11px;color:var(--muted);line-height:1.6;max-width:80ch;text-transform:none;letter-spacing:0}
```

## Markdown → HTML Mapping
- `# Title` → `.masthead` with eyebrow + h1 (one phrase can get `.accent` red color) + `<dl class="meta">` for any metadata
- `## Heading N` → `<section>` with auto-numbered `.sec-num` (use the order in the doc), `.sec-head` for title/lede, `.body` for content
- `### Subheading` → small uppercase letterspaced label like `<h3 style="font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);font-weight:700">…</h3>`
- Tables → `<table class="tbl">`; right-align numeric columns with `.num`; rank/index columns with `.rank`
- Blockquotes → `.pull` for emphatic ones; `.callout` (with `.warn` or `.up` modifier) for boxed notes
- Numbered lists with descriptions → `.topics` / `.topic`
- Code/diagrams: minimal — render as plain `<pre><code>` with hairline border. No Chart.js, no Mermaid; build any charts as plain HTML bars.
- `---` → `<hr style="border-color:var(--hair);margin:48px 0">`

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="frame">
    <div class="topbar">…</div>
    <header class="masthead">…</header>
    <section>…</section><section>…</section>…
    <footer>…</footer>
    <div class="disclaimer">…</div>
  </div>
</body></html>
```
