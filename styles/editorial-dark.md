---
name: editorial-dark
description: Dark magazine longform — warm near-black opaque surfaces, Newsreader serif body, warm gold accent, Roman numeral section markers, hanging-quote pull quotes, zero animation.
---

# Editorial Dark

Warm near-black surfaces (`#131316`/`#1b1b1f`), **fully opaque** — no `backdrop-filter`, no glows, no noise. Newsreader serif for everything prose, Inter only for labels, JetBrains Mono only for tickers/figures. Centered layout, Roman numeral section markers, drop caps, hanging-quote pull quotes. Warm editorial gold (`#e9b059`) does almost all the lifting.

## Palette
```css
:root{
  --bg:#131316; --bg-2:#0e0e11;
  --panel:#1b1b1f; --panel-2:#222226;
  --ink:#ededed; --ink-2:#c8c8cc; --ink-3:#a4a4aa;
  --muted:#7c7c84; --dim:#5a5a62;
  --hair:#2c2c33; --hair-2:#3a3a43; --rule:#4a4a52;
  --gold:#e9b059; --gold-2:#f0c885;
  --coral:#ef7c5a;
  --up:#56c189; --down:#e16b6b; --warn:#d99a4b; --quote:#d8b475;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,300;0,6..72,400;0,6..72,500;0,6..72,600;0,6..72,700;0,6..72,800;1,6..72,400;1,6..72,500&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```
```css
body{font-family:'Inter',sans-serif;font-size:16px;line-height:1.65;background:var(--bg);color:var(--ink);font-feature-settings:'ss01','cv11'}
.serif{font-family:'Newsreader','Source Serif Pro',Georgia,serif;font-feature-settings:'ss03','onum'}
.mono{font-family:'JetBrains Mono',ui-monospace,monospace;font-feature-settings:'tnum'}
```

## Masthead Strip
```css
.masthead{border-bottom:1px solid var(--hair);background:var(--bg-2)}
.masthead .inner{max-width:1160px;margin:0 auto;padding:14px 32px;display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:24px;font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);font-weight:600}
.masthead .brand{font-family:'Newsreader',serif;font-style:italic;font-weight:500;font-size:18px;letter-spacing:.01em;text-transform:none;color:var(--gold);text-align:center}
.masthead .right{text-align:right}
```

## Article Frame & Column Widths
```css
.article{max-width:1160px;margin:0 auto;padding:64px 32px 96px}
.col{max-width:720px;margin:0 auto}
.col-wide{max-width:980px;margin:0 auto}
```

## Headline Block (centered, with kicker rules)
```css
.kicker{font-size:12px;letter-spacing:.28em;text-transform:uppercase;color:var(--gold);font-weight:700;text-align:center;margin-bottom:24px}
.kicker::before,.kicker::after{content:"";display:inline-block;width:32px;height:1px;background:var(--gold);vertical-align:middle;margin:0 14px}
h1.headline{font-family:'Newsreader',serif;font-weight:700;font-size:clamp(40px,5.6vw,72px);line-height:1.02;letter-spacing:-.015em;text-align:center;color:var(--ink);max-width:18ch;margin:0 auto}
h1.headline em{font-style:italic;color:var(--gold);font-weight:600}
.deck{font-family:'Newsreader',serif;font-size:20px;line-height:1.5;color:var(--ink-2);text-align:center;max-width:60ch;margin:24px auto 0;font-weight:400}
.byline{margin:36px auto 0;text-align:center;font-size:12px;letter-spacing:.16em;text-transform:uppercase;color:var(--muted);font-weight:600}
.byline .by{color:var(--ink-2)}
.byline .dot{display:inline-block;margin:0 10px;color:var(--dim)}
```

## Section Divider (diamond ornament)
```css
hr.sep{border:none;margin:64px auto;width:80px;text-align:center;color:var(--gold);overflow:visible}
hr.sep::after{content:"◆ ◆ ◆";display:block;letter-spacing:1em;font-size:9px;color:var(--gold)}
```

## Body Type (serif w/ drop cap)
```css
.col p,.col-wide p{font-family:'Newsreader',serif;font-size:19px;line-height:1.65;color:var(--ink);margin-bottom:24px}
.col p.dropcap::first-letter,.col-wide p.dropcap::first-letter{font-family:'Newsreader',serif;font-weight:700;float:left;font-size:74px;line-height:.85;padding:6px 12px 0 0;color:var(--gold)}
```

## Section Heading (Roman numeral + h2 + sub-label)
```css
.section-head{margin:80px auto 32px;text-align:center;max-width:720px}
.section-head .num{font-family:'Newsreader',serif;font-style:italic;font-weight:400;font-size:14px;letter-spacing:.05em;color:var(--gold);margin-bottom:8px}
.section-head h2{font-family:'Newsreader',serif;font-size:38px;font-weight:700;letter-spacing:-.015em;line-height:1.1;color:var(--ink)}
.section-head .sub{margin-top:14px;font-size:14px;letter-spacing:.16em;text-transform:uppercase;color:var(--muted);font-weight:600}

h3.sub-h{font-family:'Newsreader',serif;font-weight:700;font-size:24px;color:var(--ink);margin:40px 0 14px;letter-spacing:-.005em}
h4.label{font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--gold);font-weight:700;margin:32px 0 12px}
```
Markup: `<div class="section-head"><div class="num serif">— I —</div><h2>…</h2><div class="sub">…</div></div>`

## Pull Quote (hanging gold open-quote glyph)
```css
blockquote.pull{font-family:'Newsreader',serif;font-style:italic;font-weight:500;font-size:30px;line-height:1.3;color:var(--quote);text-align:center;margin:48px auto;max-width:24ch;padding:24px 0;border-top:1px solid var(--hair-2);border-bottom:1px solid var(--hair-2);position:relative}
blockquote.pull::before{content:"\201C";font-family:'Newsreader',serif;font-size:80px;line-height:0;font-style:normal;color:var(--gold);position:absolute;top:24px;left:50%;transform:translate(-50%,-32px);background:var(--bg);padding:0 14px}
blockquote.pull cite{display:block;font-style:normal;font-family:'Inter',sans-serif;font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--muted);margin-top:18px;font-weight:600}
```

## Quote Strip (4-up indices)
```css
.quotes{display:grid;grid-template-columns:repeat(4,1fr);border-top:1px solid var(--rule);border-bottom:1px solid var(--rule);margin:32px 0}
.quotes .q{padding:24px 20px;border-right:1px solid var(--hair)}
.quotes .q:last-child{border-right:none}
.quotes .q .nm{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);font-weight:600}
.quotes .q .px{font-family:'Newsreader',serif;font-weight:700;font-size:34px;line-height:1;color:var(--ink);margin-top:10px;letter-spacing:-.01em}
.quotes .q .ch{margin-top:8px;font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:500}
.quotes .q .nt{margin-top:12px;font-size:13px;color:var(--ink-3);line-height:1.4;font-family:'Newsreader',serif;font-style:italic}
.up{color:var(--up)} .down{color:var(--down)} .warn{color:var(--warn)} .gold{color:var(--gold)}
```

## Editorial Tables (gold all-caps headers, italic Roman row counters)
```css
table.editorial{width:100%;border-collapse:collapse;font-size:14px;border-top:1px solid var(--rule);border-bottom:1px solid var(--rule);margin:24px 0;background:transparent}
table.editorial th{text-align:left;padding:12px 14px 10px;font-size:10.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);font-weight:700;border-bottom:1px solid var(--rule)}
table.editorial td{padding:14px;border-bottom:1px solid var(--hair);color:var(--ink-2);vertical-align:top}
table.editorial tr:last-child td{border-bottom:none}
table.editorial tr:nth-child(even) td{background:rgba(255,255,255,0.012)}
table.editorial .num{text-align:right;font-family:'JetBrains Mono',monospace;font-variant-numeric:tabular-nums;color:var(--ink)}
table.editorial .rk{width:36px;color:var(--muted);font-family:'Newsreader',serif;font-style:italic;font-size:14px}
table.editorial .tk{color:var(--gold);font-family:'JetBrains Mono',monospace;font-size:12.5px}
table.editorial .nm{color:var(--ink);font-weight:500}
```
Use Roman lowercase (i, ii, iii…) for `.rk`.

## Numbered Topic List (italic Roman gold numbers)
```css
.topics{counter-reset:t;border-top:1px solid var(--rule);margin-top:8px}
.topic{display:grid;grid-template-columns:60px 1fr;gap:24px;padding:24px 4px;border-bottom:1px solid var(--hair);counter-increment:t}
.topic::before{content:counter(t,decimal-leading-zero);font-family:'Newsreader',serif;font-style:italic;font-size:32px;color:var(--gold);font-weight:400;line-height:1;padding-top:4px}
.topic h3{font-family:'Newsreader',serif;font-size:22px;font-weight:700;line-height:1.2;color:var(--ink);margin-bottom:8px}
.topic p{font-family:'Newsreader',serif;font-size:16px;line-height:1.55;color:var(--ink-3);margin:0}
```

## Cards Grid (panel cards with gold tag)
```css
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:24px}
.card{background:var(--panel);border:1px solid var(--hair-2);padding:24px 26px}
.card h3{font-family:'Newsreader',serif;font-weight:700;font-size:20px;color:var(--ink);margin-bottom:8px}
.card .tag{display:inline-block;font-size:10px;letter-spacing:.2em;text-transform:uppercase;padding:3px 8px;margin-bottom:14px;font-weight:700;color:var(--gold);border:1px solid var(--gold)}
.card.warn .tag{color:var(--warn);border-color:var(--warn)}
.card.up .tag{color:var(--up);border-color:var(--up)}
.card p{font-family:'Newsreader',serif;font-size:15.5px;line-height:1.55;color:var(--ink-2);margin:0}
.card .names{display:block;margin-top:14px;font-family:'JetBrains Mono',monospace;font-size:12px;color:var(--gold);letter-spacing:.04em}
```

## Sector List (Roman counters, italic names)
```css
.sectors{border-top:1px solid var(--rule);margin-top:8px}
.sectors .row{display:grid;grid-template-columns:40px 1.2fr 90px 2fr;gap:20px;padding:14px 6px;border-bottom:1px solid var(--hair);align-items:baseline}
.sectors .r{font-family:'Newsreader',serif;font-style:italic;color:var(--muted);font-size:14px}
.sectors .nm{font-family:'Newsreader',serif;font-size:18px;font-weight:600;color:var(--ink)}
.sectors .pf{font-family:'JetBrains Mono',monospace;text-align:right;font-size:13px;font-weight:600}
.sectors .dr{color:var(--ink-3);font-size:14px;font-family:'Newsreader',serif}
```

## Allocation Bars (gold/coral/grey)
```css
.alloc{display:grid;gap:10px;margin-top:8px}
.alloc .row{display:grid;grid-template-columns:240px 1fr 56px;gap:18px;align-items:center;font-family:'Inter',sans-serif;font-size:14px;color:var(--ink-2)}
.alloc .bar{height:8px;background:var(--hair);position:relative}
.alloc .bar > span{position:absolute;left:0;top:0;bottom:0;background:var(--gold)}
.alloc .row.core .bar > span{background:var(--coral)}
.alloc .row.def .bar > span{background:var(--ink-3)}
.alloc .pct{font-family:'JetBrains Mono',monospace;text-align:right;color:var(--ink);font-weight:600}
```

## Calendar
```css
.cal{border-top:1px solid var(--rule);border-bottom:1px solid var(--rule);margin-top:8px}
.cal .row{display:grid;grid-template-columns:140px 1fr 100px;gap:18px;padding:16px 6px;border-bottom:1px solid var(--hair);align-items:baseline}
.cal .row:last-child{border-bottom:none}
.cal .dt{font-family:'JetBrains Mono',monospace;font-size:12.5px;color:var(--ink);font-weight:600}
.cal .ev{font-family:'Newsreader',serif;font-size:17px;color:var(--ink-2)}
.cal .imp{color:var(--gold);text-align:right;letter-spacing:.05em;font-size:13px}
```

## Footer (italic gold "F I N I S")
```css
footer{margin-top:96px;border-top:1px solid var(--hair);padding:36px 32px 0;max-width:1160px;margin-left:auto;margin-right:auto}
footer .end{text-align:center;font-family:'Newsreader',serif;font-style:italic;color:var(--gold);letter-spacing:.4em;font-size:12px;margin-bottom:24px}
footer .disclaimer{font-size:12.5px;color:var(--muted);line-height:1.65;max-width:80ch;margin:0 auto;text-align:center;font-family:'Newsreader',serif;font-style:italic}
footer .colophon{text-align:center;font-size:10.5px;letter-spacing:.22em;text-transform:uppercase;color:var(--dim);font-weight:600;margin-top:32px}
```

## Markdown → HTML Mapping
- `# Title` → `.kicker` + `h1.headline` (one phrase wrapped in `<em>` for italic gold) + `.deck` + `.byline`
- `## Heading N` → `<section>` with `.section-head` (Roman numeral `— I —`, then `<h2>`, then `.sub`)
- First paragraph after a section heading → `<p class="dropcap serif">…</p>`
- `### Subheading` → `h3.sub-h` (serif italic) or `h4.label` (gold all-caps)
- Tables → `<table class="editorial">`; Roman lowercase row counters in `.rk`
- Blockquotes → `<blockquote class="pull serif">…<cite>—…</cite></blockquote>`
- Note/warn boxes → `.card` with `.tag` (default gold), `.card.warn` for cautions, `.card.up` for positive
- Numbered topic lists → `.topics`/`.topic`
- Code blocks → minimal `<pre><code>` style. NO Chart.js, NO Mermaid, NO animation
- Section ornament divider → `<hr class="sep">`
- Wrap prose in `.col` (720px), data sections in `.col-wide` (980px)

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,300;0,6..72,400;0,6..72,500;0,6..72,600;0,6..72,700;0,6..72,800;1,6..72,400;1,6..72,500&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <header class="masthead"><div class="inner">…</div></header>
  <article class="article">
    <div class="col"><div class="kicker">…</div><h1 class="headline">…</h1><p class="deck serif">…</p><div class="byline">…</div></div>
    <hr class="sep">
    <div class="col"><p class="dropcap serif">…</p></div>
    <section><div class="section-head">…</div><div class="col">…</div></section>
    …
  </article>
  <footer><div class="end serif">F I N I S</div><p class="disclaimer">…</p><div class="colophon">…</div></footer>
</body></html>
```
