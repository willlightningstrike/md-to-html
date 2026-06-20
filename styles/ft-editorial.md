---
name: ft-editorial
description: Financial Times salmon-paper editorial — Spectral serif headlines + Source Sans body + sans tabular figures, oxford blue / claret accents, chart-forward with FT chart furniture, Lex column.
---

# FT Editorial

Signature FT salmon paper (`#fff1e5`) with warm card tints. Oxford blue (`#0f5499`) for headline accents and positive series; claret (`#990f3d`) for kickers and negative series; teal as a third chart color. Type split is the key differentiator: Spectral (low-contrast transitional serif) for headlines/standfirsts, but a **restrained sans body** (Source Sans 3) for all running text. Tables use sans tabular figures, **not mono**. Chart-forward — inline SVG charts with proper FT chart furniture (ink tab, bold sans title, grey subtitle, `Source ·` line). Lower density than WSJ; more whitespace.

## Palette
```css
:root{
  --paper:#fff1e5;          /* FT salmon */
  --paper-2:#f8e7d6;        /* card / chart panel */
  --paper-edge:#efe1d0;
  --ink:#33302e;            /* FT black */
  --ink-soft:#57514b;
  --muted:#8a8079;
  --hair:#d8c6b3;
  --hair-soft:#e7d9c8;
  --oxford:#0f5499;         /* FT blue */
  --claret:#990f3d;         /* FT claret */
  --teal:#0d7680;           /* third chart color */
  --jade:#1a7a40;           /* up ticks */
  --neg:#990f3d;            /* down = claret */
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Spectral:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;1,300;1,400;1,500;1,600&family=Source+Sans+3:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
```
```css
body{background:var(--paper);color:var(--ink);font-family:'Source Sans 3',system-ui,sans-serif;font-size:15px;line-height:1.62;font-feature-settings:"tnum" 0}
.sheet{max-width:1160px;margin:0 auto;padding:22px 44px 72px}
.serif{font-family:'Spectral',Georgia,serif}
.num{font-variant-numeric:tabular-nums}
.up{color:var(--jade)} .dn{color:var(--neg)}
.kicker{font-family:'Source Sans 3',sans-serif;text-transform:uppercase;letter-spacing:.14em;font-weight:700;font-size:11.5px;color:var(--claret)}
```
NOTE: tables use sans tabular figures, not monospace.

## Folio + Nameplate
```css
.folio{display:flex;justify-content:space-between;align-items:center;font-size:11.5px;letter-spacing:.1em;text-transform:uppercase;color:var(--ink-soft);font-weight:600;padding-bottom:10px}
.folio .wordmark{font-family:'Spectral',serif;font-weight:700;font-size:15px;letter-spacing:.02em;text-transform:none;color:var(--ink)}

.nameplate{border-top:2px solid var(--ink);border-bottom:1px solid var(--ink);padding:20px 0 16px;text-align:center}
.nameplate h1{font-family:'Spectral',serif;font-weight:800;font-size:clamp(46px,6.4vw,84px);line-height:.98;letter-spacing:-.018em;color:var(--ink)}
.nameplate .tagline{margin-top:10px;font-size:11.5px;letter-spacing:.26em;text-transform:uppercase;color:var(--ink-soft);font-weight:600}
.nameplate .tagline .dot{color:var(--claret);padding:0 8px}

.secnav{display:flex;justify-content:center;gap:26px;flex-wrap:wrap;padding:10px 0;border-bottom:1px solid var(--ink);font-size:12px;letter-spacing:.12em;text-transform:uppercase;font-weight:600;color:var(--ink-soft)}
.secnav span.on{color:var(--claret)}

.dateline{display:flex;justify-content:space-between;align-items:center;padding:9px 0;border-bottom:1px solid var(--hair);font-size:12px;color:var(--ink-soft);font-weight:600;letter-spacing:.04em}
```

## Lead Story (headline w/ blue italic + sans body cols + chart aside)
```css
.lead{padding-top:26px}
.lead-grid{display:grid;grid-template-columns:1.15fr 1fr;gap:40px;align-items:start}
.lead h2{font-family:'Spectral',serif;font-weight:700;font-size:clamp(34px,4.2vw,54px);line-height:1.04;letter-spacing:-.012em;color:var(--ink);margin:10px 0 16px}
.lead h2 em{color:var(--oxford);font-style:italic;font-weight:700}
.standfirst{font-family:'Spectral',serif;font-weight:400;font-size:20px;line-height:1.45;color:var(--ink-soft);border-bottom:1px solid var(--hair);padding-bottom:18px;margin-bottom:16px}
.byline{font-size:12.5px;color:var(--ink-soft);font-weight:600;letter-spacing:.02em;text-transform:uppercase}
.byline b{color:var(--ink)}

.prose{font-size:15.5px;line-height:1.68;color:var(--ink)}
.prose.cols{columns:2;column-gap:36px}
.prose p{margin-bottom:12px}
.prose .lede::first-letter{font-family:'Spectral',serif;font-weight:700;font-size:58px;line-height:.8;float:left;padding:6px 10px 0 0;color:var(--claret)}
.prose .xhead{font-family:'Source Sans 3',sans-serif;font-weight:700;font-size:13px;letter-spacing:.06em;text-transform:uppercase;color:var(--ink);margin:16px 0 6px;break-after:avoid}
.pullquote{break-inside:avoid;border-top:2px solid var(--claret);padding-top:12px;margin:18px 0}
.pullquote blockquote{font-family:'Spectral',serif;font-style:italic;font-weight:500;font-size:22px;line-height:1.3;color:var(--ink)}
.pullquote cite{display:block;margin-top:10px;font-style:normal;font-size:11.5px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);font-weight:600}
```

## FT Chart Furniture (every chart wrapped in `.ftchart`)
```css
.ftchart{background:var(--paper-2);border:1px solid var(--hair);padding:18px 20px 16px}
.ftchart .tab{width:36px;height:4px;background:var(--ink);margin-bottom:10px}
.ftchart h4{font-family:'Source Sans 3',sans-serif;font-weight:700;font-size:17px;line-height:1.18;color:var(--ink);margin-bottom:3px}
.ftchart .sub{font-size:13px;color:var(--ink-soft);margin-bottom:14px;line-height:1.35}
.ftchart svg{display:block;width:100%;height:auto}
.ftchart .src{margin-top:12px;padding-top:9px;border-top:1px solid var(--hair);font-size:11px;color:var(--muted)}
.chart-legend{display:flex;gap:18px;flex-wrap:wrap;font-size:12px;color:var(--ink-soft);font-weight:600;margin-bottom:12px}
.chart-legend i{display:inline-block;width:11px;height:11px;border-radius:2px;margin-right:6px;vertical-align:-1px}
text{font-family:'Source Sans 3',sans-serif}
.ax{fill:var(--muted);font-size:11px}
.axlab{fill:var(--ink);font-size:11.5px;font-weight:600}
```
Always include the ink tab + bold title + grey subtitle + `Source ·` line. Use oxford for positive series, claret for negative. Hand-write inline SVG (line, area, diverging bar, small multiples, stacked bar). **Always set `fill="none"` on stroked paths** — SVG default fill is black and will leak through open curves.

## Section Heads
```css
.sec{margin-top:52px}
.sec-head{display:flex;justify-content:space-between;align-items:baseline;border-bottom:2px solid var(--ink);padding-bottom:8px;margin-bottom:22px}
.sec-head h3{font-family:'Spectral',serif;font-weight:700;font-size:28px;color:var(--ink);letter-spacing:-.01em}
.sec-head .meta{font-size:11.5px;letter-spacing:.16em;text-transform:uppercase;color:var(--muted);font-weight:600}
.sec-head .meta b{color:var(--claret)}
```

## Tables (sans tabular figures)
```css
table.ft{width:100%;border-collapse:collapse;font-size:14px}
table.ft thead th{text-align:left;font-size:11px;letter-spacing:.1em;text-transform:uppercase;font-weight:700;color:var(--ink);padding:8px 12px;border-bottom:1.5px solid var(--ink)}
table.ft thead th.right{text-align:right}
table.ft tbody td{padding:9px 12px;border-bottom:1px solid var(--hair);color:var(--ink)}
table.ft tbody td.lab{font-weight:600}
table.ft tbody td.right{text-align:right;font-variant-numeric:tabular-nums}
table.ft tbody tr:last-child td{border-bottom:1.5px solid var(--ink)}
.tick{color:var(--oxford);font-weight:700;font-size:12.5px;font-variant-numeric:tabular-nums}
```

## Lex Column (signature)
```css
.lex{background:var(--paper-2);border-top:3px solid var(--claret);border-bottom:1px solid var(--hair);padding:22px 26px;margin-top:36px}
.lex .lex-mark{font-family:'Spectral',serif;font-weight:800;font-style:italic;font-size:26px;color:var(--claret);display:inline-block;margin-right:12px;vertical-align:-2px}
.lex h3{font-family:'Spectral',serif;font-weight:700;font-size:26px;line-height:1.1;color:var(--ink);display:inline}
.lex .lex-body{columns:2;column-gap:32px;margin-top:16px;font-size:14.5px;line-height:1.62}
.lex .lex-body p{margin-bottom:10px}
.lex .lex-body p:last-child{font-family:'Spectral',serif;font-style:italic;font-weight:500;color:var(--claret);font-size:16px}
```
Last paragraph is trademark Lex punchy closing line (italic claret).

## Outlook Views (3-up)
```css
.views{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.view{border-top:2px solid var(--ink);padding-top:12px}
.view .rank{font-size:11px;letter-spacing:.14em;text-transform:uppercase;font-weight:700;color:var(--claret);margin-bottom:6px}
.view h4{font-family:'Spectral',serif;font-weight:700;font-size:20px;line-height:1.12;color:var(--ink);margin-bottom:8px}
.view .stars{color:var(--oxford);font-size:14px;letter-spacing:2px;margin-bottom:8px}
.view .stars .off{color:var(--hair)}
.view p{font-size:13.5px;line-height:1.55;color:var(--ink-soft)}
.view .names{margin-top:10px;padding-top:8px;border-top:1px solid var(--hair);font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);font-weight:600}
.view .names b{color:var(--oxford);font-variant-numeric:tabular-nums;letter-spacing:0;text-transform:none;font-weight:700}
.view.caution{border-top-color:var(--claret)}
.view.caution .stars{color:var(--claret)}
```

## Risks
```css
.risks{display:grid;grid-template-columns:1fr 1fr;gap:0 36px}
.risk{display:grid;grid-template-columns:30px 1fr 78px;gap:12px;padding:12px 0;border-bottom:1px solid var(--hair);align-items:baseline}
.risk .n{font-family:'Spectral',serif;font-weight:700;font-size:20px;color:var(--claret)}
.risk .t{font-weight:700;font-size:14.5px;color:var(--ink)}
.risk .d{font-size:12.5px;color:var(--ink-soft);line-height:1.45;margin-top:2px}
.risk .l{font-size:11px;letter-spacing:.12em;text-transform:uppercase;font-weight:700;text-align:right}
.risk .l.h{color:var(--claret)} .risk .l.m{color:var(--ink)}
```

## Week-Ahead Calendar (5-up)
```css
.cal{display:grid;grid-template-columns:repeat(5,1fr);border-top:2px solid var(--ink)}
.cal .c{padding:16px 14px;border-right:1px solid var(--hair)}
.cal .c:last-child{border-right:none}
.cal .d{font-size:11.5px;letter-spacing:.1em;text-transform:uppercase;font-weight:700;color:var(--claret);margin-bottom:8px}
.cal .e{font-family:'Spectral',serif;font-weight:700;font-size:16px;line-height:1.15;margin-bottom:6px}
.cal .nt{font-size:12.5px;color:var(--ink-soft);line-height:1.45}
.cal .imp{margin-top:8px;color:var(--oxford);letter-spacing:1px}
```

## Footer
```css
.foot{margin-top:56px;border-top:2px solid var(--ink);padding-top:16px;display:flex;justify-content:space-between;align-items:center;font-size:11.5px;letter-spacing:.12em;text-transform:uppercase;color:var(--ink-soft);font-weight:600}
.disclaimer{margin-top:16px;font-family:'Spectral',serif;font-style:italic;font-size:12px;color:var(--muted);line-height:1.5}
```

## Markdown → HTML Mapping
- `# Title` → `.folio` + `.nameplate` (Spectral 800 h1 + "Without fear and without favour" tagline) + `.secnav` (`Markets · Companies · Lex · Opinion · The Big Read · Data`) + `.dateline`
- Lead → `.lead` with `.lead-grid`: left = kicker + h2 (one phrase in `<em>` for italic oxford-blue) + `.standfirst` + byline + `.prose.cols` body w/ `.lede` first letter and `.xhead` subheads; right = `.ftchart` hero chart
- `## Heading N` → `<section class="sec"><div class="sec-head"><h3>…</h3><div class="meta">…<b>…</b></div></div>…</section>`
- Major chart → wrap in `.ftchart` (ink tab + h4 title + grey sub + inline SVG + `Source ·`). FT chart types: hero line+area, diverging horizontal bar, small-multiples line pair, stacked allocation bar.
- Tables → `<table class="ft">` with sans tabular figures (no mono); `.tick` for ticker spans
- "Lex"-style commentary → `<div class="lex"><span class="lex-mark">Lex.</span><h3>…</h3><div class="lex-body">…</div></div>` (last `<p>` is italic claret punchy line)
- Outlook picks → `.views` (3-up `.view` w/ `.rank`, italic Spectral `<h4>`, oxford `.stars`, `.names` w/ `<b>` ticker list); `.view.caution` for reduces
- Risks → 2-col `.risks`/`.risk` with Spectral numeral + severity `.l.h`/`.l.m`
- Week-ahead → 5-up `.cal`
- Footer → `.foot` + italic `.disclaimer`
- Use oxford blue for gainers, claret for decliners, teal as third color, jade for tiny up-ticks

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Spectral:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;1,300;1,400;1,500;1,600&family=Source+Sans+3:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="sheet">
    <div class="folio">…</div>
    <div class="nameplate">…</div>
    <div class="secnav">…</div>
    <div class="dateline">…</div>
    <article class="lead"><div class="kicker">…</div><div class="lead-grid">…<div class="ftchart">…</div></div></article>
    <section class="sec"><div class="sec-head">…</div><table class="ft">…</table></section>
    <section class="sec"><div class="sec-head">…</div><div class="ftchart">…</div></section>
    <div class="lex">…</div>
    <section class="sec"><div class="views">…</div></section>
    <section class="sec"><div class="ftchart">…stacked allocation bar…</div></section>
    <section class="sec"><div class="risks">…</div></section>
    <section class="sec"><div class="cal">…</div></section>
    <footer class="foot">…</footer>
    <p class="disclaimer">…</p>
  </div>
</body></html>
```
