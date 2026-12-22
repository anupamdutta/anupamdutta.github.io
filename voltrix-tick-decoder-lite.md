---
layout: page
title: Voltrix Tick Decoder Lite - Unified Suite
permalink: /voltrix-tick-decoder-lite/
image: /assets/voltrix_hero.png
description: Institutional-grade real-time CVD orderflow, level-wise Footprint, L2 Market Depth, and Black-76 Straddle Analytics for Zerodha Kite (227+ NFO, BFO and MCX instruments) and Delta Exchange India in one Windows desktop suite.
---

<style>
.vx{--bd:rgba(148,163,184,.2);--bd-hi:rgba(56,189,248,.42);--ac:#38bdf8;--ac2:#7dd3fc;--gn:#22c55e;--am:#fbbf24;--tx:#cbd5e1;--mu:#94a3b8;--bg-card:rgba(15,23,42,.72);color:var(--tx);line-height:1.68}
.vx *{box-sizing:border-box}

/* Hero Banner */
.vx .vx-hero{border:1px solid rgba(56,189,248,.34);border-radius:14px;background:linear-gradient(155deg,rgba(14,165,233,.09),rgba(15,23,42,.95) 55%);overflow:hidden;box-shadow:0 14px 40px rgba(2,6,23,.55);margin-bottom:18px}
.vx .vx-hero-img{width:100%;height:auto;display:block;border-bottom:1px solid rgba(56,189,248,.22)}
.vx .vx-hero-body{padding:24px 28px 28px}
.vx .vx-badges{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.vx .vx-badge{font:600 11px/1 ui-monospace,Consolas,monospace;letter-spacing:.06em;padding:6px 11px;border-radius:999px;border:1px solid;text-transform:uppercase}
.vx .vx-b1{color:#38bdf8;border-color:rgba(56,189,248,.55);background:rgba(56,189,248,.12)}
.vx .vx-b2{color:#4ade80;border-color:rgba(34,197,94,.5);background:rgba(34,197,94,.1)}
.vx .vx-b3{color:#fbbf24;border-color:rgba(245,158,11,.5);background:rgba(251,191,36,.08)}
.vx .vx-b4{color:#c084fc;border-color:rgba(168,85,247,.5);background:rgba(168,85,247,.1)}
.vx .vx-lead{font-size:16.5px;color:#e2e8f0;margin:0 0 10px;line-height:1.65}
.vx .vx-sublead{font-size:14.5px;color:var(--mu);margin:0}
.vx .vx-cta{margin-top:22px;display:flex;gap:12px;flex-wrap:wrap;align-items:center}
.vx .vx-btn{display:inline-flex;align-items:center;gap:8px;padding:11px 22px;border-radius:8px;font-weight:600;font-size:14px;text-decoration:none;transition:transform .15s,box-shadow .15s,border-color .15s}
.vx .vx-btn:hover{transform:translateY(-1px)}
.vx .vx-btn-p{background:linear-gradient(135deg,#16a34a,#15803d);color:#fff !important;box-shadow:0 6px 20px rgba(34,197,94,.32)}
.vx .vx-btn-p:hover{box-shadow:0 8px 24px rgba(34,197,94,.45)}
.vx .vx-btn-s{border:1px solid rgba(56,189,248,.5);color:var(--ac) !important;background:rgba(56,189,248,.07)}
.vx .vx-btn-g{border:1px solid var(--bd);color:#e2e8f0 !important;background:rgba(15,23,42,.5)}

/* KPI Strip */
.vx .vx-kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin:0 0 34px}
.vx .vx-kpi{border:1px solid var(--bd);border-radius:10px;padding:15px 16px;background:var(--bg-card)}
.vx .vx-kpi b{display:block;font:700 20px/1.2 ui-monospace,Consolas,monospace;color:#f8fafc;margin-bottom:4px}
.vx .vx-kpi span{display:block;font-size:12px;color:var(--mu);letter-spacing:.02em}

/* Section Headings */
.vx h2{margin:40px 0 10px;font-size:21px;color:#f8fafc;border-bottom:1px solid var(--bd);padding-bottom:9px;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.vx .vx-sec-intro{margin:0 0 18px;font-size:14.5px;color:var(--mu)}
.vx .vx-tag{font:700 10px/1 ui-monospace,Consolas,monospace;letter-spacing:.08em;padding:4px 8px;border-radius:5px;text-transform:uppercase}
.vx .vx-tag-pri{color:#070b14;background:#38bdf8}
.vx .vx-tag-sec{color:#fbbf24;border:1px solid rgba(245,158,11,.5);background:rgba(245,158,11,.1)}

/* Module Feature Cards */
.vx .vx-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.vx .vx-card{border:1px solid var(--bd);border-radius:12px;padding:20px 22px;background:linear-gradient(180deg,rgba(15,23,42,.82),rgba(10,16,30,.92));transition:border-color .18s,transform .18s}
.vx .vx-card:hover{border-color:var(--bd-hi);transform:translateY(-2px)}
.vx .vx-card-eyebrow{font:700 11px/1 ui-monospace,Consolas,monospace;letter-spacing:.1em;text-transform:uppercase;color:var(--ac);margin-bottom:8px}
.vx .vx-card h3{margin:0 0 8px;font-size:17px;color:#f8fafc;line-height:1.3}
.vx .vx-card-desc{margin:0 0 12px;font-size:13.8px;color:#cbd5e1}
.vx .vx-card ul{margin:0;padding:0;list-style:none}
.vx .vx-card li{position:relative;padding-left:15px;font-size:13.2px;color:var(--mu);margin:6px 0 0;line-height:1.5}
.vx .vx-card li:before{content:"";position:absolute;left:0;top:8px;width:5px;height:5px;border-radius:50%;background:var(--ac)}

/* Tables */
.vx .vx-tw{overflow-x:auto;border:1px solid var(--bd);border-radius:11px;background:rgba(10,16,30,.68)}
.vx table{width:100%;border-collapse:collapse;font-size:14px;margin:0}
.vx th{background:rgba(56,189,248,.1);color:var(--ac);text-align:left;font-size:11.5px;letter-spacing:.08em;text-transform:uppercase;padding:12px 16px;border-bottom:1px solid var(--bd)}
.vx td{padding:13px 16px;vertical-align:top;border-bottom:1px solid var(--bd);color:#e2e8f0 !important;background:transparent}
.vx td *{color:inherit}
.vx td code{color:#7dd3fc !important;font-size:12.5px}
.vx tr:last-child td{border-bottom:0}
.vx tbody tr:nth-child(even){background:rgba(148,163,184,.04)}
.vx tbody tr:hover{background:rgba(56,189,248,.06)}
.vx td:first-child{font-weight:600;color:#ffffff !important;white-space:nowrap}

/* Command Center Showcase */
.vx .vx-shot{border:1px solid var(--bd);border-radius:12px;padding:16px;background:var(--bg-card)}
.vx .vx-shot-hd{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px;flex-wrap:wrap}
.vx .vx-shot-hd span{font:700 11.5px ui-monospace,Consolas,monospace;letter-spacing:.07em;text-transform:uppercase;color:var(--ac)}
.vx .vx-shot-hd small{font:500 11.5px ui-monospace,Consolas,monospace;color:var(--mu)}
.vx .vx-shot img{width:100%;display:block;border-radius:8px;border:1px solid #1e2d47;cursor:zoom-in;transition:opacity .15s}
.vx .vx-shot img:hover{opacity:.92}
.vx .vx-shot p{font-size:13.8px;color:var(--mu);margin:12px 2px 0}

/* Kite Screenshots Slideshow (isolated vx- classes) */
.vx .vx-carousel{position:relative;display:block;border:1px solid rgba(56,189,248,.38);border-radius:12px;background:rgba(10,16,30,.94);overflow:hidden;margin:0;box-shadow:0 12px 34px rgba(2,6,23,.45)}
.vx .vx-carousel-hd{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:11px 16px;border-bottom:1px solid var(--bd);background:rgba(15,23,42,.92);flex-wrap:wrap}
.vx .vx-carousel-title{font:700 12px ui-monospace,Consolas,monospace;letter-spacing:.07em;text-transform:uppercase;color:#38bdf8}
.vx .vx-carousel-meta{display:flex;align-items:center;gap:14px;font:600 11.5px ui-monospace,Consolas,monospace;color:var(--mu)}
.vx .vx-carousel-stage{position:relative;background:#070b14;overflow:hidden;height:min(70vh,660px)}
.vx .vx-slide{position:absolute;inset:0;opacity:0;pointer-events:none;transition:opacity .35s ease;display:flex;align-items:center;justify-content:center;padding:10px}
.vx .vx-slide.active{opacity:1;pointer-events:auto}
.vx .vx-slide img{width:100%;height:100%;object-fit:contain;display:block;cursor:zoom-in}
.vx .vx-snav{position:absolute;top:50%;transform:translateY(-50%);z-index:4;width:40px;height:40px;border-radius:999px;border:1px solid rgba(148,163,184,.35);background:rgba(7,11,20,.84);color:#f8fafc;font-size:22px;line-height:1;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:border-color .15s,background .15s}
.vx .vx-snav:hover{background:rgba(56,189,248,.22);border-color:#38bdf8}
.vx .vx-snav.prev{left:12px}
.vx .vx-snav.next{right:12px}
.vx .vx-carousel-cap{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:13px 16px;border-top:1px solid var(--bd);flex-wrap:wrap;background:rgba(10,16,30,.96)}
.vx .vx-carousel-cap p{margin:0;font-size:13.8px;color:#e2e8f0;max-width:82%}
.vx .vx-carousel-cap p b{color:#7dd3fc}
.vx .vx-dots{display:flex;gap:7px;align-items:center}
.vx .vx-dot{width:9px;height:9px;border-radius:999px;border:0;padding:0;background:rgba(148,163,184,.35);cursor:pointer;transition:all .2s}
.vx .vx-dot.active{width:24px;background:#38bdf8}
.vx .vx-thumbs{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:8px;padding:10px 14px 14px;background:rgba(7,11,20,.78);border-top:1px solid rgba(148,163,184,.12)}
.vx .vx-thumb{border:1px solid var(--bd);border-radius:6px;overflow:hidden;padding:0;background:#070b14;cursor:pointer;opacity:.55;transition:opacity .15s,border-color .15s}
.vx .vx-thumb:hover{opacity:.88}
.vx .vx-thumb.active{opacity:1;border-color:#38bdf8;box-shadow:0 0 0 1px rgba(56,189,248,.4)}
.vx .vx-thumb img{width:100%;height:58px;object-fit:cover;display:block}

/* Disclaimer */
.vx .vx-note{margin-top:30px;padding:14px 18px;border-left:3px solid #f59e0b;background:rgba(245,158,11,.07);border-radius:0 8px 8px 0;font-size:13px;color:var(--mu)}

/* Zoom & Pan Lightbox */
#vx-lb{position:fixed;inset:0;z-index:99999;background:rgba(2,6,23,.96);display:none;flex-direction:column}
#vx-lb.on{display:flex}
.vx-lb-bar{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 16px;background:rgba(15,23,42,.96);border-bottom:1px solid rgba(148,163,184,.25);flex-wrap:wrap;z-index:2;flex-shrink:0}
.vx-lb-title{font:600 12.5px ui-monospace,Consolas,monospace;color:#cbd5e1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:48vw}
.vx-lb-ctrls{display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.vx-lb-btn{border:1px solid rgba(148,163,184,.35);background:rgba(30,41,59,.9);color:#f8fafc;border-radius:6px;padding:6px 11px;font:700 12px/1 ui-monospace,Consolas,monospace;cursor:pointer;transition:border-color .15s,background .15s}
.vx-lb-btn:hover{border-color:#38bdf8;background:rgba(56,189,248,.18)}
.vx-lb-btn.close{border-color:rgba(239,68,68,.55);color:#fca5a5}
.vx-lb-btn.close:hover{background:rgba(239,68,68,.22);border-color:#ef4444}
#vx-lb-pct{min-width:52px;text-align:center;font:700 12px ui-monospace,Consolas,monospace;color:#7dd3fc}
.vx-lb-stage{flex:1;overflow:auto;display:flex;align-items:flex-start;justify-content:center;padding:18px;cursor:grab;position:relative;-webkit-overflow-scrolling:touch}
.vx-lb-stage.dragging{cursor:grabbing;user-select:none}
#vx-lb-img{display:block;max-width:none;height:auto;border-radius:6px;border:1px solid rgba(148,163,184,.3);box-shadow:0 14px 48px rgba(0,0,0,.75);transform-origin:top center;transition:width .12s ease}
.vx-lb-hint{padding:6px 16px;text-align:center;font:500 11px ui-monospace,Consolas,monospace;color:#64748b;background:rgba(7,11,20,.92);border-top:1px solid rgba(148,163,184,.14);flex-shrink:0}

@media (max-width:860px){
  .vx .vx-kpis{grid-template-columns:repeat(2,minmax(0,1fr))}
  .vx .vx-grid{grid-template-columns:1fr}
  .vx .vx-carousel-cap p{max-width:100%}
}
@media (max-width:640px){
  .vx .vx-hero-body{padding:18px 18px 22px}
  .vx .vx-thumb img{height:38px}
}
</style>

<div class="vx">

<div class="vx-hero">
  <img class="vx-hero-img" src="/assets/voltrix_hero.png" alt="Voltrix Tick Decoder Lite - Complete CVD Intelligence and Orderflow Suite" />
  <div class="vx-hero-body">
    <div class="vx-badges">
      <span class="vx-badge vx-b1">Primary · Zerodha Kite · 227+ NFO / BFO / MCX</span>
      <span class="vx-badge vx-b2">CVD · Footprint · L2 Depth · Black-76 Straddle</span>
      <span class="vx-badge vx-b3">Secondary · Delta Exchange India · BTC / ETH</span>
      <span class="vx-badge vx-b4">Windows 10 / 11 (64-bit)</span>
    </div>
    <p class="vx-lead"><strong>Voltrix Tick Decoder Lite</strong> is a standalone Windows derivatives workstation built to decode real-time orderflow, options microstructure, and volatility structure.</p>
    <p class="vx-sublead">Designed primarily for Indian F&amp;O traders on <strong>Zerodha Kite</strong> across 227+ NSE, BSE, and MCX instruments, it unifies synchronized Futures-Call-Put Cumulative Volume Delta, level-wise Footprint ladders, 5-level market depth, and Black-76 straddle analytics in one local desktop suite, with a companion engine for <strong>Delta Exchange India</strong> (<code>BTC</code> and <code>ETH</code>).</p>
    <div class="vx-cta">
      <a class="vx-btn vx-btn-p" href="https://drive.google.com/file/d/1pukxy4KchoygDPYv_XzW0EDNdSygyHlg/view?usp=sharing" target="_blank" rel="noopener noreferrer">⬇ Download Voltrix Unified Suite (.exe)</a>
      <a class="vx-btn vx-btn-s" href="#kite-slideshow">Explore Terminal Screenshots ↓</a>
      <a class="vx-btn vx-btn-g" href="#requirements">System &amp; Licensing ↓</a>
    </div>
  </div>
</div>

<div class="vx-kpis">
  <div class="vx-kpi"><b>227+</b><span>NSE, BSE &amp; MCX Instruments</span></div>
  <div class="vx-kpi"><b>5 Workspaces</b><span>CVD, Footprint, L2, Straddle, Extremes</span></div>
  <div class="vx-kpi"><b>3-Leg Sync</b><span>Futures, Call &amp; Put Alignment</span></div>
  <div class="vx-kpi"><b>100% Local</b><span>Tick Capture &amp; Instant Replay</span></div>
</div>

<h2>Core Analytical Architecture <span class="vx-tag vx-tag-pri">Zerodha Kite Primary</span></h2>
<p class="vx-sec-intro">Every metric across all five workspaces is synchronized across Futures, Call (CE), and Put (PE) legs from the exact moment you begin tracking a session, eliminating cross-leg lag and giving a unified read on institutional positioning.</p>

<div class="vx-grid">
  <div class="vx-card">
    <div class="vx-card-eyebrow">01 · Orderflow Core</div>
    <h3>Overview &amp; CVD Intelligence Matrix</h3>
    <p class="vx-card-desc">Decode aggressive buying and selling pressure simultaneously across Futures, Call, and Put contracts in a single matrix.</p>
    <ul>
      <li>Interactive dual-pane Price vs. CVD overlay with full-session and zoomed intraday windows (<code>ALL</code>, <code>2H</code>, <code>1H</code>, <code>30M</code>)</li>
      <li>Live Buy/Sell VWAP, flow-equivalent pricing, and Kyle-Lambda fair value benchmarks for spotting orderflow divergence</li>
      <li>Stabilized 3-leg Taker Imbalance consensus comparing Futures, Call, and Put aggression into one directional read</li>
    </ul>
  </div>

  <div class="vx-card">
    <div class="vx-card-eyebrow">02 · Footprint &amp; Auction</div>
    <h3>Orderflow Candles &amp; Footprint Ladder</h3>
    <p class="vx-card-desc">Look inside every intraday bar across <code>5m</code>, <code>15m</code>, and <code>30m</code> timeframes for Futures and Options side by side.</p>
    <ul>
      <li>Synchronized crosshairs linking Futures and Options bars with live Point of Control (POC) migration</li>
      <li>Automated detection of 3x stacked bid/ask imbalances, trapped-trader prints, Open Interest shifts, and net delta</li>
      <li>Click any candle to pin a price-by-price Footprint ladder for granular absorption and exhaustion review</li>
    </ul>
  </div>

  <div class="vx-card">
    <div class="vx-card-eyebrow">03 · Market Microstructure</div>
    <h3>Live Level-2 Depth &amp; Aggressor Tape</h3>
    <p class="vx-card-desc">Track resting institutional liquidity and aggressive market orders across Futures, Call, and Put books in real time.</p>
    <ul>
      <li>Full 5-level Bid/Ask depth ladders with continuous Total Bid vs. Total Ask liquidity imbalance tracking</li>
      <li>Volume profile POC nodes and passive iceberg absorption walls flagging hidden resting size</li>
      <li>Live aggressor-classified trade tape separating aggressive lifts from passive fills tick by tick</li>
    </ul>
  </div>

  <div class="vx-card">
    <div class="vx-card-eyebrow">04 · Volatility Desk</div>
    <h3>Black-76 Straddle Desk</h3>
    <p class="vx-card-desc">A dedicated full-session volatility and straddle command center engineered for option sellers and intraday premium traders.</p>
    <ul>
      <li>Full-session straddle chart with interactive Short and Long Target (%) and Stop-Loss (%) level overlays</li>
      <li>Straddle VWAP with <code>&plusmn;1&sigma;</code> dispersion bands, live right-axis price tags, and Time-Adjusted Implied Volatility</li>
      <li>Live portfolio Greeks, Realized vs. Implied Volatility ratios, and exact Gamma, Theta, and Vega P&amp;L attribution</li>
    </ul>
  </div>

  <div class="vx-card">
    <div class="vx-card-eyebrow">05 · Structural Extremes</div>
    <h3>CVD Extremes &amp; Session Sync Levels</h3>
    <p class="vx-card-desc">Capture structural turning points where cumulative orderflow conviction diverges from quoted option prices.</p>
    <ul>
      <li>Chronological log of major CVD Higher Highs and Lower Lows comparing actual execution price against flow-equivalent value</li>
      <li>Session-anchored Futures, Call, and Put Open/High/Low cards aligned strictly to recording start time</li>
      <li>Open Implied Volatility, live Days-to-Expiry (DTE) decay, and synchronized Synthetic Forward High/Low/Current tracking</li>
    </ul>
  </div>

  <div class="vx-card">
    <div class="vx-card-eyebrow">06 · Execution &amp; Operations</div>
    <h3>Tradester Pro, Replay &amp; Automation</h3>
    <p class="vx-card-desc">Combine structured long-option trade planning with unattended weekday connectivity and complete local tick archives.</p>
    <ul>
      <li>Tradester Pro projects Synthetic Forward ranges, CE/PE entry levels, max-chase limits, targets, and valuation stop-losses gated by live orderflow alignment</li>
      <li>Simultaneous multi-instrument tick recording with instant full-session replay for post-market study and review</li>
      <li>Built-in contract catalog refresh, background broker session health monitoring, and automated Mon-Fri TOTP login</li>
    </ul>
  </div>
</div>

<h2>Unified Desktop Command Center</h2>
<p class="vx-sec-intro">Launch, monitor, and manage both market engines from one compact Windows control panel without touching a terminal or command line.</p>
<div class="vx-shot">
  <div class="vx-shot-hd">
    <span>Voltrix Unified Suite Control Panel</span>
    <small>Click screenshot to enlarge &amp; zoom</small>
  </div>
  <img src="/assets/voltrix-unified-panel.png" alt="Voltrix Systems Unified Tick Decoder Suite Control Panel managing Zerodha Kite and Delta Exchange India" />
  <p>Provides independent engine controls, dedicated live activity logs for Zerodha Kite and Delta Exchange, one-click workspace launch, automatic session recovery, and a unified local folder for all recorded trading sessions.</p>
</div>

<h2>Supported Exchanges &amp; Coverage</h2>
<p class="vx-sec-intro">Zerodha Kite serves as the flagship institutional orderflow and options desk, while Delta Exchange India is bundled as a lightweight secondary crypto derivatives workspace.</p>
<div class="vx-tw">
<table>
<thead><tr><th>Dimension</th><th>Zerodha Kite (Primary)</th><th>Delta Exchange India (Secondary)</th></tr></thead>
<tbody>
<tr><td>Markets Covered</td><td>227+ NSE F&amp;O Indices &amp; Stocks, BSE <code>SENSEX</code>, MCX <code>CRUDEOIL</code> &amp; <code>NATURALGAS</code></td><td><code>BTC</code> and <code>ETH</code> Perpetuals &amp; Daily 12:00 UTC Options</td></tr>
<tr><td>Workspaces</td><td>Overview &amp; CVD Matrix · Candles &amp; Footprint · Live L2 Depth &amp; Tape · Black-76 Straddle Desk · CVD Extremes</td><td>Single-View CVD Matrix · Tradester Pro · Straddle Analytics</td></tr>
<tr><td>Broker Connectivity</td><td>Local session token, seamless live token swap, or automated weekday TOTP login</td><td>Direct public WebSocket feed (no API keys required)</td></tr>
<tr><td>Session Archives</td><td>Full multi-instrument local SQLite tick recording &amp; instant session replay</td><td>Daily local SQLite tick recording &amp; instant session replay</td></tr>
</tbody>
</table>
</div>

<h2 id="requirements">System &amp; Licensing Requirements</h2>
<div class="vx-tw">
<table>
<thead><tr><th>Specification</th><th>Details</th></tr></thead>
<tbody>
<tr><td>Operating System</td><td>Windows 10 or Windows 11 (64-bit)</td></tr>
<tr><td>Installation</td><td>Self-contained standalone executable (<code>voltrix_panel.exe</code>); no Python or third-party runtime installation required</td></tr>
<tr><td>Connectivity</td><td>Active internet connection for live Zerodha Kite and/or Delta Exchange India market data feeds</td></tr>
<tr><td>Account Credentials</td><td>Delta Exchange runs with zero API keys. Zerodha Kite stores your broker credentials strictly locally on your machine (never share your personal <code>config.json</code>)</td></tr>
<tr><td>Local Storage</td><td>Writable directory for local tick databases and historical session replay</td></tr>
<tr><td>License Activation</td><td>Offline hardware-bound activation. Copy your Machine ID from the startup prompt, generate your signed token on the Voltrix Systems Auth Portal, and paste it to unlock</td></tr>
</tbody>
</table>
</div>

<h2 id="kite-slideshow">Live Terminal Walkthrough <span class="vx-tag vx-tag-pri">Zerodha Kite · 5 Workspaces</span></h2>
<p class="vx-sec-intro">Explore each workspace of the Zerodha Kite terminal below. Click any screenshot to open the full-resolution zoomable viewer.</p>

<div class="vx-carousel" id="vx-slider" tabindex="0" aria-label="Zerodha Kite Terminal Screenshots Slideshow">
  <div class="vx-carousel-hd">
    <span class="vx-carousel-title">Zerodha Kite Terminal</span>
    <div class="vx-carousel-meta">
      <span>Click image to inspect &amp; zoom</span>
      <span id="vx-scount">1 / 5</span>
    </div>
  </div>
  <div class="vx-carousel-stage">
    <button class="vx-snav prev" type="button" aria-label="Previous screenshot" onclick="vxSlide(-1)">&#8249;</button>
    <div class="vx-slide active" data-cap="<b>1. Overview &amp; CVD Desk:</b> Synchronized FUT, CE, and PE orderflow matrix with 3-leg Taker Imbalance consensus, interactive Price vs. CVD overlay, Buy/Sell VWAP, Kyle-Lambda fair value, and Tradester Pro levels.">
      <img src="/assets/voltrix-kite-2.png" alt="Zerodha Kite Overview and CVD Desk showing synchronized orderflow matrix and Price vs CVD overlay">
    </div>
    <div class="vx-slide" data-cap="<b>2. Candles &amp; Footprint:</b> Multi-timeframe (5m / 15m / 30m) Futures and Options orderflow candles with synced crosshairs, POC markers, 3x stacked imbalances, trapped-trader alerts, and click-to-pin Footprint ladder.">
      <img src="/assets/voltrix-kite-3.png" alt="Zerodha Kite Candles and level-wise Footprint ladder workspace">
    </div>
    <div class="vx-slide" data-cap="<b>3. Live L2 Depth &amp; Tape:</b> Real-time 5-level Bid/Ask order books for Futures, Call, and Put legs with liquidity imbalance metrics, POC volume nodes, iceberg absorption walls, and aggressor-classified trade tape.">
      <img src="/assets/voltrix-kite-4.png" alt="Zerodha Kite Live Level-2 Market Depth and aggressor trade tape workspace">
    </div>
    <div class="vx-slide" data-cap="<b>4. Black-76 Straddle Desk:</b> Full-session straddle pricing chart with Short/Long Target and Stop-Loss overlays, Straddle VWAP (&plusmn;1&sigma;), Time-Adjusted IV%, live Greeks, and exact Gamma/Theta/Vega P&amp;L attribution.">
      <img src="/assets/voltrix-kite-1.png" alt="Zerodha Kite Black-76 Straddle Desk with Target and Stop-Loss lines">
    </div>
    <div class="vx-slide" data-cap="<b>5. CVD Extremes &amp; Sync Levels:</b> Session-anchored Futures, Call, and Put OHLC cards, Open IV &amp; DTE decay, Synthetic Forward extremes, and chronological Major CVD Higher Highs / Lower Lows comparing Actual vs. Equivalent Price.">
      <img src="/assets/voltrix-kite-5.png" alt="Zerodha Kite CVD Higher Highs and Lower Lows Extremes workspace">
    </div>
    <button class="vx-snav next" type="button" aria-label="Next screenshot" onclick="vxSlide(1)">&#8250;</button>
  </div>
  <div class="vx-carousel-cap">
    <p id="vx-scap"><b>1. Overview &amp; CVD Desk:</b> Synchronized FUT, CE, and PE orderflow matrix with 3-leg Taker Imbalance consensus, interactive Price vs. CVD overlay, Buy/Sell VWAP, Kyle-Lambda fair value, and Tradester Pro levels.</p>
    <div class="vx-dots" id="vx-dots">
      <button class="vx-dot active" type="button" aria-label="Slide 1" onclick="vxGo(0)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 2" onclick="vxGo(1)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 3" onclick="vxGo(2)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 4" onclick="vxGo(3)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 5" onclick="vxGo(4)"></button>
    </div>
  </div>
  <div class="vx-thumbs" id="vx-thumbs">
    <button class="vx-thumb active" type="button" onclick="vxGo(0)"><img src="/assets/voltrix-kite-2.png" alt="Overview and CVD Desk"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(1)"><img src="/assets/voltrix-kite-3.png" alt="Candles and Footprint"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(2)"><img src="/assets/voltrix-kite-4.png" alt="Live L2 Depth and Tape"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(3)"><img src="/assets/voltrix-kite-1.png" alt="Black-76 Straddle Desk"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(4)"><img src="/assets/voltrix-kite-5.png" alt="CVD Extremes"></button>
  </div>
</div>

<div class="vx-note"><strong>Disclaimer:</strong> Market data, orderflow signals, and analytics provided by Voltrix Tick Decoder Lite are strictly for educational and research purposes only and do not constitute SEBI-registered financial or investment advice. Exchange names (NSE, BSE, MCX, Delta Exchange) are trademarks of their respective owners.</div>

</div>

<div id="vx-lb" role="dialog" aria-modal="true" aria-label="Enlarged screenshot viewer">
  <div class="vx-lb-bar">
    <span class="vx-lb-title" id="vx-lb-title">Screenshot Viewer</span>
    <div class="vx-lb-ctrls">
      <button class="vx-lb-btn" type="button" id="vx-lb-prev" title="Previous (Left Arrow)">&#8249; Prev</button>
      <button class="vx-lb-btn" type="button" id="vx-lb-next" title="Next (Right Arrow)">Next &#8250;</button>
      <button class="vx-lb-btn" type="button" id="vx-lb-out" title="Zoom Out (-)">&minus;</button>
      <span id="vx-lb-pct">100%</span>
      <button class="vx-lb-btn" type="button" id="vx-lb-in" title="Zoom In (+)">+</button>
      <button class="vx-lb-btn" type="button" id="vx-lb-fit" title="Fit Width">Fit</button>
      <button class="vx-lb-btn" type="button" id="vx-lb-orig" title="100% Native Readable Size">1:1</button>
      <button class="vx-lb-btn close" type="button" id="vx-lb-close" title="Close (Esc)">&times; Close</button>
    </div>
  </div>
  <div class="vx-lb-stage" id="vx-lb-stage">
    <img id="vx-lb-img" alt="">
  </div>
  <div class="vx-lb-hint">Scroll to pan · Ctrl+Wheel or +/- to zoom · Double-click to toggle 1:1 / Fit · Left/Right arrows switch · Esc to close</div>
</div>
<script>
(function(){
  var slides=document.querySelectorAll("#vx-slider .vx-slide"),
      dots=document.querySelectorAll("#vx-dots .vx-dot"),
      thumbs=document.querySelectorAll("#vx-thumbs .vx-thumb"),
      cap=document.getElementById("vx-scap"),
      cnt=document.getElementById("vx-scount"),
      slider=document.getElementById("vx-slider"),
      idx=0,timer=null;
  function show(n){
    idx=(n+slides.length)%slides.length;
    for(var i=0;i<slides.length;i++){
      slides[i].classList.toggle("active",i===idx);
      if(dots[i]) dots[i].classList.toggle("active",i===idx);
      if(thumbs[i]) thumbs[i].classList.toggle("active",i===idx);
    }
    if(cap) cap.innerHTML=slides[idx].getAttribute("data-cap")||"";
    if(cnt) cnt.textContent=(idx+1)+" / "+slides.length;
  }
  window.vxSlide=function(d){show(idx+d);};
  window.vxGo=function(n){show(n);};
  function start(){stop();timer=setInterval(function(){show(idx+1);},6000);}
  function stop(){if(timer){clearInterval(timer);timer=null;}}
  if(slider){
    slider.addEventListener("mouseenter",stop);
    slider.addEventListener("mouseleave",start);
    slider.addEventListener("keydown",function(e){
      if(lb.classList.contains("on")) return;
      if(e.key==="ArrowLeft") show(idx-1);
      else if(e.key==="ArrowRight") show(idx+1);
    });
    start();
  }

  /* Human-Readable Zoom & Pan Lightbox */
  var lb=document.getElementById("vx-lb"),
      stage=document.getElementById("vx-lb-stage"),
      im=document.getElementById("vx-lb-img"),
      titleEl=document.getElementById("vx-lb-title"),
      pctEl=document.getElementById("vx-lb-pct"),
      btnPrev=document.getElementById("vx-lb-prev"),
      btnNext=document.getElementById("vx-lb-next"),
      gallery=[].slice.call(document.querySelectorAll(".vx .vx-shot img, #vx-slider .vx-slide img")),
      lbIdx=0, scale=1, natW=1200;

  function applyScale(s){
    scale=Math.max(0.4,Math.min(3.0,Math.round(s*100)/100));
    im.style.width=Math.round(natW*scale)+"px";
    pctEl.textContent=Math.round(scale*100)+"%";
  }
  function fitReadable(){
    var avail=Math.max(320,stage.clientWidth-40);
    var fit=avail/Math.max(1,natW);
    applyScale(Math.min(1,Math.max(0.65,fit)));
    stage.scrollTop=0; stage.scrollLeft=0;
  }
  function openAt(i){
    lbIdx=(i+gallery.length)%gallery.length;
    var el=gallery[lbIdx];
    stop();
    im.onload=function(){
      natW=im.naturalWidth||1200;
      fitReadable();
    };
    im.src=el.src; im.alt=el.alt||"";
    titleEl.textContent=(lbIdx+1)+" / "+gallery.length+" - "+(el.alt||"Screenshot");
    lb.classList.add("on");
    document.body.style.overflow="hidden";
    if(im.complete && im.naturalWidth){ natW=im.naturalWidth; fitReadable(); }
    btnPrev.style.display=gallery.length>1?"":"none";
    btnNext.style.display=gallery.length>1?"":"none";
  }
  function closeLb(){
    lb.classList.remove("on");
    document.body.style.overflow="";
    start();
  }

  gallery.forEach(function(el,i){
    el.title="Click to enlarge and zoom";
    el.addEventListener("click",function(e){e.stopPropagation();openAt(i);});
  });

  btnPrev.addEventListener("click",function(){openAt(lbIdx-1);});
  btnNext.addEventListener("click",function(){openAt(lbIdx+1);});
  document.getElementById("vx-lb-in").addEventListener("click",function(){applyScale(scale+0.25);});
  document.getElementById("vx-lb-out").addEventListener("click",function(){applyScale(scale-0.25);});
  document.getElementById("vx-lb-fit").addEventListener("click",fitReadable);
  document.getElementById("vx-lb-orig").addEventListener("click",function(){applyScale(1);});
  document.getElementById("vx-lb-close").addEventListener("click",closeLb);

  stage.addEventListener("click",function(e){ if(e.target===stage && !moved) closeLb(); });

  im.addEventListener("dblclick",function(e){
    e.stopPropagation();
    if(scale < 0.98) applyScale(1);
    else fitReadable();
  });

  stage.addEventListener("wheel",function(e){
    if(e.ctrlKey || e.metaKey){
      e.preventDefault();
      applyScale(scale + (e.deltaY < 0 ? 0.18 : -0.18));
    }
  },{passive:false});

  var dragging=false,moved=false,sx=0,sy=0,sl=0,st=0;
  stage.addEventListener("mousedown",function(e){
    if(e.button!==0) return;
    dragging=true; moved=false; sx=e.clientX; sy=e.clientY; sl=stage.scrollLeft; st=stage.scrollTop;
    stage.classList.add("dragging");
  });
  window.addEventListener("mousemove",function(e){
    if(!dragging) return;
    var dx=e.clientX-sx, dy=e.clientY-sy;
    if(Math.abs(dx)>4 || Math.abs(dy)>4) moved=true;
    stage.scrollLeft=sl-dx; stage.scrollTop=st-dy;
  });
  window.addEventListener("mouseup",function(){
    dragging=false; stage.classList.remove("dragging");
  });

  document.addEventListener("keydown",function(e){
    if(!lb.classList.contains("on")) return;
    if(e.key==="Escape") closeLb();
    else if(e.key==="ArrowLeft") openAt(lbIdx-1);
    else if(e.key==="ArrowRight") openAt(lbIdx+1);
    else if(e.key==="+" || e.key==="=") applyScale(scale+0.25);
    else if(e.key==="-" || e.key==="_") applyScale(scale-0.25);
    else if(e.key==="0") fitReadable();
    else if(e.key==="1") applyScale(1);
  });
})();
</script>
