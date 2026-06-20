---
name: newspaper-wsj
description: WSJ broadsheet — newsprint cream with dot texture, pure black ink, trademark red, Playfair display + Source Serif body + Barlow Condensed labels, three-column above-the-fold rhythm, hedcut, halftone charts.
---

# Newspaper (WSJ Broadsheet)

Newsprint cream (`#f4efe6`) with a two-pass dot pattern for newsprint texture; pure black ink; one trademark red (`#c8202a`) for section labels, kickers, "Heard on the Street" drop cap, jump lines, calendar dates. Green only for tiny up-ticks. Caslon-style serif display, justified serif body, condensed sans labels, mono in market tables. Authentic three-column above-the-fold (What's News rail | Banner story | Ahead of the Tape rail), hedcut SVG portrait, halftone dot-pattern "chart."

## Palette
```css
:root{
  --newsprint:#f4efe6; --newsprint-2:#efe9dd;
  --ink:#0c0c0c; --ink-soft:#2b2b2b; --muted:#6c6660;
  --rule:#0c0c0c; --hair:#c6bca8; --hair-soft:#ddd4be;
  --red:#c8202a;            /* WSJ trademark */
  --green:#1e6a3b;          /* tiny up-ticks only */
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;0,800;0,900;1,400;1,700&family=Source+Serif+4:opsz,wght@8..60,300;8..60,400;8..60,500;8..60,600;8..60,700&family=Barlow+Condensed:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

## Newsprint Texture (two layered dot grids)
```css
html,body{background:var(--newsprint);color:var(--ink);background-image:radial-gradient(rgba(0,0,0,.025) 1px,transparent 1px),radial-gradient(rgba(0,0,0,.018) 1px,transparent 1px);background-size:3px 3px,7px 7px;background-position:0 0,1px 2px}
body{font-family:'Source Serif 4',Georgia,serif;font-size:14.5px;line-height:1.55;font-feature-settings:"onum","liga","tnum" 0}
.broadsheet{max-width:1280px;margin:0 auto;padding:24px 36px 64px}
.sm{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.12em;font-weight:600}
.num{font-family:'JetBrains Mono',monospace;font-variant-numeric:tabular-nums}
.accent{color:var(--red)}
```

## Folio + Nameplate (double-rule borders)
```css
.folio{display:flex;justify-content:space-between;align-items:center;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--ink-soft);padding-bottom:8px}
.folio .center{flex:1;text-align:center}
.folio .price{font-family:'Playfair Display',serif;font-style:italic;letter-spacing:0;text-transform:none;font-size:13px;color:var(--ink)}

.nameplate{text-align:center;padding:20px 0 14px;border-top:4px double var(--ink);border-bottom:1px solid var(--ink)}
.nameplate h1{font-family:'Playfair Display',serif;font-weight:900;font-size:clamp(72px,9.2vw,132px);line-height:.92;letter-spacing:-.012em;color:var(--ink)}
.nameplate h1 .the{font-weight:400;font-style:italic;font-size:.42em;vertical-align:.54em;letter-spacing:0;padding-right:6px}
.nameplate .latin{font-family:'Playfair Display',serif;font-style:italic;font-weight:400;color:var(--ink-soft);font-size:13.5px;margin-top:10px}
.nameplate .latin .star{color:var(--red);padding:0 8px}

.dateline-strip{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid var(--ink);font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.16em;font-size:11px;font-weight:600;color:var(--ink)}
.dateline-strip .section{color:var(--red);font-weight:700;letter-spacing:.22em}
```

## Above-the-Fold (three-column rhythm)
```css
.above-fold{display:grid;grid-template-columns:240px 1fr 240px;gap:28px;padding-top:18px;border-bottom:3px solid var(--ink);padding-bottom:28px}
```

## What's News box (left rail)
```css
.whats-news{border:1px solid var(--ink);padding:14px 14px 18px;background:rgba(0,0,0,.012);height:fit-content}
.whats-news .head{text-align:center;font-family:'Playfair Display',serif;font-weight:800;font-style:italic;font-size:26px;color:var(--ink);border-bottom:2px solid var(--ink);padding-bottom:8px;margin-bottom:12px}
.whats-news .subhead{text-align:center;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-weight:700;font-size:11.5px;color:var(--red);margin-bottom:10px}
.whats-news ul{list-style:none}
.whats-news li{font-size:13px;line-height:1.5;padding:9px 0 9px 22px;border-top:1px dotted var(--hair);position:relative}
.whats-news li:first-of-type{border-top:none}
.whats-news li::before{content:"\25A0";position:absolute;left:0;top:8px;color:var(--ink);font-size:10px}
.whats-news li b{font-weight:700;font-family:'Playfair Display',serif}
```

## Banner Story (centered headline, justified 3-col body w/ drop cap)
```css
.banner .kicker{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.22em;font-weight:700;font-size:12.5px;color:var(--red);margin-bottom:8px}
.banner h2{font-family:'Playfair Display',serif;font-weight:900;font-size:clamp(40px,4.8vw,64px);line-height:.98;letter-spacing:-.012em;color:var(--ink);text-align:center;margin-bottom:14px}
.banner .deck{font-family:'Playfair Display',serif;font-style:italic;font-weight:400;font-size:21px;line-height:1.35;color:var(--ink-soft);text-align:center;border-bottom:1px solid var(--ink);padding-bottom:18px;margin-bottom:18px}
.byline{display:flex;align-items:center;justify-content:center;gap:12px;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.16em;font-size:11.5px;font-weight:600;color:var(--ink);padding-bottom:18px}
.byline .auth{font-family:'Playfair Display',serif;font-style:italic;text-transform:none;letter-spacing:0;font-size:15px;font-weight:500;color:var(--ink)}
.byline .by{color:var(--muted)}
.byline .sep{width:24px;height:1px;background:var(--ink);display:inline-block}

.body3{columns:3;column-gap:24px;column-rule:1px solid var(--hair);text-align:justify;hyphens:auto;font-size:14.5px;line-height:1.55;color:var(--ink)}
.body3 p{margin-bottom:10px}
.body3 .lede::first-letter{font-family:'Playfair Display',serif;font-weight:900;font-size:72px;line-height:.85;float:left;padding:6px 8px 0 0;color:var(--ink)}
.body3 .subhead{font-family:'Playfair Display',serif;font-weight:800;font-size:15px;text-transform:uppercase;letter-spacing:.02em;text-align:center;margin:14px 0 6px;color:var(--ink);break-after:avoid}
.body3 .pullquote{break-inside:avoid;text-align:center;margin:14px -6px;padding:14px 6px;border-top:3px solid var(--ink);border-bottom:1px solid var(--ink)}
.body3 .pullquote blockquote{font-family:'Playfair Display',serif;font-weight:700;font-style:italic;font-size:22px;line-height:1.18;color:var(--ink)}
.body3 .pullquote cite{display:block;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:10.5px;font-weight:600;color:var(--muted);margin-top:10px;font-style:normal}
.jump{text-align:center;margin-top:14px;font-family:'Playfair Display',serif;font-style:italic;font-weight:500;font-size:13px;color:var(--red)}
```

## Hedcut (stippled SVG portrait)
```css
.hedcut{display:block;margin:0 auto;width:56px;height:56px;border-radius:50%;overflow:hidden;border:1px solid var(--ink)}
```
```html
<svg class="hedcut" viewBox="0 0 56 56" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
  <defs>
    <radialGradient id="hd" cx="50%" cy="42%" r="55%">
      <stop offset="0%" stop-color="#0c0c0c" stop-opacity="0"/>
      <stop offset="55%" stop-color="#0c0c0c" stop-opacity="0"/>
      <stop offset="70%" stop-color="#0c0c0c" stop-opacity=".15"/>
      <stop offset="100%" stop-color="#0c0c0c" stop-opacity=".6"/>
    </radialGradient>
    <pattern id="dots" x="0" y="0" width="2" height="2" patternUnits="userSpaceOnUse">
      <circle cx="1" cy="1" r=".55" fill="#0c0c0c"/>
    </pattern>
    <mask id="figure">
      <rect width="56" height="56" fill="#000"/>
      <ellipse cx="28" cy="22" rx="11" ry="13" fill="url(#hd)"/>
      <path d="M6,56 C 8,42 18,36 28,36 C 38,36 48,42 50,56 Z" fill="url(#hd)"/>
      <path d="M17,16 C 19,10 28,8 36,11 C 40,13 41,18 39,21 C 36,16 28,15 22,18 C 20,19 18,18 17,16 Z" fill="#fff" opacity=".7"/>
      <path d="M19,40 L28,46 L37,40 L37,56 L19,56 Z" fill="#fff" opacity=".55"/>
    </mask>
  </defs>
  <rect width="56" height="56" fill="#f4efe6"/>
  <rect width="56" height="56" fill="url(#dots)" mask="url(#figure)"/>
</svg>
```

## Ahead of the Tape (right rail)
```css
.rail{border-left:1px solid var(--ink);padding-left:18px}
.rail .head{font-family:'Playfair Display',serif;font-weight:900;font-style:italic;font-size:22px;color:var(--ink);border-bottom:2px solid var(--ink);padding-bottom:8px;margin-bottom:8px}
.rail .subhead{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:700;color:var(--red);margin-bottom:12px}
.rail h4{font-family:'Playfair Display',serif;font-weight:800;font-size:18px;line-height:1.2;margin-bottom:6px;color:var(--ink)}
.rail p{font-size:13px;line-height:1.5;margin-bottom:10px}
.rail .quote{font-family:'Playfair Display',serif;font-style:italic;font-weight:500;font-size:14.5px;color:var(--ink-soft);border-top:1px dotted var(--hair);border-bottom:1px dotted var(--hair);padding:10px 0;margin:12px 0}
.rail .micro-stat{display:flex;justify-content:space-between;align-items:baseline;padding:6px 0;border-top:1px dotted var(--hair);font-size:12.5px}
.rail .micro-stat:first-of-type{border-top:1px solid var(--ink)}
.rail .micro-stat .v{font-family:'Playfair Display',serif;font-weight:800;font-size:15px}
.rail .micro-stat .v.up{color:var(--green)} .rail .micro-stat .v.dn{color:var(--red)}
```

## Markets-at-a-Glance Strip
```css
.market-strip{margin-top:28px;border-top:3px solid var(--ink);border-bottom:1px solid var(--ink)}
.market-strip-head{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--ink)}
.market-strip-head h3{font-family:'Playfair Display',serif;font-weight:900;font-style:italic;font-size:22px}
.market-strip-head .pubd{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--muted)}
.market-strip table{width:100%;border-collapse:collapse;font-size:13px}
.market-strip th{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.14em;font-weight:700;font-size:10.5px;color:var(--ink);text-align:left;padding:8px 10px 6px;border-bottom:1px solid var(--ink)}
.market-strip th.right{text-align:right}
.market-strip td{padding:7px 10px;border-bottom:1px solid var(--hair);font-family:'Source Serif 4',Georgia,serif}
.market-strip td.lab{font-weight:600}
.market-strip td.right{text-align:right;font-family:'JetBrains Mono',monospace;font-variant-numeric:tabular-nums;font-size:12.5px}
.market-strip td.up{color:var(--green)} .market-strip td.dn{color:var(--red)}
```

## Section Banners
```css
.sec-banner{margin:56px 0 18px;border-top:4px double var(--ink);border-bottom:1px solid var(--ink);padding:14px 0;display:flex;justify-content:space-between;align-items:center}
.sec-banner h2{font-family:'Playfair Display',serif;font-weight:900;font-style:italic;font-size:36px;letter-spacing:-.01em;color:var(--ink)}
.sec-banner .meta{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.22em;font-weight:600;font-size:11.5px;color:var(--muted)}
.sec-banner .meta b{color:var(--red)}
```

## Two-up Newspaper Tables (sectors / movers)
```css
.twoup{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.twoup .col-head{font-family:'Playfair Display',serif;font-weight:800;font-style:italic;font-size:22px;margin-bottom:6px;padding-bottom:6px;border-bottom:2px solid var(--ink)}
.twoup .col-head .dir.up{color:var(--green)} .twoup .col-head .dir.dn{color:var(--red)}

.newspaper-tbl{width:100%;border-collapse:collapse;font-size:13px}
.newspaper-tbl th{text-align:left;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.14em;font-weight:700;font-size:10.5px;color:var(--ink);padding:8px 8px 6px;border-bottom:1px solid var(--ink)}
.newspaper-tbl th.right{text-align:right}
.newspaper-tbl td{padding:7px 8px;border-bottom:1px dotted var(--hair)}
.newspaper-tbl td.rank{font-family:'Playfair Display',serif;font-style:italic;color:var(--red);font-weight:700;font-size:14px;width:32px}
.newspaper-tbl td.lab{font-weight:600}
.newspaper-tbl td.right{text-align:right;font-family:'JetBrains Mono',monospace;font-variant-numeric:tabular-nums;font-size:12.5px}
.newspaper-tbl td.up{color:var(--green)} .newspaper-tbl td.dn{color:var(--red)}
.newspaper-tbl tr:last-child td{border-bottom:1px solid var(--ink)}
.tick{font-family:'JetBrains Mono',monospace;font-size:11.5px;color:var(--red);font-weight:600;letter-spacing:.02em}
```

## Heard on the Street (commentary)
```css
.heard{display:grid;grid-template-columns:1fr 320px;gap:36px;margin-top:32px}
.heard .article h3{font-family:'Playfair Display',serif;font-weight:900;font-size:36px;line-height:1.02;margin-bottom:10px}
.heard .article .deck{font-family:'Playfair Display',serif;font-style:italic;font-size:18px;line-height:1.35;color:var(--ink-soft);border-bottom:1px solid var(--ink);padding-bottom:14px;margin-bottom:14px}
.heard .article .body{columns:2;column-gap:22px;column-rule:1px solid var(--hair);text-align:justify;hyphens:auto}
.heard .article .body p{margin-bottom:10px}
.heard .article .body p.lede::first-letter{font-family:'Playfair Display',serif;font-weight:900;font-size:56px;line-height:.85;float:left;padding:4px 6px 0 0;color:var(--red)}
.heard .article .signature{margin-top:16px;padding-top:10px;border-top:1px solid var(--ink);font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--muted)}
```

## Halftone "Chart" (dot-pattern bars in SVG)
```css
.halftone{border:1px solid var(--ink);padding:16px 16px 18px;background:rgba(0,0,0,.012)}
.halftone .cap{font-family:'Playfair Display',serif;font-style:italic;font-weight:700;font-size:17px;line-height:1.25;margin-bottom:8px}
.halftone .subcap{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.16em;font-size:10.5px;font-weight:600;color:var(--red);margin-bottom:12px}
.halftone svg{display:block;width:100%;height:auto}
.halftone .src{margin-top:10px;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.12em;font-size:10px;color:var(--muted);border-top:1px solid var(--hair);padding-top:8px}
```
Use `<pattern>` with `<circle>` filled black or red, painted into `<rect>` bars.

## Outlook Story Cards
```css
.stories{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.story{border-top:3px solid var(--ink);padding-top:12px}
.story .tag{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-weight:700;font-size:10.5px;color:var(--red);margin-bottom:6px}
.story h4{font-family:'Playfair Display',serif;font-weight:800;font-size:22px;line-height:1.1;margin-bottom:8px}
.story p{font-size:13.5px;line-height:1.55;margin-bottom:8px}
.story .stars{color:var(--red);font-size:14px;letter-spacing:2px;margin-bottom:6px}
.story .stars .off{color:var(--hair)}
.story .holdings{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.14em;font-size:11px;font-weight:600;color:var(--muted);margin-top:10px;padding-top:8px;border-top:1px dotted var(--hair)}
.story .holdings .nm{font-family:'JetBrains Mono',monospace;color:var(--ink);font-weight:600;letter-spacing:0;text-transform:none}
.story.caution{background:rgba(200,32,42,.04);padding:0 12px 12px}
```

## Risk Box
```css
.risk-box{border:1px solid var(--ink);margin-top:24px;padding:18px 22px}
.risk-box-head{font-family:'Playfair Display',serif;font-style:italic;font-weight:800;font-size:22px;margin-bottom:6px;border-bottom:1px solid var(--ink);padding-bottom:6px}
.risk-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px 28px;margin-top:8px}
.risk-item{display:grid;grid-template-columns:36px 1fr 70px;gap:10px;padding:10px 0;border-bottom:1px dotted var(--hair);align-items:baseline}
.risk-num{font-family:'Playfair Display',serif;font-style:italic;font-weight:800;font-size:22px;color:var(--red)}
.risk-item .ttl{font-family:'Playfair Display',serif;font-weight:700;font-size:15px;line-height:1.2}
.risk-item .des{font-size:12.5px;line-height:1.45;margin-top:2px}
.risk-item .lvl{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.16em;font-weight:700;font-size:10.5px;text-align:right}
.risk-item .lvl.h{color:var(--red)} .risk-item .lvl.m{color:var(--ink)}
```

## Calendar (5-up)
```css
.calendar{margin-top:28px;border-top:3px solid var(--ink);border-bottom:1px solid var(--ink)}
.calendar-head{display:flex;justify-content:space-between;align-items:baseline;padding:10px 0;border-bottom:1px solid var(--ink)}
.calendar-head h3{font-family:'Playfair Display',serif;font-style:italic;font-weight:900;font-size:22px}
.calendar-head .meta{font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--muted)}
.cal-grid{display:grid;grid-template-columns:repeat(5,1fr)}
.cal-cell{padding:16px 16px 18px;border-right:1px solid var(--hair)}
.cal-cell:last-child{border-right:none}
.cal-cell .d{font-family:'Playfair Display',serif;font-style:italic;font-weight:800;font-size:18px;color:var(--red);border-bottom:1px solid var(--hair);padding-bottom:6px;margin-bottom:8px}
.cal-cell .e{font-family:'Playfair Display',serif;font-weight:700;font-size:15px;line-height:1.2;margin-bottom:6px}
.cal-cell .n{font-size:12.5px;line-height:1.45;color:var(--ink-soft)}
.cal-cell .imp{margin-top:8px;color:var(--red);letter-spacing:1px;font-size:13px}
```

## Page Foot
```css
.pagefoot{margin-top:56px;border-top:4px double var(--ink);padding-top:16px;display:flex;justify-content:space-between;align-items:center;font-family:'Barlow Condensed',sans-serif;text-transform:uppercase;letter-spacing:.18em;font-size:11px;font-weight:600;color:var(--ink);flex-wrap:wrap}
.pagefoot .disc{width:100%;font-family:'Source Serif 4',serif;font-style:italic;text-transform:none;letter-spacing:0;font-size:11.5px;color:var(--muted);margin-top:18px;line-height:1.5}
```

## Markdown → HTML Mapping
- `# Title` → `.folio` + `.nameplate` (h1 with `<span class="the">The</span>` raised italic) + Latin tagline + `.dateline-strip` (with red section label)
- First major section / lede → `.above-fold` (3 cols: `.whats-news` digest left | `.banner` story center w/ kicker, h2 headline, italic deck, byline, hedcut, `.body3` justified 3-col body | `.rail` "Ahead of the Tape")
- `## Heading N` → `<div class="sec-banner"><h2>…</h2><div class="meta">Section <b>B</b> · Page B…</div></div>`
- `### Subheading` → `<div class="subhead">— Subhead —</div>` inside `.body3`
- Index/KPI table → `.market-strip` with title + `<table>` (mono right-aligned figures)
- Sector/mover comparisons → `.twoup` of `.newspaper-tbl` with `.col-head` italic Playfair label; `.rank` italic-red lowercase
- Commentary / pull section → `.heard` (article + adjacent `.halftone` SVG chart)
- Outlook picks → `.stories` (3-up `.story` cards w/ red `.tag`, italic Playfair `<h4>`, red `.stars`, `.holdings` w/ mono ticker list)
- Risks → `.risk-box` with `.risk-grid` (2-col R1–R5)
- Calendar → `.calendar` block w/ `.cal-grid` (5 days)
- Pull quotes inside `.body3` → `<div class="pullquote"><blockquote>…</blockquote><cite>—…</cite></div>`
- Jump line → `<div class="jump">Continued on Page A 4 ▸</div>` (italic red)
- Footer → `.pagefoot` with double rule + italic disclaimer

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;0,800;0,900;1,400;1,700&family=Source+Serif+4:opsz,wght@8..60,300;8..60,400;8..60,500;8..60,600;8..60,700&family=Barlow+Condensed:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="broadsheet">
    <div class="folio">…</div>
    <div class="nameplate"><h1><span class="the">The</span>Meridian Journal</h1>…</div>
    <div class="dateline-strip">…</div>
    <div class="above-fold">
      <aside class="whats-news">…</aside>
      <article class="banner">…<svg class="hedcut">…</svg><div class="body3">…</div></article>
      <aside class="rail">…</aside>
    </div>
    <div class="market-strip">…</div>
    <div class="sec-banner"><h2>Markets &amp; Finance</h2>…</div>
    <div class="twoup">…</div>
    <div class="heard">…<div class="halftone">…</div></div>
    <div class="sec-banner"><h2>Outlook &amp; Strategy</h2>…</div>
    <div class="stories">…</div>
    <div class="risk-box">…</div>
    <div class="calendar">…</div>
    <footer class="pagefoot">…<p class="disc">…</p></footer>
  </div>
</body></html>
```
