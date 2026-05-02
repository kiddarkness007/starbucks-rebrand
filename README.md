<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Starbucks Rebranded — A concept brand identity case study exploring a modern, fluid redesign of the iconic coffee brand.">
<title>Starbucks Rebranded — Concept Case Study</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  /* ─── RESET & BASE ─── */
  *,*::before,*::after { box-sizing:border-box; margin:0; padding:0; }
  :root {
    --midnight:#04342C;
    --forest:#0F6E56;
    --emerald:#1D9E75;
    --jade:#5DCAA5;
    --mint:#9FE1CB;
    --mist:#E1F5EE;
    --white:#FAFCFB;
    --text:#0D1512;
    --text-secondary:#3D5A52;
    --text-tertiary:#6B8C82;
    --border:rgba(15,110,86,0.12);
    --section-pad: clamp(4rem, 10vh, 8rem);
    --card-radius: 16px;
    --transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    --transition-fast: all 0.25s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }
  html { font-family:'Inter',-apple-system,BlinkMacSystemFont,sans-serif; font-size:15px; color:var(--white); background:var(--midnight); line-height:1.65; scroll-behavior:smooth; }
  body { overflow-x:hidden; -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale; }
  ::selection { background:var(--emerald); color:var(--midnight); }

  /* ─── SMOOTH SCROLL SNAP ─── */
  html { scroll-snap-type: y proximity; }
  .snap-section { scroll-snap-align: start; scroll-snap-stop: always; }

  /* ─── PAGE LOAD OVERLAY ─── */
  .load-overlay {
    position:fixed; inset:0; background:var(--midnight); z-index:9999;
    display:flex; align-items:center; justify-content:center;
    transition: opacity 0.6s ease, visibility 0.6s ease;
  }
  .load-overlay.dissolve { opacity:0; visibility:hidden; pointer-events:none; }
  .load-overlay svg { width:64px; height:64px; }

  /* ─── CUSTOM CURSOR ─── */
  .cursor-dot {
    position:fixed; width:12px; height:12px; border-radius:50%;
    background:var(--emerald); pointer-events:none; z-index:10000;
    mix-blend-mode:difference; transform:translate(-50%,-50%);
    transition: width 0.2s, height 0.2s, background 0.2s;
    will-change:transform;
  }
  .cursor-trail {
    position:fixed; width:8px; height:8px; border-radius:50%;
    background:var(--jade); opacity:0.35; pointer-events:none; z-index:9999;
    transform:translate(-50%,-50%);
    will-change:transform;
  }
  @media (pointer: coarse) { .cursor-dot, .cursor-trail { display:none !important; } }

  /* ─── REVEAL ANIMATIONS ─── */
  .reveal {
    opacity:0; transform:translateY(40px);
    transition: opacity 0.8s cubic-bezier(0.25,0.46,0.45,0.94), transform 0.8s cubic-bezier(0.25,0.46,0.45,0.94);
  }
  .reveal.visible { opacity:1; transform:translateY(0); }
  .reveal-delay-1 { transition-delay:0.1s; }
  .reveal-delay-2 { transition-delay:0.2s; }
  .reveal-delay-3 { transition-delay:0.3s; }
  .reveal-delay-4 { transition-delay:0.4s; }
  .reveal-delay-5 { transition-delay:0.5s; }

  /* ─── HERO ─── */
  .hero {
    position:relative; min-height:100dvh; display:flex; flex-direction:column;
    align-items:center; justify-content:center; overflow:hidden;
    background:var(--midnight); scroll-snap-align:start;
  }
  .hero-bg {
    position:absolute; inset:0; pointer-events:none;
    background:
      radial-gradient(ellipse 80% 60% at 50% 120%, rgba(29,158,117,0.12) 0%, transparent 70%),
      radial-gradient(ellipse 50% 40% at 80% 20%, rgba(93,202,165,0.06) 0%, transparent 70%),
      radial-gradient(ellipse 40% 50% at 20% 60%, rgba(15,110,86,0.08) 0%, transparent 70%);
  }
  .hero-parallax {
    position:absolute; inset:0; pointer-events:none;
    will-change:transform;
  }
  .hero-parallax .orb {
    position:absolute; border-radius:50%;
    filter:blur(80px);
    will-change:transform;
  }
  .orb-1 { width:500px; height:500px; background:rgba(29,158,117,0.08); top:-10%; left:-5%; }
  .orb-2 { width:400px; height:400px; background:rgba(93,202,165,0.06); bottom:-5%; right:-8%; }
  .orb-3 { width:300px; height:300px; background:rgba(15,110,86,0.1); top:40%; left:60%; }

  .hero-content {
    position:relative; z-index:2; text-align:center; padding:2rem;
    max-width:900px; width:100%;
  }
  .hero-eyebrow {
    font-size:0.7rem; font-weight:500; letter-spacing:0.25em; text-transform:uppercase;
    color:var(--jade); margin-bottom:2rem; opacity:0; animation:fadeSlideUp 1s 0.2s ease forwards;
  }
  .hero-mark {
    width:180px; height:180px; margin:0 auto 2.5rem;
    opacity:0; animation:fadeSlideUp 1s 0.4s ease forwards;
  }
  .hero-mark svg {
    width:100%; height:100%; overflow:visible;
  }
  .hero-mark .siren-path {
    fill:none; stroke:var(--mist); stroke-width:2.2; stroke-linecap:round; stroke-linejoin:round;
    stroke-dasharray:1000; stroke-dashoffset:1000;
    animation:drawSiren 1.5s ease 0.6s forwards;
  }
  .hero-mark .siren-ring {
    fill:none; stroke:var(--mist); stroke-width:2; opacity:0.5;
    stroke-dasharray:1000; stroke-dashoffset:1000;
    animation:drawSiren 1.2s ease 0.3s forwards;
  }
  .hero-mark .siren-dashed {
    fill:none; stroke:var(--jade); stroke-width:1; opacity:0.3;
    stroke-dasharray:6 6;
  }
  .hero-mark .siren-dot {
    fill:var(--mist); opacity:0; animation:fadeIn 0.4s 1.8s ease forwards;
  }
  .hero-mark .siren-dot-inner {
    fill:var(--midnight); opacity:0; animation:fadeIn 0.4s 2.0s ease forwards;
  }

  @keyframes drawSiren { to { stroke-dashoffset:0; } }
  @keyframes fadeIn { to { opacity:1; } }
  @keyframes fadeSlideUp {
    from { opacity:0; transform:translateY(30px); }
    to   { opacity:1; transform:translateY(0); }
  }

  .hero-title {
    font-size:clamp(3rem, 9vw, 7rem); font-weight:300; letter-spacing:-0.03em;
    line-height:0.95; color:var(--mist); margin-bottom:0.5rem;
    opacity:0; animation:fadeSlideUp 1s 0.8s ease forwards;
  }
  .hero-title span { font-weight:600; color:var(--white); }
  .hero-tagline {
    font-size:clamp(1rem, 2.5vw, 1.35rem); font-weight:400; letter-spacing:0.15em;
    text-transform:uppercase; color:var(--jade); margin-bottom:3rem;
    opacity:0; animation:fadeSlideUp 1s 1.0s ease forwards;
  }
  .hero-meta {
    display:flex; gap:2.5rem; justify-content:center; flex-wrap:wrap;
    opacity:0; animation:fadeSlideUp 1s 1.2s ease forwards;
  }
  .hero-meta-item { text-align:center; }
  .hero-meta-label { font-size:0.65rem; font-weight:500; letter-spacing:0.15em; text-transform:uppercase; color:var(--text-tertiary); margin-bottom:0.25rem; }
  .hero-meta-value { font-size:0.85rem; font-weight:500; color:var(--mint); }

  .scroll-indicator {
    position:absolute; bottom:2.5rem; left:50%; transform:translateX(-50%);
    display:flex; flex-direction:column; align-items:center; gap:0.5rem;
    opacity:0; animation:fadeSlideUp 1s 1.6s ease forwards;
    cursor:pointer; transition: opacity 0.3s;
  }
  .scroll-indicator:hover { opacity:0.8 !important; }
  .scroll-indicator span { font-size:0.6rem; font-weight:500; letter-spacing:0.2em; text-transform:uppercase; color:var(--text-tertiary); }
  .scroll-line {
    width:1px; height:40px; background:rgba(159,225,203,0.2); position:relative; overflow:hidden;
  }
  .scroll-line::after {
    content:''; position:absolute; top:-100%; left:0; width:100%; height:100%;
    background:var(--mint); animation:scrollPulse 2s ease-in-out infinite;
  }
  @keyframes scrollPulse { 0%,100%{top:-100%} 50%{top:100%} }

  /* ─── SECTIONS ─── */
  .section {
    position:relative; padding:var(--section-pad) 1.5rem;
    max-width:1200px; margin:0 auto; width:100%;
  }
  .section-header { margin-bottom:3.5rem; }
  .section-eyebrow {
    font-size:0.7rem; font-weight:500; letter-spacing:0.25em; text-transform:uppercase;
    color:var(--emerald); margin-bottom:1rem; display:flex; align-items:center; gap:1rem;
  }
  .section-eyebrow::after {
    content:''; flex:1; max-width:80px; height:1px; background:rgba(93,202,165,0.25);
  }
  .section-title {
    font-size:clamp(1.8rem, 4vw, 2.8rem); font-weight:500; letter-spacing:-0.02em;
    line-height:1.15; color:var(--mist); max-width:700px;
  }
  .section-subtitle {
    font-size:1rem; color:var(--text-tertiary); margin-top:1rem; max-width:600px; line-height:1.7;
  }

  /* ─── TWO COLUMN ─── */
  .two-col {
    display:grid; grid-template-columns:1fr 1fr; gap:1.5rem;
  }
  @media (max-width:768px) { .two-col { grid-template-columns:1fr; } }

  /* ─── CARDS ─── */
  .card {
    background:rgba(255,255,255,0.03); border:1px solid rgba(93,202,165,0.1);
    border-radius:var(--card-radius); padding:2rem;
    transition: var(--transition-fast);
    backdrop-filter: blur(10px);
  }
  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 60px rgba(0,0,0,0.25), 0 0 0 1px rgba(93,202,165,0.15);
    border-color: rgba(93,202,165,0.2);
  }
  .card-label {
    font-size:0.65rem; font-weight:500; letter-spacing:0.2em; text-transform:uppercase;
    margin-bottom:1rem; display:flex; align-items:center; gap:0.75rem;
  }
  .card-label::before {
    content:''; width:6px; height:6px; border-radius:50%;
  }
  .card-body { font-size:0.95rem; color:var(--text-secondary); line-height:1.75; }
  .card-body ul { list-style:none; }
  .card-body li { position:relative; padding-left:1.25rem; margin-bottom:0.5rem; }
  .card-body li::before {
    content:''; position:absolute; left:0; top:0.55em; width:5px; height:5px;
    border-radius:50%;
  }

  .card-works { border-left:3px solid var(--emerald); }
  .card-works .card-label { color:var(--jade); }
  .card-works .card-label::before { background:var(--emerald); }
  .card-works .card-body li::before { background:var(--emerald); }

  .card-doesnt { border-left:3px solid #B8593A; }
  .card-doesnt .card-label { color:#D4856A; }
  .card-doesnt .card-label::before { background:#B8593A; }
  .card-doesnt .card-body li::before { background:#B8593A; }

  .card-solution { background:rgba(15,110,86,0.08); border-color:rgba(15,110,86,0.2); }
  .card-solution .card-label { color:var(--jade); }
  .card-solution .card-label::before { background:var(--emerald); }

  .card-problem { background:rgba(184,89,58,0.05); border-color:rgba(184,89,58,0.15); }
  .card-problem .card-label { color:#D4856A; }
  .card-problem .card-label::before { background:#B8593A; }

  /* ─── DIRECTION CARDS ─── */
  .directions-grid {
    display:grid; grid-template-columns:repeat(3, 1fr); gap:1.25rem;
  }
  @media (max-width:1024px) { .directions-grid { grid-template-columns:repeat(2, 1fr); } }
  @media (max-width:600px) { .directions-grid { grid-template-columns:1fr; } }

  .dir-card {
    background:rgba(255,255,255,0.02); border:1px solid rgba(93,202,165,0.08);
    border-radius:var(--card-radius); padding:1.75rem;
    transition: var(--transition-fast); position:relative; overflow:hidden;
  }
  .dir-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height:3px;
    background:linear-gradient(90deg, var(--emerald), var(--jade)); opacity:0;
    transition: opacity 0.3s;
  }
  .dir-card:hover::before { opacity:1; }
  .dir-card:hover {
    transform: translateY(-6px) scale(1.02);
    box-shadow: 0 24px 80px rgba(0,0,0,0.3), 0 0 0 1px rgba(93,202,165,0.12);
    border-color: rgba(93,202,165,0.15);
  }
  .dir-card.selected {
    background:rgba(15,110,86,0.06); border-color:rgba(15,110,86,0.25);
  }
  .dir-card.selected::after {
    content:'Selected'; position:absolute; top:1rem; right:1rem;
    font-size:0.6rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase;
    background:var(--emerald); color:var(--midnight); padding:0.25rem 0.6rem; border-radius:20px;
  }
  .dir-card.selected::before { opacity:1; }

  .dir-mark {
    width:80px; height:80px; margin-bottom:1.25rem;
    display:flex; align-items:center; justify-content:center;
    background:rgba(255,255,255,0.03); border-radius:50%;
    border:1px solid rgba(93,202,165,0.1);
    transition: transform 0.3s ease;
  }
  .dir-card:hover .dir-mark { transform:scale(1.03); }
  .dir-mark svg { width:48px; height:48px; }

  .dir-name { font-size:1.1rem; font-weight:500; color:var(--mist); margin-bottom:0.25rem; }
  .dir-sub { font-size:0.8rem; color:var(--text-tertiary); margin-bottom:1.25rem; }
  .dir-scores { display:flex; flex-direction:column; gap:0.5rem; }
  .dir-score-row { display:flex; align-items:center; gap:0.75rem; }
  .dir-score-label { font-size:0.7rem; color:var(--text-tertiary); width:80px; flex-shrink:0; }
  .dir-score-pips { display:flex; gap:3px; }
  .pip { width:7px; height:7px; border-radius:50%; background:rgba(93,202,165,0.15); }
  .pip.on { background:var(--emerald); }
  .pip.half { background:linear-gradient(90deg, var(--emerald) 50%, rgba(93,202,165,0.15) 50%); }
  .dir-total {
    margin-top:1rem; padding-top:1rem; border-top:1px solid rgba(93,202,165,0.1);
    display:flex; justify-content:space-between; align-items:center;
  }
  .dir-total-label { font-size:0.7rem; font-weight:500; letter-spacing:0.1em; text-transform:uppercase; color:var(--text-tertiary); }
  .dir-total-value { font-size:1.25rem; font-weight:600; color:var(--mist); }
  .dir-total-value span { font-size:0.8rem; font-weight:400; color:var(--text-tertiary); }

  /* ─── LOGOMARK SECTION ─── */
  .logomark-display {
    display:flex; flex-direction:column; align-items:center; gap:4rem;
  }
  .logomark-hero {
    width:280px; height:280px; position:relative;
  }
  .logomark-hero svg {
    width:100%; height:100%; overflow:visible;
    filter:drop-shadow(0 0 40px rgba(93,202,165,0.15));
    transition: transform 0.5s ease;
  }
  .logomark-hero:hover svg { transform:scale(1.03); }
  .logomark-hero .siren-path { fill:none; stroke:var(--mist); stroke-width:2.5; stroke-linecap:round; stroke-linejoin:round; }
  .logomark-hero .siren-ring { fill:none; stroke:var(--mist); stroke-width:2; opacity:0.6; }
  .logomark-hero .siren-dashed { fill:none; stroke:var(--jade); stroke-width:1.2; opacity:0.4; stroke-dasharray:6 5; }
  .logomark-hero .siren-dot { fill:var(--mist); }
  .logomark-hero .siren-dot-inner { fill:var(--midnight); }

  .construction-diagram {
    display:grid; grid-template-columns:repeat(4, 1fr); gap:1.5rem; width:100%;
  }
  @media (max-width:768px) { .construction-diagram { grid-template-columns:repeat(2, 1fr); } }
  .construct-step {
    background:rgba(255,255,255,0.02); border:1px solid rgba(93,202,165,0.1);
    border-radius:var(--card-radius); padding:1.5rem; text-align:center;
    transition: var(--transition-fast);
  }
  .construct-step:hover {
    transform:translateY(-4px);
    border-color:rgba(93,202,165,0.2);
    box-shadow:0 16px 48px rgba(0,0,0,0.2);
  }
  .construct-num {
    width:32px; height:32px; border-radius:50%; background:var(--forest);
    color:var(--mist); font-size:0.8rem; font-weight:600;
    display:flex; align-items:center; justify-content:center;
    margin:0 auto 1rem;
  }
  .construct-svg {
    width:100px; height:100px; margin:0 auto 1rem;
    display:flex; align-items:center; justify-content:center;
  }
  .construct-svg svg { width:80px; height:80px; overflow:visible; }
  .construct-label { font-size:0.85rem; font-weight:500; color:var(--mist); margin-bottom:0.5rem; }
  .construct-desc { font-size:0.8rem; color:var(--text-tertiary); line-height:1.6; }

  /* ─── COLOR SYSTEM ─── */
  .colors-grid {
    display:grid; grid-template-columns:repeat(5, 1fr); gap:1rem;
  }
  @media (max-width:1024px) { .colors-grid { grid-template-columns:repeat(3, 1fr); } }
  @media (max-width:600px) { .colors-grid { grid-template-columns:1fr 1fr; } }

  .color-swatch {
    border-radius:var(--card-radius); overflow:hidden;
    transition: var(--transition-fast); cursor:pointer;
    transform-origin: center bottom;
  }
  .color-swatch:hover {
    transform: translateY(-6px) scale(1.02);
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
  }
  .color-swatch-top {
    height:180px; position:relative;
    display:flex; align-items:flex-end; padding:1.25rem;
  }
  .color-swatch-info {
    background:rgba(4,52,44,0.85); backdrop-filter:blur(10px);
    padding:1.25rem;
    border-top:1px solid rgba(255,255,255,0.05);
  }
  .color-swatch-name { font-size:1rem; font-weight:500; color:var(--mist); margin-bottom:0.25rem; }
  .color-swatch-hex { font-family:'SF Mono', 'Courier New', monospace; font-size:0.85rem; color:var(--jade); }
  .color-swatch-role { font-size:0.7rem; color:var(--text-tertiary); margin-top:0.5rem; text-transform:uppercase; letter-spacing:0.1em; }

  .swatch-expand {
    transform:scaleX(0); transform-origin:left;
    transition: transform 0.8s cubic-bezier(0.25,0.46,0.45,0.94);
  }
  .swatch-expand.visible { transform:scaleX(1); }

  /* ─── DECISIONS ─── */
  .decisions-list { display:flex; flex-direction:column; gap:1rem; }
  .decision-card {
    display:flex; gap:1.5rem; align-items:flex-start;
    background:rgba(255,255,255,0.02); border:1px solid rgba(93,202,165,0.08);
    border-radius:var(--card-radius); padding:2rem;
    transition: var(--transition-fast);
  }
  .decision-card:hover {
    border-color:rgba(93,202,165,0.15);
    box-shadow:0 12px 40px rgba(0,0,0,0.2);
    transform:translateX(4px);
  }
  .decision-num {
    width:44px; height:44px; border-radius:50%; background:var(--forest);
    color:var(--mist); font-size:1rem; font-weight:600;
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0; margin-top:2px;
  }
  .decision-q { font-size:1.05rem; font-weight:500; color:var(--mist); margin-bottom:0.75rem; }
  .decision-a { font-size:0.92rem; color:var(--text-secondary); line-height:1.75; }
  .decision-tag {
    display:inline-block; font-size:0.65rem; font-weight:500; letter-spacing:0.1em; text-transform:uppercase;
    background:rgba(15,110,86,0.15); color:var(--jade); border-radius:4px;
    padding:0.3rem 0.7rem; margin-top:1rem;
  }
  @media (max-width:600px) {
    .decision-card { flex-direction:column; gap:1rem; }
  }

  /* ─── MOCKUPS ─── */
  .mockups-grid {
    display:grid; grid-template-columns:repeat(4, 1fr); gap:1.25rem;
  }
  @media (max-width:1024px) { .mockups-grid { grid-template-columns:repeat(2, 1fr); } }
  @media (max-width:600px) { .mockups-grid { grid-template-columns:1fr; } }

  .mockup-card {
    background:rgba(255,255,255,0.02); border:1px solid rgba(93,202,165,0.08);
    border-radius:var(--card-radius); overflow:hidden;
    transition: var(--transition-fast);
  }
  .mockup-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 24px 64px rgba(0,0,0,0.3);
    border-color: rgba(93,202,165,0.15);
  }
  .mockup-visual {
    height:200px; display:flex; align-items:center; justify-content:center;
    position:relative; overflow:hidden;
  }
  .mockup-visual svg, .mockup-visual .mock-surface { position:relative; z-index:1; }
  .mockup-info { padding:1.5rem; }
  .mockup-name { font-size:1rem; font-weight:500; color:var(--mist); margin-bottom:0.4rem; }
  .mockup-desc { font-size:0.85rem; color:var(--text-tertiary); line-height:1.6; }

  /* ─── LEARNINGS ─── */
  .learnings-grid {
    display:grid; grid-template-columns:repeat(4, 1fr); gap:1.25rem;
  }
  @media (max-width:1024px) { .learnings-grid { grid-template-columns:repeat(2, 1fr); } }
  @media (max-width:600px) { .learnings-grid { grid-template-columns:1fr; } }

  .learning-card {
    background:rgba(255,255,255,0.02); border:1px solid rgba(93,202,165,0.08);
    border-radius:var(--card-radius); padding:1.75rem;
    border-left:3px solid var(--emerald);
    transition: var(--transition-fast);
  }
  .learning-card:hover {
    transform: translateY(-4px);
    border-color: rgba(93,202,165,0.15);
    box-shadow: 0 16px 48px rgba(0,0,0,0.2);
  }
  .learning-title { font-size:1rem; font-weight:500; color:var(--mist); margin-bottom:0.75rem; }
  .learning-body { font-size:0.88rem; color:var(--text-secondary); line-height:1.7; }

  /* ─── FOOTER ─── */
  .footer {
    background: rgba(0,0,0,0.15);
    border-top: 1px solid rgba(93,202,165,0.08);
    padding: 4rem 1.5rem 3rem;
    margin-top: 4rem;
  }
  .footer-inner {
    max-width:1200px; margin:0 auto;
    display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:2rem;
  }
  .footer-mark { width:48px; height:48px; opacity:0.6; }
  .footer-mark svg { width:100%; height:100%; }
  .footer-brand {
    font-size:0.85rem; font-weight:500; letter-spacing:0.2em; text-transform:uppercase; color:var(--jade);
  }
  .footer-disclaimer {
    font-size:0.75rem; color:var(--text-tertiary); text-align:right;
  }
  @media (max-width:600px) {
    .footer-inner { flex-direction:column; text-align:center; }
    .footer-disclaimer { text-align:center; }
  }

  /* ─── PARALLAX BG FOR BRIEF ─── */
  .brief-bg {
    position:absolute; inset:0; pointer-events:none; overflow:hidden;
  }
  .brief-bg .bg-shape {
    position:absolute; border-radius:50%; filter:blur(100px); opacity:0.06;
    will-change:transform;
  }

  /* ─── SCROLLBAR ─── */
  ::-webkit-scrollbar { width:8px; }
  ::-webkit-scrollbar-track { background:var(--midnight); }
  ::-webkit-scrollbar-thumb { background:var(--forest); border-radius:4px; }
  ::-webkit-scrollbar-thumb:hover { background:var(--emerald); }

  /* ─── STAGGER UTILITIES ─── */
  .stagger-1 { transition-delay:0.1s; }
  .stagger-2 { transition-delay:0.2s; }
  .stagger-3 { transition-delay:0.3s; }
  .stagger-4 { transition-delay:0.4s; }
  .stagger-5 { transition-delay:0.5s; }
  .stagger-6 { transition-delay:0.6s; }

</style>
</head>
<body>

<!-- ═══ PAGE LOAD OVERLAY ═══ -->
<div class="load-overlay" id="loadOverlay" aria-hidden="true">
  <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
    <circle cx="32" cy="32" r="28" stroke="var(--jade)" stroke-width="1.5" opacity="0.3" />
    <path d="M32 4 A28 28 0 0 1 60 32" stroke="var(--mint)" stroke-width="2" stroke-linecap="round">
      <animateTransform attributeName="transform" type="rotate" from="0 32 32" to="360 32 32" dur="1s" repeatCount="indefinite"/>
    </path>
  </svg>
</div>

<!-- ═══ CUSTOM CURSOR ═══ -->
<div class="cursor-dot" id="cursorDot" aria-hidden="true"></div>
<div class="cursor-trail" id="cursorTrail1" aria-hidden="true"></div>
<div class="cursor-trail" id="cursorTrail2" aria-hidden="true"></div>
<div class="cursor-trail" id="cursorTrail3" aria-hidden="true"></div>

<!-- ═══ HERO ═══ -->
<section class="hero snap-section" id="hero" aria-label="Hero">
  <div class="hero-bg"></div>
  <div class="hero-parallax" id="heroParallax">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>

  <div class="hero-content">
    <div class="hero-eyebrow">Portfolio project &mdash; Brand identity redesign &mdash; 2025</div>

    <div class="hero-mark">
      <svg viewBox="-80 -80 160 160" xmlns="http://www.w3.org/2000/svg">
        <circle class="siren-ring" cx="0" cy="0" r="66" />
        <circle class="siren-dashed" cx="0" cy="0" r="52" />
        <path class="siren-path" d="M0,-42 C-28,-30 -36,0 -20,26 C-10,14 -2,0 0,-42Z" />
        <path class="siren-path" d="M0,-42 C28,-30 36,0 20,26 C10,14 2,0 0,-42Z" />
        <path class="siren-path" d="M20,26 C12,42 -12,42 -20,26" />
        <path class="siren-path" d="M-18,-44 C-14,-60 -6,-64 0,-62 C6,-64 14,-60 18,-44" />
        <path class="siren-path" d="M-20,26 C-38,36 -58,28 -60,10" />
        <path class="siren-path" d="M20,26 C38,36 58,28 60,10" />
        <circle class="siren-dot" cx="0" cy="-10" r="4" />
        <circle class="siren-dot-inner" cx="0" cy="-10" r="1.5" />
      </svg>
    </div>

    <h1 class="hero-title">Starbucks<br><span>Rebranded</span></h1>
    <p class="hero-tagline">Coffee. Crafted. Connected.</p>

    <div class="hero-meta">
      <div class="hero-meta-item">
        <div class="hero-meta-label">Type</div>
        <div class="hero-meta-value">Brand identity</div>
      </div>
      <div class="hero-meta-item">
        <div class="hero-meta-label">Scope</div>
        <div class="hero-meta-value">Logo &middot; Color &middot; Type &middot; Mockups</div>
      </div>
      <div class="hero-meta-item">
        <div class="hero-meta-label">Style</div>
        <div class="hero-meta-value">Techy &middot; Modern &middot; Elegant</div>
      </div>
      <div class="hero-meta-item">
        <div class="hero-meta-label">Status</div>
        <div class="hero-meta-value">Concept portfolio piece</div>
      </div>
    </div>
  </div>

  <a href="#brief" class="scroll-indicator" aria-label="Scroll to content">
    <span>Scroll</span>
    <div class="scroll-line"></div>
  </a>
</section>

<!-- ═══ THE BRIEF ═══ -->
<section class="section snap-section" id="brief" aria-label="The brief">
  <div class="brief-bg" id="briefBg">
    <div class="bg-shape" style="width:600px;height:600px;background:var(--emerald);top:-20%;left:-10%;"></div>
    <div class="bg-shape" style="width:500px;height:500px;background:var(--jade);bottom:-15%;right:-5%;"></div>
  </div>

  <div class="section-header reveal">
    <div class="section-eyebrow">01 &mdash; The brief</div>
    <h2 class="section-title">Project overview</h2>
    <p class="section-subtitle">Starbucks is one of the world's most recognised brands &mdash; but its identity was built for a different era. The illustrated siren mark, rooted in 1970s maritime symbolism, sits awkwardly alongside the brand's growing ambition in digital, tech, and premium retail.</p>
  </div>

  <div class="two-col">
    <div class="card card-problem reveal">
      <div class="card-label">The problem</div>
      <div class="card-body">The current mark is intricate, illustrative, and hard to scale. It reads as heritage, not forward-looking. Ornate details clash with minimalist digital UI and disappear at small sizes.</div>
    </div>
    <div class="card card-solution reveal reveal-delay-1">
      <div class="card-label">The solution</div>
      <div class="card-body">Distil the siren into a fluid, curve-based geometric mark &mdash; elegant, scalable, and distinctly modern. Retain green but refine it. Widen the wordmark tracking for premium feel.</div>
    </div>
  </div>
</section>

<!-- ═══ BRAND AUDIT ═══ -->
<section class="section snap-section" id="audit" aria-label="Brand audit">
  <div class="section-header reveal">
    <div class="section-eyebrow">02 &mdash; Brand audit</div>
    <h2 class="section-title">What the current identity gets right and wrong</h2>
  </div>

  <div class="two-col">
    <div class="card card-works reveal">
      <div class="card-label">What works</div>
      <div class="card-body">
        <ul>
          <li>Green brand colour &mdash; deeply embedded in culture</li>
          <li>Circular lock-up &mdash; versatile and strong</li>
          <li>Siren concept &mdash; rich storytelling potential</li>
          <li>Brand recognition &mdash; among highest globally</li>
        </ul>
      </div>
    </div>
    <div class="card card-doesnt reveal reveal-delay-1">
      <div class="card-label">What doesn't</div>
      <div class="card-body">
        <ul>
          <li>Intricate illustration &mdash; illegible below 32px</li>
          <li>Ornate detail &mdash; clashes with digital minimalism</li>
          <li>Dated maritime aesthetic &mdash; misaligned with tech ambitions</li>
          <li>Warm green &mdash; feels casual, not premium</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ═══ CONCEPT DIRECTIONS ═══ -->
<section class="section snap-section" id="directions" aria-label="Concept directions">
  <div class="section-header reveal">
    <div class="section-eyebrow">03 &mdash; Concept directions</div>
    <h2 class="section-title">Six directions explored and scored</h2>
    <p class="section-subtitle">Each direction was evaluated across five criteria. The fluid siren emerged as the clear winner &mdash; honouring heritage while embracing modernity.</p>
  </div>

  <div class="directions-grid">
    <!-- Fluid Siren -->
    <div class="dir-card selected reveal stagger-1">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <path d="M0,-28 C-18,-20 -24,0 -13,17 C-6,9 -1,0 0,-28Z" fill="none" stroke="var(--mint)" stroke-width="1.5" stroke-linejoin="round"/>
          <path d="M0,-28 C18,-20 24,0 13,17 C6,9 1,0 0,-28Z" fill="none" stroke="var(--mint)" stroke-width="1.5" stroke-linejoin="round"/>
          <path d="M13,17 C8,28 -8,28 -13,17" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
          <path d="M-12,-29 C-9,-40 -4,-42 0,-41 C4,-42 9,-40 12,-29" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
          <path d="M-13,17 C-25,24 -38,18 -40,6" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
          <path d="M13,17 C25,24 38,18 40,6" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
          <circle cx="0" cy="-7" r="2.5" fill="var(--mint)"/>
        </svg>
      </div>
      <div class="dir-name">Fluid siren</div>
      <div class="dir-sub">Curves &middot; Crown &middot; Tails</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip half"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip half"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">23<span>/25</span></span></div>
    </div>

    <!-- Monogram S -->
    <div class="dir-card reveal stagger-2">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <path d="M-20,-30 C-5,-40 15,-35 20,-20 C25,-5 10,5 0,0 C-10,-5 -25,5 -20,20 C-15,35 5,40 20,30" fill="none" stroke="var(--mint)" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="dir-name">Monogram S</div>
      <div class="dir-sub">Single continuous stroke</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">17<span>/25</span></span></div>
    </div>

    <!-- Constellation -->
    <div class="dir-card reveal stagger-3">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <circle cx="-15" cy="-20" r="2.5" fill="var(--mint)"/>
          <circle cx="15" cy="-25" r="2" fill="var(--mint)"/>
          <circle cx="-25" cy="10" r="2" fill="var(--mint)"/>
          <circle cx="25" cy="15" r="2.5" fill="var(--mint)"/>
          <circle cx="0" cy="30" r="2" fill="var(--mint)"/>
          <path d="M-15,-20 Q0,-35 15,-25" fill="none" stroke="var(--mint)" stroke-width="1" opacity="0.6"/>
          <path d="M-15,-20 Q-30,0 -25,10" fill="none" stroke="var(--mint)" stroke-width="1" opacity="0.6"/>
          <path d="M15,-25 Q30,-5 25,15" fill="none" stroke="var(--mint)" stroke-width="1" opacity="0.6"/>
          <path d="M-25,10 Q-10,25 0,30" fill="none" stroke="var(--mint)" stroke-width="1" opacity="0.6"/>
          <path d="M25,15 Q10,28 0,30" fill="none" stroke="var(--mint)" stroke-width="1" opacity="0.6"/>
        </svg>
      </div>
      <div class="dir-name">Constellation</div>
      <div class="dir-sub">Stars &middot; Nautical arcs</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">16<span>/25</span></span></div>
    </div>

    <!-- Split Ring -->
    <div class="dir-card reveal stagger-4">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <path d="M0,-42 A42 42 0 0 1 0,42" fill="none" stroke="var(--emerald)" stroke-width="3" stroke-linecap="round"/>
          <path d="M0,42 A42 42 0 0 1 0,-42" fill="none" stroke="var(--jade)" stroke-width="3" stroke-linecap="round"/>
          <circle cx="0" cy="0" r="8" fill="var(--midnight)" stroke="var(--mint)" stroke-width="1.5"/>
          <path d="M-4,0 L4,0 M0,-4 L0,4" stroke="var(--mint)" stroke-width="1"/>
        </svg>
      </div>
      <div class="dir-name">Split ring</div>
      <div class="dir-sub">Hidden S &middot; Dual tone</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">16<span>/25</span></span></div>
    </div>

    <!-- Pure Wordmark -->
    <div class="dir-card reveal stagger-5">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <text x="0" y="-8" text-anchor="middle" fill="var(--mint)" font-size="16" font-family="Inter,sans-serif" font-weight="600" letter-spacing="0.05em">SB</text>
          <text x="0" y="14" text-anchor="middle" fill="var(--jade)" font-size="7" font-family="Inter,sans-serif" font-weight="400" letter-spacing="0.15em">COFFEE</text>
        </svg>
      </div>
      <div class="dir-name">Pure wordmark</div>
      <div class="dir-sub">Typography only</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">15<span>/25</span></span></div>
    </div>

    <!-- Wave Form -->
    <div class="dir-card reveal stagger-6">
      <div class="dir-mark">
        <svg viewBox="-50 -50 100 100">
          <circle cx="0" cy="0" r="42" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.4"/>
          <path d="M-40,-15 Q-20,-25 0,-15 Q20,-5 40,-15" fill="none" stroke="var(--mint)" stroke-width="2.5" stroke-linecap="round"/>
          <path d="M-40,0 Q-20,-10 0,0 Q20,10 40,0" fill="none" stroke="var(--jade)" stroke-width="2.5" stroke-linecap="round"/>
          <path d="M-40,15 Q-20,5 0,15 Q20,25 40,15" fill="none" stroke="var(--emerald)" stroke-width="2.5" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="dir-name">Wave form</div>
      <div class="dir-sub">Horizontal bands &middot; Liquid</div>
      <div class="dir-scores">
        <div class="dir-score-row"><span class="dir-score-label">Scalability</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Brand equity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Modernity</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Versatility</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip on"></div><div class="pip"></div></div></div>
        <div class="dir-score-row"><span class="dir-score-label">Distinctive</span><div class="dir-score-pips"><div class="pip on"></div><div class="pip on"></div><div class="pip"></div><div class="pip"></div><div class="pip"></div></div></div>
      </div>
      <div class="dir-total"><span class="dir-total-label">Total</span><span class="dir-total-value">14<span>/25</span></span></div>
    </div>
  </div>
</section>

<!-- ═══ THE LOGOMARK ═══ -->
<section class="section snap-section" id="logomark" aria-label="The logomark">
  <div class="section-header reveal">
    <div class="section-eyebrow">04 &mdash; The logomark</div>
    <h2 class="section-title">Fluid siren &mdash; the final mark</h2>
    <p class="section-subtitle">A geometric distillation of the siren into seven strokes. Every curve has purpose. Every gap is considered.</p>
  </div>

  <div class="logomark-display">
    <div class="logomark-hero reveal">
      <svg viewBox="-80 -80 160 160" xmlns="http://www.w3.org/2000/svg">
        <circle class="siren-ring" cx="0" cy="0" r="66" />
        <circle class="siren-dashed" cx="0" cy="0" r="52" />
        <path class="siren-path" d="M0,-42 C-28,-30 -36,0 -20,26 C-10,14 -2,0 0,-42Z" />
        <path class="siren-path" d="M0,-42 C28,-30 36,0 20,26 C10,14 2,0 0,-42Z" />
        <path class="siren-path" d="M20,26 C12,42 -12,42 -20,26" />
        <path class="siren-path" d="M-18,-44 C-14,-60 -6,-64 0,-62 C6,-64 14,-60 18,-44" />
        <path class="siren-path" d="M-20,26 C-38,36 -58,28 -60,10" />
        <path class="siren-path" d="M20,26 C38,36 58,28 60,10" />
        <circle class="siren-dot" cx="0" cy="-10" r="4" />
        <circle class="siren-dot-inner" cx="0" cy="-10" r="1.5" />
      </svg>
    </div>

    <div class="construction-diagram">
      <div class="construct-step reveal stagger-1">
        <div class="construct-num">1</div>
        <div class="construct-svg">
          <svg viewBox="-45 -45 90 90">
            <circle cx="0" cy="0" r="40" fill="none" stroke="var(--mint)" stroke-width="2" opacity="0.8"/>
            <circle cx="0" cy="0" r="31" fill="none" stroke="var(--jade)" stroke-width="1" opacity="0.4" stroke-dasharray="4 4"/>
          </svg>
        </div>
        <div class="construct-label">Ring</div>
        <div class="construct-desc">Outer circle + dashed inner ring create the lock-up structure and breathing room</div>
      </div>
      <div class="construct-step reveal stagger-2">
        <div class="construct-num">2</div>
        <div class="construct-svg">
          <svg viewBox="-45 -45 90 90">
            <circle cx="0" cy="0" r="40" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.3"/>
            <path d="M0,-26 C-17,-18 -22,0 -12,16 C-6,8 -1,0 0,-26Z" fill="none" stroke="var(--mint)" stroke-width="2" stroke-linejoin="round"/>
            <path d="M0,-26 C17,-18 22,0 12,16 C6,8 1,0 0,-26Z" fill="none" stroke="var(--mint)" stroke-width="2" stroke-linejoin="round"/>
            <path d="M12,16 C7,26 -7,26 -12,16" fill="none" stroke="var(--mint)" stroke-width="2"/>
          </svg>
        </div>
        <div class="construct-label">Body</div>
        <div class="construct-desc">Two mirrored leaf curves form the siren's figure with elegant symmetry</div>
      </div>
      <div class="construct-step reveal stagger-3">
        <div class="construct-num">3</div>
        <div class="construct-svg">
          <svg viewBox="-45 -45 90 90">
            <circle cx="0" cy="0" r="40" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.3"/>
            <path d="M-12,-27 C-9,-38 -4,-40 0,-39 C4,-40 9,-38 12,-27" fill="none" stroke="var(--mint)" stroke-width="2.5" stroke-linecap="round"/>
          </svg>
        </div>
        <div class="construct-label">Crown</div>
        <div class="construct-desc">Single arc at the top &mdash; the most culturally embedded siren detail</div>
      </div>
      <div class="construct-step reveal stagger-4">
        <div class="construct-num">4</div>
        <div class="construct-svg">
          <svg viewBox="-45 -45 90 90">
            <circle cx="0" cy="0" r="40" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.3"/>
            <path d="M-12,16 C-23,23 -36,17 -38,6" fill="none" stroke="var(--mint)" stroke-width="2" stroke-linecap="round"/>
            <path d="M12,16 C23,23 36,17 38,6" fill="none" stroke="var(--mint)" stroke-width="2" stroke-linecap="round"/>
            <circle cx="0" cy="-6" r="2.5" fill="var(--mint)"/>
          </svg>
        </div>
        <div class="construct-label">Tails</div>
        <div class="construct-desc">Sweeping curves activate the outer ring and reinforce fluid balance</div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ COLOR SYSTEM ═══ -->
<section class="section snap-section" id="colors" aria-label="Color system">
  <div class="section-header reveal">
    <div class="section-eyebrow">05 &mdash; Color system</div>
    <h2 class="section-title">Five-stop palette</h2>
    <p class="section-subtitle">From midnight depths to misty surfaces. Each tone serves a distinct role across digital, print, and environmental applications.</p>
  </div>

  <div class="colors-grid">
    <div class="color-swatch swatch-expand reveal stagger-1" style="background:var(--midnight);">
      <div class="color-swatch-top" style="background:var(--midnight);">
        <svg viewBox="0 0 100 40" style="width:60px;opacity:0.15;">
          <path d="M0,20 Q25,5 50,20 Q75,35 100,20" fill="none" stroke="var(--jade)" stroke-width="2"/>
        </svg>
      </div>
      <div class="color-swatch-info">
        <div class="color-swatch-name">Midnight</div>
        <div class="color-swatch-hex">#04342C</div>
        <div class="color-swatch-role">Primary background</div>
      </div>
    </div>
    <div class="color-swatch swatch-expand reveal stagger-2" style="background:var(--forest);">
      <div class="color-swatch-top" style="background:var(--forest);">
        <svg viewBox="0 0 100 40" style="width:60px;opacity:0.2;">
          <path d="M0,20 Q25,5 50,20 Q75,35 100,20" fill="none" stroke="var(--mint)" stroke-width="2"/>
        </svg>
      </div>
      <div class="color-swatch-info">
        <div class="color-swatch-name">Forest</div>
        <div class="color-swatch-hex">#0F6E56</div>
        <div class="color-swatch-role">Primary brand green</div>
      </div>
    </div>
    <div class="color-swatch swatch-expand reveal stagger-3" style="background:var(--emerald);">
      <div class="color-swatch-top" style="background:var(--emerald);">
        <svg viewBox="0 0 100 40" style="width:60px;opacity:0.25;">
          <path d="M0,20 Q25,5 50,20 Q75,35 100,20" fill="none" stroke="var(--midnight)" stroke-width="2"/>
        </svg>
      </div>
      <div class="color-swatch-info">
        <div class="color-swatch-name">Emerald</div>
        <div class="color-swatch-hex">#1D9E75</div>
        <div class="color-swatch-role">Accent &amp; CTAs</div>
      </div>
    </div>
    <div class="color-swatch swatch-expand reveal stagger-4" style="background:var(--jade);">
      <div class="color-swatch-top" style="background:var(--jade);">
        <svg viewBox="0 0 100 40" style="width:60px;opacity:0.25;">
          <path d="M0,20 Q25,5 50,20 Q75,35 100,20" fill="none" stroke="var(--midnight)" stroke-width="2"/>
        </svg>
      </div>
      <div class="color-swatch-info" style="background:rgba(225,245,238,0.9);">
        <div class="color-swatch-name" style="color:var(--midnight);">Jade</div>
        <div class="color-swatch-hex" style="color:var(--forest);">#5DCAA5</div>
        <div class="color-swatch-role" style="color:var(--text-secondary);">Supporting accent</div>
      </div>
    </div>
    <div class="color-swatch swatch-expand reveal stagger-5" style="background:var(--mist);">
      <div class="color-swatch-top" style="background:var(--mist);">
        <svg viewBox="0 0 100 40" style="width:60px;opacity:0.2;">
          <path d="M0,20 Q25,5 50,20 Q75,35 100,20" fill="none" stroke="var(--forest)" stroke-width="2"/>
        </svg>
      </div>
      <div class="color-swatch-info" style="background:rgba(4,52,44,0.9);">
        <div class="color-swatch-name" style="color:var(--mist);">Mist</div>
        <div class="color-swatch-hex" style="color:var(--jade);">#E1F5EE</div>
        <div class="color-swatch-role" style="color:var(--text-tertiary);">Surface &amp; type</div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ DESIGN DECISIONS ═══ -->
<section class="section snap-section" id="decisions" aria-label="Design decisions">
  <div class="section-header reveal">
    <div class="section-eyebrow">06 &mdash; Reverse engineering</div>
    <h2 class="section-title">Why each decision was made</h2>
    <p class="section-subtitle">Every curve, colour, and spacing choice was interrogated. Here's the rationale behind the five most consequential decisions.</p>
  </div>

  <div class="decisions-list">
    <div class="decision-card reveal stagger-1">
      <div class="decision-num">1</div>
      <div>
        <div class="decision-q">Why curves instead of geometry?</div>
        <div class="decision-a">Geometric marks read as tech but feel cold. The siren is inherently fluid &mdash; she's a figure, not a structure. Curves honour the brand's origin while achieving the modern simplicity the brief required. They also scale better at small sizes because they have fewer points of detail.</div>
        <span class="decision-tag">Logo rationale</span>
      </div>
    </div>
    <div class="decision-card reveal stagger-2">
      <div class="decision-num">2</div>
      <div>
        <div class="decision-q">Why retain green? Why Forest (#0F6E56) specifically?</div>
        <div class="decision-a">Green is Starbucks's strongest asset &mdash; discarding it would erase decades of brand recognition. The specific shade was darkened from the current bright green to a deep forest tone, which reads as more premium, more sophisticated, and contrasts better with white surfaces in digital UI.</div>
        <span class="decision-tag">Color rationale</span>
      </div>
    </div>
    <div class="decision-card reveal stagger-3">
      <div class="decision-num">3</div>
      <div>
        <div class="decision-q">Why wide letter-spacing on the wordmark?</div>
        <div class="decision-a">Tight tracking reads as approachable and casual &mdash; wide tracking reads as architectural and premium. Luxury brands (C&eacute;line, Bottega Veneta) use extreme tracking for this reason. For a brand repositioning toward quality and modernity, it signals intent without changing the typeface.</div>
        <span class="decision-tag">Typography rationale</span>
      </div>
    </div>
    <div class="decision-card reveal stagger-4">
      <div class="decision-num">4</div>
      <div>
        <div class="decision-q">Why keep the crown arc on the mark?</div>
        <div class="decision-a">The siren's crown is the most culturally embedded detail &mdash; it's what makes her recognisable even in abstraction. Reducing it to a single arc at the top of the mark preserves that reading without requiring any illustration. It's a direct visual callback that rewards familiarity.</div>
        <span class="decision-tag">Logo rationale</span>
      </div>
    </div>
    <div class="decision-card reveal stagger-5">
      <div class="decision-num">5</div>
      <div>
        <div class="decision-q">Why add the sweeping tail curves?</div>
        <div class="decision-a">The tails activate the outer ring and reinforce symmetry and balance. They're the most "siren-like" element &mdash; the figure's form disappearing into the water &mdash; abstracted to two single strokes.</div>
        <span class="decision-tag">Logo rationale</span>
      </div>
    </div>
  </div>
</section>

<!-- ═══ BRAND APPLICATIONS ═══ -->
<section class="section snap-section" id="applications" aria-label="Brand applications">
  <div class="section-header reveal">
    <div class="section-eyebrow">07 &mdash; Brand applications</div>
    <h2 class="section-title">Mark tested across four touchpoints</h2>
    <p class="section-subtitle">The identity must perform everywhere the brand lives &mdash; from a 12mm cup sleeve to a 110px app icon.</p>
  </div>

  <div class="mockups-grid">
    <div class="mockup-card reveal stagger-1">
      <div class="mockup-visual" style="background:linear-gradient(135deg, #062923 0%, #0A3A30 100%);">
        <div style="width:90px;height:140px;background:linear-gradient(180deg, #0F2E26 0%, #062923 100%);border-radius:12px;display:flex;align-items:center;justify-content:center;box-shadow:0 8px 32px rgba(0,0,0,0.4);">
          <svg viewBox="-45 -45 90 90" width="36" height="36">
            <circle cx="0" cy="0" r="38" fill="none" stroke="var(--mist)" stroke-width="1.5" opacity="0.5"/>
            <path d="M0,-24 C-16,-17 -21,0 -11,15 C-5,8 -1,0 0,-24Z" fill="none" stroke="var(--mist)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M0,-24 C16,-17 21,0 11,15 C5,8 1,0 0,-24Z" fill="none" stroke="var(--mist)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M11,15 C6,24 -6,24 -11,15" fill="none" stroke="var(--mist)" stroke-width="1.5"/>
            <path d="M-10,-25 C-8,-34 -4,-36 0,-35 C4,-36 8,-34 10,-25" fill="none" stroke="var(--mist)" stroke-width="1.5"/>
            <path d="M-11,15 C-22,21 -33,16 -35,6" fill="none" stroke="var(--mist)" stroke-width="1.5"/>
            <path d="M11,15 C22,21 33,16 35,6" fill="none" stroke="var(--mist)" stroke-width="1.5"/>
            <circle cx="0" cy="-6" r="2.5" fill="var(--mist)"/>
          </svg>
        </div>
      </div>
      <div class="mockup-info">
        <div class="mockup-name">Cup sleeve</div>
        <div class="mockup-desc">Mark on dark sleeve band. Renders at ~12mm diameter. All curves hold cleanly.</div>
      </div>
    </div>

    <div class="mockup-card reveal stagger-2">
      <div class="mockup-visual" style="background:var(--forest);">
        <div style="width:110px;height:110px;background:linear-gradient(145deg, #0F6E56, #0A5845);border-radius:24px;display:flex;align-items:center;justify-content:center;box-shadow:0 8px 32px rgba(0,0,0,0.3);">
          <svg viewBox="-45 -45 90 90" width="72" height="72">
            <circle cx="0" cy="0" r="38" fill="none" stroke="var(--mist)" stroke-width="2" opacity="0.6"/>
            <path d="M0,-24 C-16,-17 -21,0 -11,15 C-5,8 -1,0 0,-24Z" fill="none" stroke="var(--mist)" stroke-width="2" stroke-linejoin="round"/>
            <path d="M0,-24 C16,-17 21,0 11,15 C5,8 1,0 0,-24Z" fill="none" stroke="var(--mist)" stroke-width="2" stroke-linejoin="round"/>
            <path d="M11,15 C6,24 -6,24 -11,15" fill="none" stroke="var(--mist)" stroke-width="2"/>
            <path d="M-10,-25 C-8,-34 -4,-36 0,-35 C4,-36 8,-34 10,-25" fill="none" stroke="var(--mist)" stroke-width="2"/>
            <path d="M-11,15 C-22,21 -33,16 -35,6" fill="none" stroke="var(--mist)" stroke-width="2"/>
            <path d="M11,15 C22,21 33,16 35,6" fill="none" stroke="var(--mist)" stroke-width="2"/>
            <circle cx="0" cy="-6" r="2.5" fill="var(--mist)"/>
          </svg>
        </div>
      </div>
      <div class="mockup-info">
        <div class="mockup-name">App icon</div>
        <div class="mockup-desc">110&times;110px rounded rect, Forest green background. Mark at ~80px &mdash; strong at glance.</div>
      </div>
    </div>

    <div class="mockup-card reveal stagger-3">
      <div class="mockup-visual" style="background:var(--midnight);">
        <div style="width:160px;height:100px;background:linear-gradient(145deg, #062923, #0A3A30);border-radius:8px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;box-shadow:0 8px 32px rgba(0,0,0,0.4);padding:12px;">
          <svg viewBox="-45 -45 90 90" width="24" height="24">
            <circle cx="0" cy="0" r="38" fill="none" stroke="var(--mint)" stroke-width="1.5" opacity="0.5"/>
            <path d="M0,-24 C-16,-17 -21,0 -11,15 C-5,8 -1,0 0,-24Z" fill="none" stroke="var(--mint)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M0,-24 C16,-17 21,0 11,15 C5,8 1,0 0,-24Z" fill="none" stroke="var(--mint)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M11,15 C6,24 -6,24 -11,15" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
            <path d="M-10,-25 C-8,-34 -4,-36 0,-35 C4,-36 8,-34 10,-25" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
            <path d="M-11,15 C-22,21 -33,16 -35,6" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
            <path d="M11,15 C22,21 33,16 35,6" fill="none" stroke="var(--mint)" stroke-width="1.5"/>
            <circle cx="0" cy="-6" r="2.5" fill="var(--mint)"/>
          </svg>
          <div style="font-size:7px;font-weight:600;letter-spacing:0.2em;text-transform:uppercase;color:var(--mist);text-align:center;">STARBUCKS</div>
          <div style="font-size:5px;color:var(--jade);text-align:center;letter-spacing:0.05em;">jane.doe@starbucks.com</div>
        </div>
      </div>
      <div class="mockup-info">
        <div class="mockup-name">Business card</div>
        <div class="mockup-desc">Midnight background, mark at 26px. Wordmark in wide-tracked caps. Contact details in Jade.</div>
      </div>
    </div>

    <div class="mockup-card reveal stagger-4">
      <div class="mockup-visual" style="background:var(--mist);">
        <div style="width:90px;height:130px;background:#fff;border-radius:6px;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 16px rgba(0,0,0,0.1);position:relative;">
          <svg viewBox="-45 -45 90 90" width="40" height="40">
            <circle cx="0" cy="0" r="38" fill="none" stroke="var(--forest)" stroke-width="1.5" opacity="0.6"/>
            <path d="M0,-24 C-16,-17 -21,0 -11,15 C-5,8 -1,0 0,-24Z" fill="none" stroke="var(--forest)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M0,-24 C16,-17 21,0 11,15 C5,8 1,0 0,-24Z" fill="none" stroke="var(--forest)" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M11,15 C6,24 -6,24 -11,15" fill="none" stroke="var(--forest)" stroke-width="1.5"/>
            <path d="M-10,-25 C-8,-34 -4,-36 0,-35 C4,-36 8,-34 10,-25" fill="none" stroke="var(--forest)" stroke-width="1.5"/>
            <path d="M-11,15 C-22,21 -33,16 -35,6" fill="none" stroke="var(--forest)" stroke-width="1.5"/>
            <path d="M11,15 C22,21 33,16 35,6" fill="none" stroke="var(--forest)" stroke-width="1.5"/>
            <circle cx="0" cy="-6" r="2.5" fill="var(--forest)"/>
          </svg>
          <div style="position:absolute;bottom:12px;font-size:5px;font-weight:600;letter-spacing:0.15em;text-transform:uppercase;color:var(--forest);">STARBUCKS</div>
        </div>
      </div>
      <div class="mockup-info">
        <div class="mockup-name">Hang tag</div>
        <div class="mockup-desc">Mist surface, Forest mark. Works reversed &mdash; demonstrates versatility across surfaces.</div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ KEY LEARNINGS ═══ -->
<section class="section snap-section" id="learnings" aria-label="Key learnings">
  <div class="section-header reveal">
    <div class="section-eyebrow">08 &mdash; Learnings</div>
    <h2 class="section-title">Key takeaways from the project</h2>
  </div>

  <div class="learnings-grid">
    <div class="learning-card reveal stagger-1">
      <div class="learning-title">Constraints are generative</div>
      <div class="learning-body">Limiting to curves-only forced more interesting solutions than open exploration would have.</div>
    </div>
    <div class="learning-card reveal stagger-2">
      <div class="learning-title">Reject early, commit late</div>
      <div class="learning-body">The geometric direction was scrapped fast. That decision freed up time to refine the fluid mark properly.</div>
    </div>
    <div class="learning-card reveal stagger-3">
      <div class="learning-title">Test at every size</div>
      <div class="learning-body">The mark only succeeded when it held at 16px favicon and 200px display equally well.</div>
    </div>
    <div class="learning-card reveal stagger-4">
      <div class="learning-title">Document the "no"s</div>
      <div class="learning-body">Showing rejected directions is as important as showing the final &mdash; it proves the thinking was thorough.</div>
    </div>
  </div>
</section>

<!-- ═══ FOOTER ═══ -->
<footer class="footer" id="footer" aria-label="Footer">
  <div class="footer-inner">
    <div style="display:flex;align-items:center;gap:1.5rem;">
      <div class="footer-mark">
        <svg viewBox="-45 -45 90 90" xmlns="http://www.w3.org/2000/svg">
          <circle cx="0" cy="0" r="38" fill="none" stroke="var(--jade)" stroke-width="1.5" opacity="0.4"/>
          <path d="M0,-24 C-16,-17 -21,0 -11,15 C-5,8 -1,0 0,-24Z" fill="none" stroke="var(--jade)" stroke-width="1.5" stroke-linejoin="round"/>
          <path d="M0,-24 C16,-17 21,0 11,15 C5,8 1,0 0,-24Z" fill="none" stroke="var(--jade)" stroke-width="1.5" stroke-linejoin="round"/>
          <path d="M11,15 C6,24 -6,24 -11,15" fill="none" stroke="var(--jade)" stroke-width="1.5"/>
          <path d="M-10,-25 C-8,-34 -4,-36 0,-35 C4,-36 8,-34 10,-25" fill="none" stroke="var(--jade)" stroke-width="1.5"/>
          <path d="M-11,15 C-22,21 -33,16 -35,6" fill="none" stroke="var(--jade)" stroke-width="1.5"/>
          <path d="M11,15 C22,21 33,16 35,6" fill="none" stroke="var(--jade)" stroke-width="1.5"/>
          <circle cx="0" cy="-6" r="2.5" fill="var(--jade)"/>
        </svg>
      </div>
      <div class="footer-brand">Starbucks &mdash; Rebranded</div>
    </div>
    <div class="footer-disclaimer">
      Concept project &middot; Not affiliated with Starbucks Corporation &middot; Portfolio use only &middot; 2025
    </div>
  </div>
</footer>

<script>
(function() {
  'use strict';

  /* ─── PAGE LOAD FADE OUT ─── */
  window.addEventListener('load', function() {
    setTimeout(function() {
      document.getElementById('loadOverlay').classList.add('dissolve');
    }, 400);
  });

  /* ─── CUSTOM CURSOR ─── */
  var dot = document.getElementById('cursorDot');
  var t1 = document.getElementById('cursorTrail1');
  var t2 = document.getElementById('cursorTrail2');
  var t3 = document.getElementById('cursorTrail3');
  var mouseX = 0, mouseY = 0;
  var dotX = 0, dotY = 0;
  var t1x = 0, t1y = 0, t2x = 0, t2y = 0, t3x = 0, t3y = 0;

  document.addEventListener('mousemove', function(e) {
    mouseX = e.clientX;
    mouseY = e.clientY;
  });

  function animateCursor() {
    dotX += (mouseX - dotX) * 0.2;
    dotY += (mouseY - dotY) * 0.2;
    t1x += (mouseX - t1x) * 0.14;
    t1y += (mouseY - t1y) * 0.14;
    t2x += (mouseX - t2x) * 0.09;
    t2y += (mouseY - t2y) * 0.09;
    t3x += (mouseX - t3x) * 0.05;
    t3y += (mouseY - t3y) * 0.05;

    dot.style.left = dotX + 'px'; dot.style.top = dotY + 'px';
    t1.style.left = t1x + 'px'; t1.style.top = t1y + 'px';
    t2.style.left = t2x + 'px'; t2.style.top = t2y + 'px';
    t3.style.left = t3x + 'px'; t3.style.top = t3y + 'px';

    requestAnimationFrame(animateCursor);
  }
  animateCursor();

  /* Hover cursor effect */
  var hoverTargets = document.querySelectorAll('a, button, .card, .dir-card, .mockup-card, .learning-card, .color-swatch, .decision-card, .construct-step');
  hoverTargets.forEach(function(el) {
    el.addEventListener('mouseenter', function() {
      dot.style.width = '24px'; dot.style.height = '24px';
      dot.style.background = 'var(--mint)';
    });
    el.addEventListener('mouseleave', function() {
      dot.style.width = '12px'; dot.style.height = '12px';
      dot.style.background = 'var(--emerald)';
    });
  });

  /* ─── INTERSECTION OBSERVER FOR REVEALS ─── */
  var revealObserver = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry) {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        if (entry.target.classList.contains('swatch-expand')) {
          entry.target.classList.add('visible');
        }
      }
    });
  }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });

  document.querySelectorAll('.reveal').forEach(function(el) {
    revealObserver.observe(el);
  });

  /* ─── PARALLAX ─── */
  var heroParallax = document.getElementById('heroParallax');
  var briefBg = document.getElementById('briefBg');

  function handleParallax() {
    var scrollY = window.scrollY;
    if (heroParallax) {
      heroParallax.style.transform = 'translateY(' + (scrollY * 0.15) + 'px)';
    }
    if (briefBg) {
      var briefShapes = briefBg.querySelectorAll('.bg-shape');
      briefShapes.forEach(function(shape, i) {
        var factor = (i % 2 === 0) ? 0.08 : -0.05;
        shape.style.transform = 'translateY(' + (scrollY * factor) + 'px)';
      });
    }
  }

  var ticking = false;
  window.addEventListener('scroll', function() {
    if (!ticking) {
      requestAnimationFrame(function() {
        handleParallax();
        ticking = false;
      });
      ticking = true;
    }
  });

  /* ─── SMOOTH SCROLL FOR ANCHORS ─── */
  document.querySelectorAll('a[href^="#"]').forEach(function(anchor) {
    anchor.addEventListener('click', function(e) {
      e.preventDefault();
      var target = document.querySelector(this.getAttribute('href'));
      if (target) {
        target.scrollIntoView({ behavior: 'smooth' });
      }
    });
  });

})();
</script>

</body>
</html>
    
