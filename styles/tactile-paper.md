---
name: tactile-paper
description: Letterpress cream-paper object — Cormorant + Crimson Pro serif, typewriter labels, handwritten margin notes, rubber stamps, gummed tape, index cards, tally-mark charts, wax seal.
---

# Tactile Paper

Cream paper (`#f1e7d2`) on a dark "desk," with a faint SVG noise overlay plus four radial coffee-stain washes. Cormorant Garamond + Crimson Pro for display/body, Special Elite (typewriter) for labels, Caveat (handwritten) for margin notes. Decorative props: CSS rubber stamps, gummed tape strips, index cards (slightly rotated), ruled-paper tables, ticket-stub pull quotes, manila-folder cards, tally-mark bar charts, wax-seal footer.

## Palette
```css
:root{
  --paper:#f1e7d2; --paper-2:#ebe0c8; --paper-3:#e5d7b7;
  --ink:#22191a; --ink-2:#4a3a30; --ink-3:#7a6753;
  --pencil:#6b5c4a;
  --rule:#a89677; --rule-2:#cbbb98;
  --stamp:#9c2a1a; --stamp-2:#c0432c;       /* printer's red */
  --folder:#3d6042;                          /* file-folder green */
  --highlight:#f6d765;
  --tape:#e7d399;
  --up:#2d6b3e; --down:#9c2a1a;
}
```

## Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Crimson+Pro:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Caveat:wght@400;500;600;700&family=Special+Elite&family=Inter:wght@500;600;700&display=swap" rel="stylesheet">
```
```css
html{background:#2b2520}
body{background:var(--paper);color:var(--ink);font-family:'Crimson Pro','Cormorant Garamond',Georgia,serif;font-size:17px;line-height:1.6;font-feature-settings:'onum','liga','dlig';position:relative;overflow-x:hidden}
```

## Paper Fibers + Coffee Stains
```css
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:1;background-image:url("data:image/svg+xml;utf8,<svg viewBox='0 0 400 400' xmlns='http://www.w3.org/2000/svg'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 0.4  0 0 0 0 0.35  0 0 0 0 0.25  0 0 0 0.55 0'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");opacity:.18;mix-blend-mode:multiply}
body::after{content:"";position:fixed;inset:0;pointer-events:none;z-index:2;background:radial-gradient(ellipse at 12% 8%,rgba(120,80,40,.10),transparent 22%),radial-gradient(ellipse at 86% 14%,rgba(140,90,50,.06),transparent 28%),radial-gradient(ellipse at 22% 92%,rgba(110,70,30,.07),transparent 26%),radial-gradient(ellipse at 78% 70%,rgba(100,60,30,.05),transparent 30%)}
.doc{position:relative;z-index:3}
```

## Postal Strip + Gummed Tape
```css
.postal{position:relative;padding:18px 40px 6px;display:grid;grid-template-columns:1fr auto 1fr;align-items:center;font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.1em;color:var(--ink-2);text-transform:uppercase;border-bottom:1px dashed var(--rule)}
.postal .right{text-align:right;color:var(--ink-3)}
.postal .seal{color:var(--stamp);font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:600;font-size:18px;letter-spacing:.04em;text-transform:none}
.tape{position:absolute;top:-10px;left:6%;width:160px;height:30px;background:linear-gradient(180deg,rgba(231,211,153,.85),rgba(217,193,131,.85));box-shadow:0 1px 2px rgba(0,0,0,.18);transform:rotate(-3deg);z-index:5;border-left:1px dashed rgba(0,0,0,.08);border-right:1px dashed rgba(0,0,0,.08)}
.tape.r{left:auto;right:6%;transform:rotate(2deg);width:140px}
```

## Masthead with Ink-Bleed
```css
.frame{max-width:1100px;margin:0 auto;padding:36px 56px 120px;position:relative}
.masthead{text-align:center;padding:32px 0 8px;border-bottom:2px solid var(--ink);position:relative}
.masthead .eyebrow{font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.4em;text-transform:uppercase;color:var(--ink-2);margin-bottom:14px}
.masthead h1{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:clamp(48px,7vw,96px);line-height:.95;letter-spacing:-.01em;color:var(--ink);text-shadow:0 0 0 var(--ink),0.4px 0.4px 0 rgba(0,0,0,.15)}
.masthead h1 em{color:var(--stamp);font-style:italic;font-weight:500}
.masthead .rule{height:6px;margin:14px 0 6px;background:transparent;border-image:repeating-linear-gradient(90deg,var(--ink) 0 12px,transparent 12px 16px) 1;border-top:2px solid var(--ink);border-bottom:1px solid var(--ink)}
.masthead .lower{display:grid;grid-template-columns:1fr 1fr 1fr;font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--ink-2);padding:10px 6px}
.masthead .lower .c{text-align:center} .masthead .lower .r{text-align:right}
```

## Rubber Stamps (URGENT / FILED)
```css
.stamp{position:absolute;display:inline-block;padding:8px 14px;border:2.5px solid var(--stamp);color:var(--stamp);font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.18em;text-transform:uppercase;line-height:1.2;text-align:center;transform:rotate(-7deg);background:transparent;box-shadow:inset 0 0 0 1px var(--paper);opacity:.88}
.stamp::before,.stamp::after{content:"";position:absolute;left:-2px;right:-2px;height:2.5px;background:var(--stamp);opacity:.55}
.stamp::before{top:3px} .stamp::after{bottom:3px}
.stamp .big{display:block;font-family:'Cormorant Garamond',serif;font-weight:700;font-size:18px;letter-spacing:.05em;line-height:1;margin:2px 0}
.stamp.green{border-color:var(--folder);color:var(--folder)}
.stamp.green::before,.stamp.green::after{background:var(--folder)}
.stamp.tl{top:6px;left:-30px}
.stamp.tr{top:42px;right:-20px;transform:rotate(8deg)}
```

## Index Cards (4-up, slightly rotated)
```css
.cards4{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;margin-top:32px}
.index-card{background:var(--paper-2);border:1px solid var(--rule-2);padding:18px 18px 16px;box-shadow:2px 3px 0 var(--paper),2px 3px 1px rgba(0,0,0,.10);position:relative;transform:rotate(-.3deg)}
.index-card:nth-child(2){transform:rotate(.4deg)}
.index-card:nth-child(3){transform:rotate(-.2deg)}
.index-card:nth-child(4){transform:rotate(.5deg)}
.index-card::before{content:"";position:absolute;top:8px;left:14px;right:14px;border-top:1px solid var(--stamp);opacity:.35}
.index-card .label{font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-2);margin-top:12px}
.index-card .px{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:32px;line-height:1;color:var(--ink);margin-top:8px;letter-spacing:-.01em}
.index-card .ch{margin-top:8px;font-family:'Special Elite',monospace;font-size:13px;font-weight:600}
.index-card .nt{margin-top:10px;font-size:13.5px;color:var(--ink-2);line-height:1.5;font-family:'Crimson Pro',serif;font-style:italic}
```

## Margin Note (handwritten, rotated)
```css
.margin-note{position:absolute;font-family:'Caveat',cursive;font-size:22px;color:var(--folder);line-height:1.2;transform:rotate(-4deg);max-width:180px;z-index:4}
.margin-note.r{transform:rotate(3deg);text-align:right}
.margin-note .arrow{display:block;font-size:30px;line-height:.6;color:var(--folder);margin-top:-2px}
```

## Section Heading
```css
.section-head{text-align:center;margin:64px auto 28px;position:relative}
.section-head .num{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:22px;color:var(--stamp);letter-spacing:.08em}
.section-head h2{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:42px;line-height:1.1;color:var(--ink);margin-top:4px}
.section-head .sub{margin-top:8px;font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.24em;text-transform:uppercase;color:var(--ink-3)}
.col{max-width:680px;margin:0 auto} .col-wide{max-width:980px;margin:0 auto}
.col p{font-family:'Crimson Pro',serif;font-size:19px;line-height:1.65;color:var(--ink);margin-bottom:22px}
.col p + p{text-indent:1.6em;margin-top:-6px}
.dropcap::first-letter{font-family:'Cormorant Garamond',serif;font-weight:600;float:left;font-size:82px;line-height:.85;padding:8px 12px 0 0;color:var(--stamp)}
mark.hi{background:linear-gradient(180deg,transparent 55%,var(--highlight) 55%,var(--highlight) 92%,transparent 92%);color:inherit;padding:0 2px}
.red{color:var(--stamp)} .green-i{color:var(--folder)} .up{color:var(--up)} .down{color:var(--down)}
```

## Ledger / Ruled-Paper Tables
```css
.ledger{width:100%;border-collapse:collapse;margin:28px 0 8px;font-size:15px;background:repeating-linear-gradient(to bottom,transparent 0,transparent 38px,rgba(168,150,119,.18) 38px,rgba(168,150,119,.18) 39px)}
.ledger th{text-align:left;font-family:'Special Elite',monospace;font-size:10.5px;letter-spacing:.18em;text-transform:uppercase;color:var(--ink-2);font-weight:400;padding:10px 12px 8px;border-bottom:2px solid var(--ink);border-top:2px solid var(--ink);background:var(--paper-2)}
.ledger td{padding:10px 12px;border-bottom:1px solid rgba(168,150,119,.5);vertical-align:top;color:var(--ink)}
.ledger tr:last-child td{border-bottom:2px solid var(--ink)}
.ledger .num{text-align:right;font-family:'Special Elite',monospace;font-size:13px;font-variant-numeric:tabular-nums}
.ledger .rk{width:34px;font-family:'Cormorant Garamond',serif;font-style:italic;color:var(--stamp);font-size:18px}
.ledger .tk{font-family:'Special Elite',monospace;font-size:12.5px;color:var(--folder);letter-spacing:.05em}
.ledger .nm{font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:500}
```

## Numbered Topic List (ruled rows, italic Roman counters)
```css
.topic-ledger{border-top:2px solid var(--ink);border-bottom:2px solid var(--ink);background:repeating-linear-gradient(to bottom,transparent 0,transparent 47px,rgba(168,150,119,.18) 47px,rgba(168,150,119,.18) 48px);margin-top:24px}
.topic-row{display:grid;grid-template-columns:64px 1fr;gap:18px;padding:8px 14px;border-bottom:1px dotted rgba(168,150,119,.65);align-items:baseline;min-height:96px}
.topic-row:last-child{border-bottom:none}
.topic-row .n{font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:600;color:var(--stamp);font-size:34px;line-height:1;text-align:right}
.topic-row h3{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:22px;line-height:1.2;color:var(--ink);margin-bottom:4px}
.topic-row p{font-family:'Crimson Pro',serif;font-size:15.5px;line-height:1.5;color:var(--ink-2)}
```

## Pull Quote as Ticket Stub
```css
.ticket{position:relative;max-width:640px;margin:48px auto;background:var(--paper-2);border:1px solid var(--rule-2);padding:32px 40px;box-shadow:0 2px 0 rgba(0,0,0,.04),0 6px 14px rgba(0,0,0,.10);transform:rotate(-.6deg)}
.ticket::before,.ticket::after{content:"";position:absolute;top:50%;width:16px;height:16px;background:var(--paper);border-radius:50%;border:1px solid var(--rule-2);transform:translateY(-50%)}
.ticket::before{left:-9px} .ticket::after{right:-9px}
.ticket blockquote{font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:500;font-size:26px;line-height:1.35;color:var(--ink);text-align:center}
.ticket cite{display:block;margin-top:14px;font-style:normal;font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--ink-3);text-align:center}
```

## Manila Folders (cards with tab)
```css
.folder-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:22px;margin-top:24px}
.folder{background:var(--paper-2);border:1px solid var(--rule-2);padding:22px 24px;position:relative;box-shadow:2px 3px 0 var(--paper),2px 3px 2px rgba(0,0,0,.08)}
.folder .tab{position:absolute;top:-14px;left:18px;background:var(--paper-3);border:1px solid var(--rule);border-bottom:none;padding:4px 14px;font-family:'Special Elite',monospace;font-size:10.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-2);border-radius:3px 3px 0 0}
.folder.warn .tab{color:var(--stamp);border-color:var(--stamp)}
.folder.up .tab{color:var(--folder);border-color:var(--folder)}
.folder h3{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:22px;line-height:1.2;color:var(--ink);margin:6px 0}
.folder p{font-family:'Crimson Pro',serif;font-size:15.5px;line-height:1.55;color:var(--ink-2)}
.folder .names{display:block;margin-top:14px;font-family:'Special Elite',monospace;font-size:11.5px;color:var(--folder);letter-spacing:.06em}
.folder.warn .names{color:var(--stamp)}
.folder .stars{display:block;margin-top:4px;color:var(--stamp);letter-spacing:.2em;font-size:14px}
```

## Tally-Mark Allocation Chart (`|||| ||||` for 10)
```css
.tally{background:var(--paper-2);border:1px solid var(--rule-2);padding:22px 26px;box-shadow:2px 3px 0 var(--paper);margin-top:8px}
.tally h3{font-family:'Cormorant Garamond',serif;font-weight:600;font-size:22px;margin-bottom:14px}
.tally .row{display:grid;grid-template-columns:240px 1fr 60px;gap:18px;align-items:center;padding:7px 0;border-bottom:1px dotted var(--rule);font-family:'Crimson Pro',serif;font-size:15.5px;color:var(--ink)}
.tally .row:last-child{border-bottom:none}
.tally .marks{font-family:'Special Elite',monospace;font-size:18px;color:var(--ink);letter-spacing:.15em;line-height:1}
.tally .pct{text-align:right;font-family:'Special Elite',monospace;font-size:14px;font-weight:600}
.tally .row.red .marks{color:var(--stamp)}
.tally .row.green .marks{color:var(--folder)}
```
Render percentages as 5-stroke groups: 15% → `|||| |||| ||||`; 25% → `|||| |||| |||| |||| ||||`.

## Day Planner (calendar)
```css
.planner{background:var(--paper-2);border:2px solid var(--ink);margin-top:24px;box-shadow:3px 4px 0 var(--paper-3),3px 4px 2px rgba(0,0,0,.10);position:relative}
.planner .h{background:var(--ink);color:var(--paper);padding:8px 16px;font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.22em;text-transform:uppercase;display:flex;justify-content:space-between}
.planner .row{display:grid;grid-template-columns:140px 1fr 100px;gap:16px;padding:14px 16px;border-bottom:1px solid rgba(168,150,119,.6);align-items:baseline}
.planner .row:last-child{border-bottom:none}
.planner .dt{font-family:'Special Elite',monospace;font-size:13px;color:var(--ink);font-weight:600}
.planner .ev{font-family:'Cormorant Garamond',serif;font-size:18px;color:var(--ink)}
.planner .imp{color:var(--stamp);text-align:right;letter-spacing:.04em;font-size:14px}
```

## Wax Seal Footer
```css
footer{margin-top:80px;padding:24px 0 0;border-top:2px solid var(--ink);text-align:center;position:relative}
footer .seal-foot{margin:0 auto 18px;width:160px;height:160px;border:2.5px solid var(--stamp);border-radius:50%;color:var(--stamp);display:flex;align-items:center;justify-content:center;flex-direction:column;font-family:'Special Elite',monospace;font-size:10px;letter-spacing:.2em;text-transform:uppercase;line-height:1.4;transform:rotate(-6deg);background:transparent;box-shadow:inset 0 0 0 3px var(--paper),inset 0 0 0 4px var(--stamp)}
footer .seal-foot .big{font-family:'Cormorant Garamond',serif;font-style:italic;font-weight:600;font-size:28px;letter-spacing:.02em;text-transform:none;margin:4px 0;line-height:1}
footer .disclaimer{font-family:'Crimson Pro',serif;font-style:italic;font-size:13px;color:var(--ink-3);max-width:70ch;margin:0 auto;line-height:1.6}
footer .colophon{margin-top:24px;font-family:'Special Elite',monospace;font-size:10.5px;letter-spacing:.28em;text-transform:uppercase;color:var(--pencil)}
```

```css
h4.label{font-family:'Special Elite',monospace;font-size:11px;letter-spacing:.24em;text-transform:uppercase;color:var(--ink-2);margin:28px 0 10px}
```

## Markdown → HTML Mapping
- `# Title` → `.postal` (filed date, brand, issue №) above `.masthead` (eyebrow + h1 with one italic-red phrase via `<em>`) + ink-bleed rule + tripartite `.lower` strip; optional `.stamp.tl` / `.stamp.tr` rubber stamps
- `## Heading N` → `<section>` with `.section-head` (italic Roman `— I —` + `h2` + typewriter `.sub`)
- First paragraph → `<p class="dropcap">` (Cormorant red drop cap)
- `### Subheading` → `h4.label` (typewriter, uppercase, letterspaced)
- Tables → `<table class="ledger">` (ruled-paper background); Roman lowercase row counters in `.rk` (italic red); use `.nm`/`.tk`/`.num` cell classes
- Blockquotes → `.ticket` (perforated ticket stub) for marquee quotes, `.margin-note` (Caveat handwritten, rotated) for asides anchored to a section
- Note/warn cards → `.folder` (manila folder w/ tab), `.folder.warn` for cautions, `.folder.up` for picks. Optional `.stars` rating bar
- KPI grids → `.cards4` of `.index-card` (slightly rotated, red top rule)
- Allocation chart → `.tally` with `|` marks
- Calendar → `.planner` block
- Highlights / emphasis → `<mark class="hi">…</mark>` (highlighter), `.red`/`.green-i` for inline colored ink
- Footer → wax seal + italic disclaimer + typewriter colophon

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>…</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Crimson+Pro:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Caveat:wght@400;500;600;700&family=Special+Elite&family=Inter:wght@500;600;700&display=swap" rel="stylesheet">
  <style>/* full system above */</style>
</head><body>
  <div class="doc">
    <div class="postal"><div class="tape"></div><div class="tape r"></div>…</div>
    <div class="frame">
      <header class="masthead">
        <span class="stamp tl">…<span class="big">URGENT</span>…</span>
        <span class="stamp tr green">…<span class="big">FILED</span>…</span>
        <div class="eyebrow">…</div><h1>The <em>Everything</em><br>Rally.</h1>
        <div class="rule"></div><div class="lower">…</div>
      </header>
      <section class="col"><p class="dropcap">…</p></section>
      <section class="col-wide"><div class="cards4">…</div></section>
      <section><div class="section-head">…</div><div class="col">…</div></section>
      <footer><div class="seal-foot">…<span class="big">Filed</span>…</div><p class="disclaimer">…</p><div class="colophon">…</div></footer>
    </div>
  </div>
</body></html>
```
