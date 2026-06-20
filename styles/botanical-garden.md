---
name: botanical-garden
description: Victorian herbarium / botanical-plate field journal — parchment paper, EB Garamond w/ old-style figures, Pinyon Script flourishes, hand-drawn SVG botanical line art, plates with Latin binomials.
---

# Botanical Garden

Aged parchment (`#f4f0e2`) with faint dual-layer speckle texture; sepia-green ink. Botanical palette: forest green, vibrant leaf green (gains), muted sage, terracotta (decline), ochre (highlight), dusty rose, soil brown. EB Garamond throughout with old-style figures (`onum`), paired with Pinyon Script (copperplate) for the masthead, plate titles, and field notes. Hand-drawn SVG leaves, vines, leaf-and-bud dividers — no libraries. Conceptual conceit (light): the report is reframed as numbered **Plates** of a curator's study, with playful Latin binomials beside each section.

## Palette
```css
:root{
  --paper:#f4f0e2; --paper-2:#efe9d6; --paper-edge:#e6dec7;
  --ink:#3a3a2c;            /* sepia-green ink */
  --ink-soft:#5b5a45;
  --muted:#847f63;
  --forest:#2f4a35;
  --leaf:#4f7a43;           /* gains */
  --sage:#8a9a76;
  --terracotta:#a8472e;     /* declines */
  --ochre:#b58a3c;
  --rose:#b9826f;
  --hair:#cdc7ab; --hair-soft:#ddd6bc;
  --soil:#6b5a3e;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,500;1,600&family=Pinyon+Script&display=swap" rel="stylesheet">
```
```css
html,body{background:var(--paper);color:var(--ink);background-image:radial-gradient(rgba(110,95,55,.05) 1px,transparent 1px),radial-gradient(rgba(60,74,53,.035) 1px,transparent 1px);background-size:5px 5px,11px 11px;background-position:0 0,3px 4px}
body{font-family:'EB Garamond',Georgia,serif;font-size:16.5px;line-height:1.66;font-feature-settings:"onum" 1,"liga" 1}
.plate{max-width:1080px;margin:0 auto;padding:40px 56px 80px}
.script{font-family:'Pinyon Script',cursive;font-weight:400}
.latin{font-style:italic;color:var(--sage)}
.label{font-family:'EB Garamond',serif;text-transform:uppercase;letter-spacing:.28em;font-size:11px;font-weight:600;color:var(--muted)}
.up{color:var(--leaf)} .dn{color:var(--terracotta)}
.figure{font-feature-settings:"lnum" 1,"tnum" 1}
```

## Frontispiece / Masthead (Pinyon Script title + branch SVG)
```css
.frontispiece{text-align:center;padding-bottom:8px}
.frontispiece .est{font-style:italic;color:var(--muted);font-size:14px;letter-spacing:.04em;margin-bottom:4px}
.frontispiece .branch{width:200px;height:92px;margin:4px auto 2px;display:block}
.frontispiece .hortus{font-family:'Pinyon Script',cursive;font-size:clamp(64px,9vw,104px);line-height:.9;color:var(--forest);margin:2px 0 0}
.frontispiece h1{font-family:'EB Garamond',serif;font-weight:600;text-transform:uppercase;letter-spacing:.42em;font-size:clamp(18px,2.4vw,26px);color:var(--ink);margin:6px 0 0 .42em}
.frontispiece .sub{font-style:italic;font-size:18px;color:var(--ink-soft);max-width:620px;margin:14px auto 0;line-height:1.5}
.double-rule{border-top:2px solid var(--forest);border-bottom:1px solid var(--forest);height:5px;margin:22px 0 0}
```

Masthead branch SVG (paste in):
```html
<svg class="branch" viewBox="0 0 200 92" fill="none" stroke="var(--forest)" stroke-width="1.4" aria-hidden="true">
  <path d="M100,90 C100,60 100,40 100,16" stroke-linecap="round"/>
  <g fill="var(--sage)" fill-opacity=".55" stroke="var(--forest)" stroke-width="1">
    <path d="M100,70 C84,66 74,56 70,46 C84,46 96,54 100,66 Z"/>
    <path d="M100,70 C116,66 126,56 130,46 C116,46 104,54 100,66 Z"/>
    <path d="M100,52 C86,48 78,40 75,32 C88,32 97,40 100,50 Z"/>
    <path d="M100,52 C114,48 122,40 125,32 C112,32 103,40 100,50 Z"/>
    <path d="M100,36 C90,33 84,27 82,21 C91,21 97,27 100,35 Z"/>
    <path d="M100,36 C110,33 116,27 118,21 C109,21 103,27 100,35 Z"/>
  </g>
  <circle cx="100" cy="14" r="6" fill="var(--ochre)" stroke="var(--forest)"/>
</svg>
```

## Herbarium Label (4-cell meta strip)
```css
.herbarium{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--hair);border:1px solid var(--forest);margin:22px auto 0;max-width:760px}
.herbarium .cell{background:var(--paper-2);padding:12px 16px;text-align:center}
.herbarium .cell .v{font-style:italic;font-size:17px;color:var(--forest);margin-top:3px;display:block}
```

## Curator's Note (script aside + body w/ script drop cap)
```css
.curator{display:grid;grid-template-columns:200px 1fr;gap:36px;margin-top:44px;align-items:start}
.curator .aside{border-top:2px solid var(--forest);padding-top:14px}
.curator .aside h2{font-family:'Pinyon Script',cursive;font-size:40px;color:var(--forest);line-height:1;margin-bottom:10px}
.curator .body{font-size:17px;line-height:1.74}
.curator .body p{margin-bottom:14px}
.curator .body .lede::first-letter{font-family:'Pinyon Script',cursive;font-size:76px;line-height:.68;float:left;padding:12px 12px 0 0;color:var(--forest)}
.curator .signoff{font-style:italic;color:var(--ink-soft);margin-top:18px}
.curator .signoff .name{display:block;font-family:'Pinyon Script',cursive;font-size:30px;color:var(--forest);font-style:normal;margin-top:4px}
```

## Plate Scaffold
```css
.plate-sec{margin-top:64px}
.plate-head{text-align:center;margin-bottom:30px}
.plate-head .no{display:inline-block;font-style:italic;letter-spacing:.3em;text-transform:uppercase;font-size:12px;color:var(--terracotta);font-weight:600;margin-bottom:6px}
.plate-head h3{font-family:'EB Garamond',serif;font-weight:700;font-size:34px;color:var(--forest);letter-spacing:.01em}
.plate-head .latin{display:block;font-size:18px;margin-top:2px}
.plate-head .vine-c{width:180px;height:24px;margin:12px auto 0;display:block}
```
Markup: `<div class="plate-head"><span class="no">— Plate I —</span><h3>The Canopy</h3><span class="latin">Summa arborum · indices</span><svg class="vine-c">…</svg></div>`

Vine divider SVG (reusable):
```html
<svg class="vine-c" viewBox="0 0 180 24" fill="none" stroke="var(--sage)" stroke-width="1.2" aria-hidden="true">
  <path d="M2,12 H178" stroke="var(--hair)"/>
  <g fill="var(--sage)" fill-opacity=".6" stroke="var(--forest)" stroke-width=".8">
    <path d="M90,12 C84,8 80,4 79,0 C86,2 90,6 91,11 Z"/>
    <path d="M90,12 C96,8 100,4 101,0 C94,2 90,6 89,11 Z"/>
  </g>
  <circle cx="90" cy="13" r="3" fill="var(--ochre)" stroke="var(--forest)" stroke-width=".8"/>
</svg>
```

## Specimen Cards (KPIs with leaf "pins")
```css
.specimens{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.specimen{background:var(--paper-2);border:1px solid var(--hair);border-top:3px solid var(--forest);padding:16px 16px 18px;position:relative;text-align:center}
.specimen .tag{font-style:italic;font-size:14px;color:var(--sage);margin-bottom:6px}
.specimen .nm{font-weight:600;font-size:15px;color:var(--ink)}
.specimen .val{font-family:'EB Garamond',serif;font-feature-settings:"lnum","tnum";font-size:38px;line-height:1.1;color:var(--forest);margin:6px 0 2px}
.specimen .chg{font-size:16px;font-style:italic}
.specimen .note{font-size:13px;color:var(--muted);margin-top:8px;line-height:1.4}
.specimen .leaf{width:26px;height:26px;position:absolute;top:-13px;left:50%;transform:translateX(-50%)}
```
Pin SVG: `<svg class="leaf" viewBox="0 0 26 26" fill="var(--leaf)" stroke="var(--forest)" stroke-width="1"><path d="M13,2 C20,6 22,16 13,24 C4,16 6,6 13,2 Z"/><path d="M13,5 V21" stroke="var(--paper)" stroke-width=".8"/></svg>`

```css
.understory{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:22px;border-top:1px solid var(--hair);padding-top:20px}
.understory .u{text-align:center}
.understory .u .k{font-size:13px;color:var(--muted);font-style:italic}
.understory .u .v{font-family:'EB Garamond',serif;font-feature-settings:"lnum","tnum";font-size:26px;color:var(--forest);margin-top:4px}
.understory .u .v.warn{color:var(--terracotta)}
```

## Catalogue Tables (italic green headers, dual-line specimen labels w/ Latin)
```css
table.cat{width:100%;border-collapse:collapse;font-size:15.5px}
table.cat thead th{text-align:left;font-style:italic;font-weight:600;color:var(--forest);font-size:14px;padding:8px 12px;border-bottom:1.5px solid var(--forest)}
table.cat thead th.right{text-align:right}
table.cat tbody td{padding:10px 12px;border-bottom:1px solid var(--hair);vertical-align:top}
table.cat tbody tr:last-child td{border-bottom:1.5px solid var(--forest)}
table.cat td.lab{font-weight:600;color:var(--ink)}
table.cat td.lab .latin{display:block;font-size:13.5px}
table.cat td.right{text-align:right;font-feature-settings:"lnum","tnum"}
table.cat td.rank{width:34px;color:var(--terracotta);font-style:italic;font-size:17px}
.tick{font-style:italic;color:var(--ochre);font-weight:600}

.twoup{display:grid;grid-template-columns:1fr 1fr;gap:40px}
.col-cap{display:flex;align-items:center;gap:10px;font-family:'Pinyon Script',cursive;font-size:30px;color:var(--forest);margin-bottom:8px}
.col-cap.decline{color:var(--terracotta)}
.col-cap svg{width:28px;height:28px}
```
Row labels carry a Latin binomial: `<td class="lab">Information Technology<span class="latin">Silicium sapiens</span></td>`. Roman lowercase (i, ii, iii) for `.rank`.

## Field Note (pull quote with sage-tape strip)
```css
.fieldnote{max-width:760px;margin:40px auto;background:var(--paper-2);border:1px solid var(--hair);padding:26px 34px;position:relative;text-align:center;box-shadow:2px 3px 0 rgba(60,74,53,.06)}
.fieldnote::before{content:"";position:absolute;left:50%;top:-11px;transform:translateX(-50%);width:90px;height:18px;background:var(--sage);opacity:.5;border-radius:2px}
.fieldnote blockquote{font-style:italic;font-size:22px;line-height:1.4;color:var(--forest)}
.fieldnote cite{display:block;margin-top:12px;font-style:normal;text-transform:uppercase;letter-spacing:.2em;font-size:11px;color:var(--muted)}
```

## A Garden Divided (disconnect: two SVG plants on a soil band)
```css
.divided{background:var(--paper-2);border:1px solid var(--hair);padding:8px 8px 22px}
.divided svg{display:block;width:100%;height:auto}
.divided .legend{display:flex;justify-content:center;gap:48px;flex-wrap:wrap;margin-top:4px;font-size:15px}
.divided .legend .t{font-style:italic;color:var(--forest)}
.divided .legend .t.wilt{color:var(--terracotta)}
.divided .src{text-align:center;font-size:12.5px;color:var(--muted);font-style:italic;margin-top:12px}
```
For two-side compare diagrams, draw one tall **flowering** plant (leaf + bloom on green stem) and one **wilting/drooping** plant in terracotta on a soil-stripe band. Always set `fill="none"` on stroked group roots to avoid black slivers from SVG default fill.

## Outlook "Beds" (cards)
```css
.beds{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.bed{background:var(--paper-2);border:1px solid var(--hair);border-left:4px solid var(--leaf);padding:18px 20px}
.bed.caution{border-left-color:var(--terracotta)}
.bed .rank{font-style:italic;text-transform:uppercase;letter-spacing:.14em;font-size:11px;color:var(--muted);margin-bottom:6px}
.bed h4{font-weight:700;font-size:19px;color:var(--forest);line-height:1.15}
.bed .latin{display:block;font-size:14px;margin:2px 0 8px}
.bed .hardy{color:var(--leaf);font-size:16px;letter-spacing:3px;margin-bottom:8px}
.bed .hardy .off{color:var(--hair)}
.bed.caution .hardy{color:var(--terracotta)}
.bed p{font-size:14.5px;line-height:1.55;color:var(--ink-soft)}
.bed .names{margin-top:10px;padding-top:8px;border-top:1px dotted var(--hair);font-size:13px;font-style:italic;color:var(--muted)}
.bed .names b{font-style:normal;color:var(--ochre)}
```
Use bloom glyphs `❀❀❀❀❀` instead of stars (labeled "hardiest / vigorous / prune back"); ratings via `.hardy` (with `.off` for unfilled).

## Blights & Pests (risks)
```css
.blights{border-top:2px solid var(--forest)}
.blight{display:grid;grid-template-columns:40px 1fr 120px;gap:16px;padding:14px 0;border-bottom:1px solid var(--hair);align-items:baseline}
.blight .ic{width:30px;height:30px}
.blight .t{font-weight:700;font-size:17px;color:var(--forest)}
.blight .d{font-size:14.5px;color:var(--ink-soft);margin-top:2px}
.blight .sev{text-align:right;font-style:italic;font-size:15px}
.blight .sev.h{color:var(--terracotta)} .blight .sev.m{color:var(--ochre)}
```
Each row has a tiny pictographic SVG icon (frost, storm, mildew…).

## Plot Plan (allocation as planting furrows)
```css
.plot{background:var(--paper-2);border:1px solid var(--hair);padding:22px 26px}
.plot .group-cap{font-family:'Pinyon Script',cursive;font-size:26px;color:var(--forest);margin:14px 0 6px}
.plot .group-cap:first-child{margin-top:0}
.plot .row{display:grid;grid-template-columns:200px 1fr 52px;gap:14px;align-items:center;padding:5px 0}
.plot .row .nm{font-size:14.5px}
.plot .row .nm .latin{display:block;font-size:12.5px}
.plot .row .furrow{height:18px;border-radius:2px;position:relative;background:repeating-linear-gradient(90deg,transparent 0 9px,rgba(107,90,62,.10) 9px 10px)}
.plot .row .furrow .fill{height:100%;border-radius:2px;background-image:repeating-linear-gradient(90deg,rgba(255,255,255,.12) 0 6px,transparent 6px 12px)}
.plot .row .pct{text-align:right;font-feature-settings:"lnum","tnum";font-size:16px;color:var(--forest);font-weight:600}
```
Groups: "Sunlit beds — Offence", "Hedged beds — Core", "Sheltered beds — Defence". Fill color via inline style: leaf for offence, sage for core, ochre for defence.

## Almanac (week-ahead, 5 days)
```css
.almanac{display:grid;grid-template-columns:repeat(5,1fr);border-top:2px solid var(--forest)}
.almanac .day{padding:16px 14px;border-right:1px solid var(--hair)}
.almanac .day:last-child{border-right:none}
.almanac .day .d{font-style:italic;color:var(--terracotta);font-size:14px;margin-bottom:6px}
.almanac .day .e{font-weight:700;font-size:16px;color:var(--forest);line-height:1.15;margin-bottom:4px}
.almanac .day .n{font-size:13.5px;color:var(--ink-soft);line-height:1.45}
.almanac .day .imp{margin-top:8px;color:var(--ochre);letter-spacing:2px}
```
Importance shown as bloom glyphs: `❀❀❀❀❀`.

## Colophon (seed-packet footer)
```css
.colophon{margin-top:64px;border:1px solid var(--forest);background:var(--paper-2);padding:24px 30px;text-align:center}
.colophon .seed{width:60px;height:60px;margin:0 auto 8px;display:block}
.colophon h4{font-family:'Pinyon Script',cursive;font-size:30px;color:var(--forest)}
.colophon .disc{font-style:italic;font-size:13px;color:var(--muted);max-width:720px;margin:10px auto 0;line-height:1.5}
```

## Markdown → HTML Mapping
- `# Title` → `.frontispiece` (italic est. line, branch SVG, large Pinyon Script "wordmark," uppercase letterspaced h1 sub-line, italic `.sub` summary) + `.double-rule` + `.herbarium` 4-cell meta strip
- Lead paragraph → `.curator` (script aside + body w/ Pinyon drop cap on `<p class="lede">` + Pinyon `.signoff .name`)
- `## Heading N` → `<section class="plate-sec"><div class="plate-head"><span class="no">— Plate I —</span><h3>…</h3><span class="latin">…</span><svg class="vine-c">…</svg></div>…</section>`
- KPIs → 4-up `.specimens` w/ leaf-pin SVG + sage-italic `.tag` Latin name + Pinyon-script style metrics; small `.understory` strip below for secondary indicators
- Sector / movers tables → `<table class="cat">` paired in `.twoup`, each headed by Pinyon Script `.col-cap` ("In Bloom" / "In Decline") with leaf/wilt SVG icon. Use Latin binomials in `.lab .latin` and Roman lowercase `.rank`
- Pull quote → `.fieldnote` with sage tape strip
- Two-side disconnect / compare → `.divided` with hand-drawn flowering vs wilting plant SVG. Always `fill="none"` on stroke-only groups.
- Outlook picks → `.beds` of `.bed` cards with bloom-glyph `.hardy` rating ("hardiest / vigorous / prune back"); `.bed.caution` for reduces
- Risks → `.blights`/`.blight` rows with little SVG glyphs and italic `.sev`
- Allocation → `.plot` with `.group-cap` script headings and `.furrow` planting rows (leaf/sage/ochre fills)
- Calendar → `.almanac` with `❀` importance ratings
- Footer → seed-packet `.colophon` with Pinyon h4 + italic gardening disclaimer

## SVG gotcha
**Always set `fill="none"` on any open/stroked path.** SVG default fill is black; open beziers in a stroke-only group will fill solid black through the implicit closure — produces stray dark slivers. Set fills explicitly only on shapes meant to be filled (leaves, blooms).

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,500;1,600&family=Pinyon+Script&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="plate">
    <header class="frontispiece">
      <div class="est">…</div><svg class="branch">…</svg>
      <div class="hortus">Hortus Mercatus</div>
      <h1>The Garden Ledger</h1>
      <p class="sub">…</p>
      <div class="double-rule"></div>
      <div class="herbarium">…</div>
    </header>
    <section class="curator"><aside class="aside">…</aside><div class="body"><p class="lede">…</p>…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate I — …</div><div class="specimens">…</div><div class="understory">…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate II —…</div><div class="twoup">…</div><div class="fieldnote">…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate IV —…</div><div class="divided"><svg>…two-plant SVG…</svg></div></section>
    <section class="plate-sec"><div class="plate-head">— Plate V —…</div><div class="beds">…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate VI —…</div><div class="blights">…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate VII —…</div><div class="plot">…</div></section>
    <section class="plate-sec"><div class="plate-head">— Plate VIII —…</div><div class="almanac">…</div></section>
    <footer class="colophon">…</footer>
  </div>
</body></html>
```
