---
name: modern-fintech
description: Contemporary product-dashboard — flat near-black, sharp 90° corners, hairline borders, electric-blue accent, Geist sans body + Geist Mono only on numerics, status dots, chips, sparklines, conviction badges.
---

# Modern Fintech (Product Dashboard)

Flat near-black surfaces (`#08090b`/`#0c0e12`), off-white text (`#e6e6ea`, **not** pure white), hairline borders (`#1c1f27`), sharp 90° corners on every component (chips, buttons, cards: `border-radius: 0`). Single electric-blue accent (`#3b82f6`); cyan in reserve; saturated up/down green/red; warning amber. Type discipline: **Geist sans for body, headings, labels; Geist Mono ONLY on numerics, tickers, IDs, timestamps and code-like furniture.** Tabular-nums on every number. Reads like a live product dashboard — top app bar, breadcrumb header, sparkline metric grid, status dots in tables, conviction badges, dashed-grid SVG bar charts, timeline cards.

## Palette
```css
:root{
  --bg:#08090b; --bg-1:#0c0e12; --bg-2:#11141a; --bg-3:#181b22; --bg-hover:#1c2029;
  --line:#1c1f27; --line-2:#262a34; --line-3:#303542;
  --text:#e6e6ea; --text-2:#b9bcc4; --text-3:#7d8089; --text-4:#555861;
  --accent:#3b82f6;          /* electric blue */
  --accent-2:#60a5fa;
  --accent-3:#22d3ee;        /* cyan highlight */
  --accent-dim:#1e3a8a;
  --up:#22c55e; --up-dim:#14532d;
  --dn:#ef4444; --dn-dim:#7f1d1d;
  --warn:#f59e0b; --warn-dim:#78350f;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700;800&family=Geist+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
```
```css
body{background:var(--bg);color:var(--text);font-family:'Geist','Inter',system-ui,sans-serif;font-size:14px;line-height:1.55;font-feature-settings:"ss01" 1}
.mono{font-family:'Geist Mono','JetBrains Mono',ui-monospace,monospace;font-feature-settings:"tnum" 1,"zero" 1}
.num{font-variant-numeric:tabular-nums}
.up{color:var(--up)} .dn{color:var(--dn)} .muted{color:var(--text-3)} .subtle{color:var(--text-4)} .accent{color:var(--accent)}
.lbl{font-size:10.5px;letter-spacing:.12em;text-transform:uppercase;color:var(--text-3);font-weight:500}
```

## Primitives — Chip, Dot, Kbd
```css
.chip{display:inline-flex;align-items:center;gap:4px;padding:3px 8px;font-size:11.5px;font-family:'Geist Mono',monospace;background:var(--bg-2);color:var(--text-2);border:1px solid var(--line-2);line-height:1;font-weight:500;font-feature-settings:"tnum" 1}
.chip.up{background:rgba(34,197,94,.10);color:var(--up);border-color:rgba(34,197,94,.25)}
.chip.dn{background:rgba(239,68,68,.10);color:var(--dn);border-color:rgba(239,68,68,.28)}
.chip.brand{background:rgba(59,130,246,.10);color:var(--accent-2);border-color:rgba(59,130,246,.32)}
.chip.warn{background:rgba(245,158,11,.10);color:var(--warn);border-color:rgba(245,158,11,.28)}
.chip.flat{background:var(--bg-2);color:var(--text-3)}

.dot{display:inline-block;width:6px;height:6px;background:var(--up);margin-right:6px;vertical-align:1px}
.dot.warn{background:var(--warn)} .dot.brand{background:var(--accent)} .dot.dn{background:var(--dn)}

.kbd{display:inline-flex;align-items:center;gap:4px;padding:2px 6px;font-family:'Geist Mono',monospace;font-size:11px;background:var(--bg-2);color:var(--text-2);border:1px solid var(--line-2);line-height:1.2}
```

## Top App Bar (sticky-ish)
```css
.topbar{background:var(--bg);border-bottom:1px solid var(--line);padding:10px 24px;display:flex;align-items:center;gap:18px;font-size:12.5px}
.brand{display:flex;align-items:center;gap:8px;font-family:'Geist Mono',monospace;font-weight:600;color:var(--text)}
.brand-mark{width:18px;height:18px;background:var(--accent);position:relative}
.brand-mark::after{content:"";position:absolute;left:4px;top:4px;right:4px;bottom:4px;background:var(--bg)}
.brand .slash{color:var(--text-3);margin:0 2px}
.topbar .sep{width:1px;height:18px;background:var(--line);margin:0 4px}
.topbar .ts{color:var(--text-3);font-family:'Geist Mono',monospace}
.topbar .spacer{flex:1}
.topbar .live{color:var(--text-2);font-size:12.5px}
```
Markup: `meridian/markets` wordmark + version chip + live status dot + ISO timestamp + `⌘ K` search kbd hint.

## Page Shell + Breadcrumb + Header
```css
.page{max-width:1320px;margin:0 auto;padding:32px 24px 80px}
.crumb{display:flex;gap:8px;align-items:center;font-family:'Geist Mono',monospace;font-size:12px;color:var(--text-3);margin-bottom:16px}
.crumb .sl{color:var(--text-4)}
.crumb a{color:var(--text-3);text-decoration:none}
.crumb .here{color:var(--text)}
.ph{display:flex;align-items:flex-end;justify-content:space-between;gap:24px;padding-bottom:22px;border-bottom:1px solid var(--line)}
.ph h1{font-family:'Geist',sans-serif;font-weight:600;font-size:30px;line-height:1.1;letter-spacing:-.018em;color:var(--text);margin-bottom:8px}
.ph .sub{display:flex;gap:14px;align-items:center;font-size:13px;color:var(--text-3)}
.ph .sub .live-tag{color:var(--up);font-family:'Geist Mono',monospace;font-size:12px}
.ph .actions{display:flex;gap:10px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:8px 14px;font-size:13px;font-weight:500;background:var(--bg-2);color:var(--text);border:1px solid var(--line-2);cursor:pointer;line-height:1;font-family:'Geist',sans-serif}
.btn.primary{background:var(--accent);color:#fff;border-color:var(--accent);font-weight:600}
.btn .kbd{background:rgba(255,255,255,.06);border-color:transparent;color:var(--text-2)}
.btn.primary .kbd{background:rgba(255,255,255,.18);color:#fff}
```

## Hero Metric Grid (6-up cards w/ sparklines)
```css
.metrics{display:grid;grid-template-columns:repeat(6,1fr);gap:1px;background:var(--line);border:1px solid var(--line);margin-top:28px}
.metric{background:var(--bg-1);padding:18px 18px 16px;display:flex;flex-direction:column;gap:8px}
.metric .head{display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
.metric .head .lbl{font-size:10px}
.metric .val{font-family:'Geist Mono',monospace;font-weight:600;font-size:28px;line-height:1;color:var(--text);margin-top:2px;letter-spacing:-.01em}
.metric .spark{width:100%;height:32px}
.metric .note{font-size:11.5px;color:var(--text-3)}
```
Each metric has: small `.lbl` + delta `.chip` + big mono `.val` + inline SVG sparkline ending in a brand-blue (or red, if down) `<circle>` dot. For Michigan-style "going down" series, use red stroke + red end-dot. For static rates, use dashed grey line.

## Section Heads
```css
section{margin-top:44px}
.sec-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;padding-bottom:10px;margin-bottom:16px;border-bottom:1px solid var(--line)}
.sec-head h2{font-family:'Geist',sans-serif;font-weight:600;font-size:18px;letter-spacing:-.008em}
.sec-head h2 .h-mark{display:inline-block;width:12px;height:12px;background:var(--accent);margin-right:10px;vertical-align:-1px}
.sec-head .ctx{font-family:'Geist Mono',monospace;font-size:12px;color:var(--text-3)}
.sec-head .ctx b{color:var(--text-2);font-weight:600}
```

## Data Tables (status dots + chips in cells)
```css
.tbl-wrap{border:1px solid var(--line);background:var(--bg-1)}
table.dt{width:100%;border-collapse:collapse;font-size:13.5px}
table.dt thead th{text-align:left;padding:11px 14px;font-size:10.5px;letter-spacing:.12em;text-transform:uppercase;font-weight:500;color:var(--text-3);background:var(--bg);border-bottom:1px solid var(--line)}
table.dt thead th.right{text-align:right}
table.dt tbody td{padding:11px 14px;border-bottom:1px solid var(--line);color:var(--text);vertical-align:top}
table.dt tbody tr:last-child td{border-bottom:none}
table.dt tbody tr:hover td{background:var(--bg-2)}
table.dt td.right{text-align:right;font-family:'Geist Mono',monospace;font-variant-numeric:tabular-nums;font-feature-settings:"tnum" 1;color:var(--text)}
table.dt td.lab{font-weight:500}
table.dt td.muted{color:var(--text-3)}
.tick{font-family:'Geist Mono',monospace;font-size:12px;color:var(--accent-2);font-weight:500}
```
Every data row: leading `<span class="dot">` (green/warn/dn) + rightmost cell is a `.chip` (`record`, `breadth+`, `range-bound`, `stress`, `geo-driven`, etc.) — chips replace prose summary.

## Themes Grid (2-up w/ mono "01" indices in electric-blue)
```css
.themes{display:grid;grid-template-columns:repeat(2,1fr);gap:1px;background:var(--line);border:1px solid var(--line)}
.theme{background:var(--bg-1);padding:18px 20px;display:grid;grid-template-columns:48px 1fr;gap:14px}
.theme .n{font-family:'Geist Mono',monospace;color:var(--accent);font-size:13px;font-weight:600;letter-spacing:.04em}
.theme h4{font-family:'Geist',sans-serif;font-weight:600;font-size:14.5px;color:var(--text);margin-bottom:4px}
.theme p{font-size:13px;color:var(--text-2);line-height:1.55}
.theme .tags{margin-top:8px;display:flex;gap:6px;flex-wrap:wrap}
```

## Chart Card (FT-like furniture, but dark)
```css
.ftchart{background:var(--bg-1);border:1px solid var(--line);padding:20px 22px 16px}
.ftchart .ch-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:14px}
.ftchart .ch-head .t{font-weight:600;font-size:14px}
.ftchart .ch-head .leg{display:flex;gap:14px;font-size:11.5px;color:var(--text-3)}
.ftchart .ch-head .leg i{display:inline-block;width:10px;height:10px;margin-right:6px;vertical-align:-1px}
.ftchart svg{display:block;width:100%;height:auto}
.ftchart .src{margin-top:12px;padding-top:10px;border-top:1px solid var(--line);font-family:'Geist Mono',monospace;font-size:11px;color:var(--text-4)}
```
Diverging horizontal bars: thin 14px bars, dashed grid lines, Geist Mono value labels, electric-blue gainers vs red decliners. Comment lines like `// source: …` in the `.src` line.

## Disconnect Panels (two stat cards with thick top borders)
```css
.disc{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.disc-card{background:var(--bg-1);border:1px solid var(--line);border-top:2px solid var(--up);padding:22px 24px;position:relative}
.disc-card.dn{border-top-color:var(--dn)}
.disc-card .head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:18px}
.disc-card .nm{font-weight:600;color:var(--text);font-size:14px}
.disc-card .big{font-family:'Geist Mono',monospace;font-weight:600;font-size:56px;line-height:1;letter-spacing:-.02em;color:var(--up)}
.disc-card.dn .big{color:var(--dn)}
.disc-card .cap{font-size:12px;color:var(--text-3);margin-top:6px}
.disc-card ul{list-style:none;margin-top:18px;border-top:1px solid var(--line);padding-top:14px}
.disc-card li{display:flex;justify-content:space-between;align-items:baseline;padding:6px 0;font-size:13px;color:var(--text-2);border-bottom:1px solid var(--line)}
.disc-card li:last-child{border-bottom:none}
.disc-card li b{font-family:'Geist Mono',monospace;color:var(--text);font-weight:500}
```

## Outlook Cards (conviction badge + meter + names chip cluster)
```css
.outlook{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.card{background:var(--bg-1);border:1px solid var(--line);padding:18px 20px 20px;display:flex;flex-direction:column}
.card .top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:8px}
.card .conv{font-family:'Geist Mono',monospace;font-size:11px;font-weight:600;padding:3px 8px;background:var(--accent);color:#fff;letter-spacing:.04em}
.card .conv.hold{background:var(--bg-3);color:var(--text-2);border:1px solid var(--line-2)}
.card .conv.reduce{background:var(--dn-dim);color:var(--dn);border:1px solid rgba(239,68,68,.32)}
.card h3{font-family:'Geist',sans-serif;font-weight:600;font-size:16px;margin-bottom:4px}
.card .sl{font-size:12px;color:var(--text-3);margin-bottom:14px}
.card .meter{height:4px;background:var(--bg-2);margin-bottom:14px}
.card .meter .fill{height:100%;background:var(--accent)}
.card .meter .fill.dn{background:var(--dn)}
.card p{font-size:13px;line-height:1.55;color:var(--text-2);margin-bottom:12px}
.card .names{margin-top:auto;padding-top:12px;border-top:1px solid var(--line);display:flex;flex-wrap:wrap;gap:6px}
```
Conviction badges: `BUY` (filled electric-blue), `HOLD` (outlined neutral), `REDUCE` (red-tinted). Meter widths: 5/5 → 100%, 4/5 → 80%, …

## Risk Alerts (left bar + R01 id + chip severity)
```css
.risks{display:flex;flex-direction:column;gap:1px;background:var(--line);border:1px solid var(--line)}
.risk{background:var(--bg-1);padding:14px 18px;display:grid;grid-template-columns:4px 80px 1fr 100px;gap:14px;align-items:baseline}
.risk .bar{height:100%;background:var(--warn);min-height:28px}
.risk.h .bar{background:var(--dn)} .risk.m .bar{background:var(--warn)}
.risk .id{font-family:'Geist Mono',monospace;font-size:12px;color:var(--text-3);font-weight:500}
.risk .t{font-weight:600;font-size:14px;color:var(--text)}
.risk .d{font-size:13px;color:var(--text-3);margin-top:2px}
.risk .sev{text-align:right}
```
Severity: `<span class="chip warn">moderate</span>` / `<span class="chip dn">high</span>`.

## Allocation (stacked horizontal bar + 4-col legend)
```css
.alloc-wrap{background:var(--bg-1);border:1px solid var(--line);padding:22px 24px}
.stack{display:flex;height:36px;background:var(--bg-2);border:1px solid var(--line);margin:12px 0 18px}
.seg{display:flex;align-items:center;justify-content:center;color:#fff;font-family:'Geist Mono',monospace;font-size:12px;font-weight:600;border-right:1px solid rgba(0,0,0,.5)}
.seg:last-child{border-right:none}
.alloc-legend{display:grid;grid-template-columns:repeat(4,1fr);gap:12px 18px}
.alloc-legend .lg{display:flex;gap:10px;font-size:12.5px;align-items:baseline;padding:6px 0;border-top:1px solid var(--line)}
.alloc-legend .lg i{width:10px;height:10px;flex:0 0 auto;margin-top:4px}
.alloc-legend .lg .nm{color:var(--text-2);flex:1}
.alloc-legend .lg .pc{font-family:'Geist Mono',monospace;color:var(--text);font-weight:600}
```
Inline-label each segment with `width:%` and palette progression (electric-blue → darker blues → teal → grey for offence→core→defence).

## Week-Ahead Timeline
```css
.timeline{display:flex;flex-direction:column;gap:1px;background:var(--line);border:1px solid var(--line)}
.tline{background:var(--bg-1);padding:14px 18px;display:grid;grid-template-columns:140px 1fr 80px 120px;gap:18px;align-items:center}
.tline .d{font-family:'Geist Mono',monospace;font-size:12.5px;color:var(--text)}
.tline .e{font-weight:600;font-size:14px}
.tline .e .sl{display:block;font-weight:400;font-size:12px;color:var(--text-3);margin-top:2px}
.tline .im{text-align:right;font-family:'Geist Mono',monospace;font-size:12px;color:var(--accent)}
.tline .cat{font-family:'Geist Mono',monospace;font-size:11px;color:var(--text-3);letter-spacing:.08em;text-transform:uppercase}
```
Importance: `P0 · ●●●●●` (mono).

## Footer (devops key-value)
```css
.foot{margin-top:64px;border-top:1px solid var(--line);padding-top:22px;display:flex;justify-content:space-between;align-items:flex-start;gap:24px;font-family:'Geist Mono',monospace;font-size:11.5px;color:var(--text-4)}
.foot .col{display:flex;flex-direction:column;gap:4px}
.foot .col .k{color:var(--text-3);text-transform:uppercase;letter-spacing:.12em;font-size:10px}
.foot .col .v{color:var(--text-2)}
.foot .disc{max-width:580px;line-height:1.55;color:var(--text-4);font-family:'Geist',sans-serif;font-size:12px}
```

## Markdown → HTML Mapping
- `# Title` → `.topbar` (wordmark, version chip, live dot + env tag, ISO timestamp, ⌘ K hint) + `.page > .crumb` (`dashboards / markets / us-equities / weekly`) + `.ph` page header (h1 + `.sub` row with period chip / mono date range / "● synced 14m ago" + `.actions` button group)
- KPIs → `.metrics` grid (6-up cards: `.lbl` + delta `.chip` + big mono `.val` + inline SVG sparkline + `.note`)
- `## Heading N` → `<section><div class="sec-head"><h2><span class="h-mark"></span>…</h2><div class="ctx">source · <b>…</b> · ttl 60s</div></div>…</section>`
- Tables → `.tbl-wrap` + `<table class="dt">`. Always leading `<span class="dot">` + rightmost cell is a status `.chip` instead of prose
- Numbered theme list → `.themes` grid w/ mono `.n` index in electric-blue and `.tags` chip clusters
- Charts → `.ftchart` w/ dashed-grid SVG bars (electric-blue gainers, red decliners, Geist Mono labels)
- Two-side compare / disconnect → `.disc` of two `.disc-card` (green/red top border, 56px mono big number, mini ul of stat rows w/ mono right-aligned `<b>`)
- Outlook picks → `.outlook` (3-up `.card` w/ `.conv` BUY/HOLD/REDUCE badge, `.meter` width = N/5, `p` body, `.names` chip cluster of tickers)
- Risks → `.risks`/`.risk` with `.bar` (red for high / amber for moderate), `R01` mono `.id`, severity `.chip` on the right
- Allocation → single `.stack` horizontal bar w/ inline-labelled `.seg` segments + 4-col `.alloc-legend`
- Calendar/week-ahead → `.timeline`/`.tline` (mono date | event + slug | uppercase mono `.cat` tag | `P0 · ●●●●●` importance)
- Footer → `.foot` w/ `build / dataset / last sync / owner` key-value `.col`s and a small `.disc`
- Zero animation. Sharp 90° corners on everything (`border-radius: 0`). Off-white (`#e6e6ea`), never pure white.

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700;800&family=Geist+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="topbar">…</div>
  <div class="page">
    <div class="crumb">…</div>
    <div class="ph"><div><h1>…</h1><div class="sub">…</div></div><div class="actions"><button class="btn">…</button>…</div></div>
    <div class="metrics">…6 .metric cards…</div>
    <section><div class="sec-head">…</div><div class="tbl-wrap"><table class="dt">…</table></div></section>
    <section><div class="sec-head">…</div><div class="themes">…</div></section>
    <section><div class="sec-head">…</div><div class="ftchart">…SVG…</div></section>
    <section><div class="sec-head">…</div><div class="disc"><div class="disc-card">…</div><div class="disc-card dn">…</div></div></section>
    <section><div class="sec-head">…</div><div class="outlook">…</div></section>
    <section><div class="sec-head">…</div><div class="risks">…</div></section>
    <section><div class="sec-head">…</div><div class="alloc-wrap"><div class="stack">…</div><div class="alloc-legend">…</div></div></section>
    <section><div class="sec-head">…</div><div class="timeline">…</div></section>
    <footer class="foot">…<p class="disc">…</p></footer>
  </div>
</body></html>
```
