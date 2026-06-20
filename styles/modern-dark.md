---
name: modern-dark
description: Modern glassmorphism dark theme — Inter, animated background glows, glass cards, Chart.js, Mermaid, scroll-reveal. Default style.
---

# Modern Dark (Glassmorphism)

Dark surfaces with `backdrop-filter` blur, animated radial glows, faint grid + noise overlay, gradient hero text, scroll-reveal sections. Chart.js for numeric data, Mermaid for diagrams.

## Palette
```css
:root{
  --bg:#080810;
  --surface:rgba(18,18,28,0.7);
  --surface2:rgba(28,28,42,0.8);
  --border:rgba(255,255,255,0.07);
  --border2:rgba(255,255,255,0.13);
  --text:#f1f2f6; --muted:#8892a4; --dim:#4a5568;
  --green:#10d9a0; --red:#ff4d6d; --amber:#fbbf24;
  --blue:#4f8ef7; --cyan:#06d6f5; --purple:#a78bfa; --orange:#f97316;
  --blur:blur(20px);
  --r-sm:10px; --r-md:16px; --r-lg:24px;
}
```

## Fonts & Libraries (CDN in `<head>`)
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<script>
mermaid.initialize({
  startOnLoad:true, theme:'base',
  themeVariables:{ background:'#080810', mainBkg:'#12121c', nodeBorder:'#4f8ef7',
    primaryColor:'#1c1c2a', primaryTextColor:'#f1f2f6', primaryBorderColor:'#4f8ef7',
    lineColor:'#4f8ef7', fontFamily:'Inter, sans-serif', fontSize:'13px',
    edgeLabelBackground:'#12121c', titleColor:'#f1f2f6' },
  flowchart:{curve:'basis'}
});
</script>
```

## Background Layers (must include all five)
```html
<div class="bg-noise"></div>
<div class="bg-grid"></div>
<div class="glow glow-1"></div>
<div class="glow glow-2"></div>
<div class="glow glow-3"></div>
```
```css
.bg-noise{position:fixed;inset:0;opacity:.03;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");z-index:-3;pointer-events:none}
.bg-grid{position:fixed;inset:0;background-image:linear-gradient(rgba(255,255,255,.025) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.025) 1px,transparent 1px);background-size:48px 48px;z-index:-2;pointer-events:none}
.glow{position:fixed;border-radius:50%;filter:blur(80px);z-index:-1;pointer-events:none}
.glow-1{width:700px;height:700px;top:-200px;left:-200px;background:radial-gradient(circle,rgba(79,142,247,.12),transparent 70%);animation:drift 22s ease-in-out infinite alternate}
.glow-2{width:600px;height:600px;bottom:-100px;right:-150px;background:radial-gradient(circle,rgba(167,139,250,.10),transparent 70%);animation:drift2 28s ease-in-out infinite alternate}
.glow-3{width:500px;height:500px;top:40%;left:30%;background:radial-gradient(circle,rgba(255,77,109,.06),transparent 70%);animation:drift 35s ease-in-out infinite alternate-reverse}
@keyframes drift{0%{transform:translate(0,0) scale(1)}100%{transform:translate(60px,40px) scale(1.15)}}
@keyframes drift2{0%{transform:translate(0,0)}100%{transform:translate(-80px,-50px) scale(1.1)}}
```

## Layout
```css
body{font-family:'Inter',sans-serif;background:var(--bg);color:var(--text);line-height:1.6;overflow-x:hidden;-webkit-font-smoothing:antialiased}
.container{max-width:1280px;margin:0 auto;padding:0 1.5rem}
section{margin-bottom:6rem}
```

## Glass Cards
```css
.card{background:var(--surface);backdrop-filter:var(--blur);-webkit-backdrop-filter:var(--blur);border:1px solid var(--border);border-radius:var(--r-lg);padding:2rem;transition:transform .35s cubic-bezier(.2,0,0,1),border-color .35s,background .35s}
.card:hover{transform:translateY(-5px);background:var(--surface2);border-color:var(--border2)}
.card-sm{padding:1.25rem;border-radius:var(--r-md)}
```

## Grids
```css
.g2{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:1.5rem}
.g3{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1.5rem}
.g4{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:1.25rem}
.g5{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:1rem}
```

## Typography
```css
.section-label{font-size:.7rem;font-weight:700;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:.75rem}
.section-title{font-size:clamp(1.8rem,3vw,2.8rem);font-weight:800;letter-spacing:-.02em;margin-bottom:2rem;background:linear-gradient(135deg,#fff 30%,var(--muted) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.section-icon{-webkit-text-fill-color:initial;background:none;-webkit-background-clip:initial;background-clip:initial;margin-right:.5rem;display:inline-block}
.gradient-text{background:linear-gradient(90deg,var(--blue),var(--cyan));-webkit-background-clip:text;-webkit-text-fill-color:transparent}
```

## Badges, Chips, Alerts, Tables
```css
.badge{display:inline-flex;align-items:center;gap:.3rem;padding:.2rem .7rem;border-radius:999px;font-size:.75rem;font-weight:600;border:1px solid}
.badge-up{color:var(--green);background:rgba(16,217,160,.1);border-color:rgba(16,217,160,.25)}
.badge-down{color:var(--red);background:rgba(255,77,109,.1);border-color:rgba(255,77,109,.25)}
.badge-neutral{color:var(--amber);background:rgba(251,191,36,.1);border-color:rgba(251,191,36,.25)}
.badge-blue{color:var(--blue);background:rgba(79,142,247,.1);border-color:rgba(79,142,247,.25)}

.chip{display:inline-block;padding:.3rem .8rem;border-radius:var(--r-sm);font-size:.8rem;font-weight:700;border:1px solid;margin:.25rem}
.chip-green{color:var(--green);border-color:rgba(16,217,160,.3);background:rgba(16,217,160,.07)}
.chip-red{color:var(--red);border-color:rgba(255,77,109,.3);background:rgba(255,77,109,.07)}
.chip-amber{color:var(--amber);border-color:rgba(251,191,36,.3);background:rgba(251,191,36,.07)}
.chip-blue{color:var(--blue);border-color:rgba(79,142,247,.3);background:rgba(79,142,247,.07)}
.chip-muted{color:var(--muted);border-color:rgba(255,255,255,.15);background:transparent}

.alert{padding:1.25rem 1.5rem;border-radius:var(--r-md);border-left:3px solid;margin:1rem 0;font-size:.9rem}
.alert-danger{border-color:var(--red);background:rgba(255,77,109,.06)}
.alert-warn{border-color:var(--amber);background:rgba(251,191,36,.06)}
.alert-info{border-color:var(--blue);background:rgba(79,142,247,.06)}
.alert-green{border-color:var(--green);background:rgba(16,217,160,.06)}
.alert strong{display:block;margin-bottom:.4rem;font-size:1rem}

.tbl-wrap{overflow-x:auto;border-radius:var(--r-md);border:1px solid var(--border)}
table{width:100%;border-collapse:collapse}
th{padding:.75rem 1rem;background:rgba(255,255,255,.03);color:var(--muted);font-size:.7rem;font-weight:700;text-transform:uppercase;letter-spacing:.08em;border-bottom:1px solid var(--border);text-align:left}
td{padding:.85rem 1rem;border-bottom:1px solid rgba(255,255,255,.04);font-size:.9rem}
tbody tr:last-child td{border-bottom:none}
tbody tr:hover{background:rgba(255,255,255,.025)}
```

## Scroll Reveal (every `<section>` gets `class="reveal"`)
```css
.reveal{opacity:0;transform:translateY(28px);transition:opacity .8s cubic-bezier(.4,0,.2,1),transform .8s cubic-bezier(.4,0,.2,1)}
.reveal.show{opacity:1;transform:none}
```
```js
const reveals=document.querySelectorAll('.reveal');
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('show');io.unobserve(e.target);}}),{threshold:0.1,rootMargin:'0px 0px -40px 0px'});
reveals.forEach(el=>io.observe(el));
setTimeout(()=>document.querySelectorAll('.reveal').forEach(el=>{if(el.getBoundingClientRect().top<window.innerHeight)el.classList.add('show');}),80);
```

## Markdown → HTML Mapping
| Markdown | HTML Output |
|---|---|
| `# Title` | `<header>` hero with `.gradient-text` title |
| `## Section` | `<section class="reveal">` with `.section-label` + `.section-title` |
| Paragraph | `<p>` inside a `.card` |
| `> blockquote` | `.alert .alert-info` |
| `> [!NOTE]` / `[!TIP]` | `.alert .alert-green` |
| `> [!IMPORTANT]` | `.alert .alert-warn` |
| `> [!CAUTION]` / `[!WARNING]` | `.alert .alert-danger` |
| `\| table \|` | `.tbl-wrap` + `<table>` |
| ` ```mermaid ``` ` | `<div class="mermaid">…</div>` |
| ` ``` ``` ` (other code) | `<pre><code>` |
| `---` | `<hr style="border-color:var(--border)">` |

**Leading emoji in `##` headings.** Wrap in `<span class="section-icon">…</span>` BEFORE the title text — the gradient `-webkit-background-clip:text` on `.section-title` strips emoji color otherwise.

## Chart.js Defaults
```js
Chart.defaults.color='#8892a4';
Chart.defaults.font.family="'Inter', sans-serif";
const tooltipDefaults={backgroundColor:'rgba(5,5,15,0.95)',titleColor:'#f1f2f6',bodyColor:'#8892a4',borderColor:'rgba(255,255,255,0.1)',borderWidth:1,padding:12,cornerRadius:10};
```
Use Chart.js for any numerical data: line (time series), doughnut (allocation), bar (comparisons). Always prefer a chart over a raw table when data is chartable.

## Page Skeleton
```html
<!DOCTYPE html><html lang="[detect]"><head>
  <meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0">
  <title>[first h1 or filename]</title>
  <!-- fonts + Chart.js + Mermaid CDN + mermaid init -->
  <style>/* full design system */</style>
</head><body>
  <div class="bg-noise"></div><div class="bg-grid"></div>
  <div class="glow glow-1"></div><div class="glow glow-2"></div><div class="glow glow-3"></div>
  <div class="container">
    <header class="reveal">…</header>
    <hr style="border-color:var(--border);margin-bottom:4rem">
    <section class="reveal">…</section>
    <footer>…</footer>
  </div>
  <script>/* reveal observer + Chart.js charts */</script>
</body></html>
```
