---
layout: page
title: Voltrix Tick Decoder Lite - Unified Suite
permalink: /voltrix-tick-decoder-lite/
image: /assets/voltrix_hero.png
description: Real-time CVD orderflow, Footprint, L2 Depth, and Black-76 straddle analytics for Zerodha Kite (primary, 227+ NFO/BFO/MCX scripts) and Delta Exchange India in one Windows desktop suite.
---

<style>
.vx{--bd:rgba(148,163,184,.22);--ac:#38bdf8;--tx:#cbd5e1;--mu:#94a3b8;color:var(--tx);line-height:1.65}
.vx *{box-sizing:border-box}
.vx .hero{padding:0;border:1px solid rgba(56,189,248,.32);border-radius:12px;background:linear-gradient(135deg,rgba(56,189,248,.08),rgba(15,23,42,.92));margin-bottom:14px;overflow:hidden;box-shadow:0 10px 34px rgba(2,6,23,.48)}
.vx .hero-img{width:100%;height:auto;display:block;border-bottom:1px solid rgba(56,189,248,.24)}
.vx .hero-body{padding:22px 26px 26px}
.vx .badges{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.vx .badge{font:600 11px/1 ui-monospace,Consolas,monospace;letter-spacing:.06em;padding:6px 11px;border-radius:999px;border:1px solid;text-transform:uppercase}
.vx .b1{color:#38bdf8;border-color:#38bdf8;background:rgba(56,189,248,.12)}
.vx .b2{color:#fbbf24;border-color:rgba(245,158,11,.55);background:rgba(251,191,36,.08)}
.vx .b3{color:#4ade80;border-color:#22c55e;background:rgba(34,197,94,.1)}
.vx .b4{color:#c084fc;border-color:#a855f7;background:rgba(168,85,247,.1)}
.vx .hero p{font-size:16px;margin:0}
.vx .cta{margin-top:22px;display:flex;gap:12px;flex-wrap:wrap}
.vx .btn{display:inline-flex;align-items:center;gap:8px;padding:11px 22px;border-radius:8px;font-weight:600;font-size:14px;text-decoration:none;transition:transform .15s}
.vx .btn:hover{transform:translateY(-1px)}
.vx .btn-p{background:linear-gradient(135deg,#16a34a,#15803d);color:#fff;box-shadow:0 4px 18px rgba(34,197,94,.3)}
.vx .btn-s{border:1px solid rgba(56,189,248,.45);color:var(--ac)}
.vx .btn-g{border:1px solid var(--bd);color:var(--tx)}

.vx h2{margin:38px 0 14px;font-size:21px;color:#f8fafc;border-bottom:1px solid var(--bd);padding-bottom:8px;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.vx .sec-tag{font:700 10px/1 ui-monospace,Consolas,monospace;letter-spacing:.08em;padding:4px 8px;border-radius:5px;text-transform:uppercase}
.vx .sec-tag.pri{color:#070b14;background:#38bdf8}
.vx .sec-tag.sec{color:#fbbf24;border:1px solid rgba(245,158,11,.5);background:rgba(245,158,11,.1)}

.vx .tw{overflow-x:auto;border:1px solid var(--bd);border-radius:10px}
.vx table{width:100%;border-collapse:collapse;font-size:14px;margin:0}
.vx th{background:rgba(56,189,248,.1);color:var(--ac);text-align:left;font-size:12px;letter-spacing:.08em;text-transform:uppercase;padding:12px 16px;border-bottom:1px solid var(--bd)}
.vx td{padding:13px 16px;vertical-align:top;border-bottom:1px solid var(--bd);color:#e2e8f0 !important;background:transparent}.vx td *{color:inherit}.vx td code{color:#7dd3fc !important}
.vx tr:last-child td{border-bottom:0}
.vx tbody tr:nth-child(even){background:rgba(148,163,184,.05)}
.vx tbody tr:hover{background:rgba(56,189,248,.07)}
.vx td:first-child{font-weight:600;color:#ffffff !important;white-space:nowrap}
.vx td:first-child span{color:var(--ac) !important;font-family:ui-monospace,Consolas,monospace;margin-right:10px}
.vx code{font-size:12.5px}

.vx .shot{border:1px solid var(--bd);border-radius:10px;padding:14px;background:rgba(15,23,42,.65)}
.vx .shot.d{border-color:rgba(245,158,11,.28)}
.vx .shot h3{margin:0 0 10px;font:600 12px ui-monospace,Consolas,monospace;letter-spacing:.06em;text-transform:uppercase;color:var(--ac)}
.vx .shot.d h3{color:#fbbf24}
.vx .shot img{width:100%;display:block;border-radius:6px;border:1px solid #1e2d47;cursor:zoom-in;transition:opacity .15s}
.vx .shot img:hover{opacity:.9}
.vx .shot p{font-size:13px;color:var(--mu);margin:10px 2px 0}

/* Kite Screenshots Slideshow (unique vx- prefix to avoid global .slider collision) */
.vx .vx-carousel{position:relative;display:block;border:1px solid rgba(56,189,248,.38);border-radius:12px;background:rgba(10,16,30,.92);overflow:hidden;margin:0}
.vx .vx-carousel-hd{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 14px;border-bottom:1px solid var(--bd);background:rgba(15,23,42,.88);flex-wrap:wrap}
.vx .vx-carousel-title{font:700 12px ui-monospace,Consolas,monospace;letter-spacing:.06em;text-transform:uppercase;color:#38bdf8}
.vx .vx-carousel-count{font:600 11.5px ui-monospace,Consolas,monospace;color:var(--mu)}
.vx .vx-carousel-stage{position:relative;background:#070b14;overflow:hidden;height:min(70vh,660px)}
.vx .vx-slide{position:absolute;inset:0;opacity:0;pointer-events:none;transition:opacity .35s ease;display:flex;align-items:center;justify-content:center;padding:8px}
.vx .vx-slide.active{opacity:1;pointer-events:auto}
.vx .vx-slide img{width:100%;height:100%;object-fit:contain;display:block;cursor:zoom-in}
.vx .vx-snav{position:absolute;top:50%;transform:translateY(-50%);z-index:4;width:38px;height:38px;border-radius:999px;border:1px solid rgba(148,163,184,.35);background:rgba(7,11,20,.82);color:#f8fafc;font-size:22px;line-height:1;cursor:pointer;display:flex;align-items:center;justify-content:center}
.vx .vx-snav:hover{background:rgba(56,189,248,.22);border-color:#38bdf8}
.vx .vx-snav.prev{left:12px}
.vx .vx-snav.next{right:12px}
.vx .vx-carousel-cap{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px 16px;border-top:1px solid var(--bd);flex-wrap:wrap;background:rgba(10,16,30,.95)}
.vx .vx-carousel-cap p{margin:0;font-size:13.5px;color:#e2e8f0}
.vx .vx-carousel-cap p b{color:#7dd3fc}
.vx .vx-dots{display:flex;gap:7px;align-items:center}
.vx .vx-dot{width:9px;height:9px;border-radius:999px;border:0;padding:0;background:rgba(148,163,184,.35);cursor:pointer;transition:all .2s}
.vx .vx-dot.active{width:24px;background:#38bdf8}
.vx .vx-thumbs{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:8px;padding:10px 14px 14px;background:rgba(7,11,20,.72);border-top:1px solid rgba(148,163,184,.12)}
.vx .vx-thumb{border:1px solid var(--bd);border-radius:6px;overflow:hidden;padding:0;background:#070b14;cursor:pointer;opacity:.55;transition:opacity .15s,border-color .15s}
.vx .vx-thumb:hover{opacity:.85}
.vx .vx-thumb.active{opacity:1;border-color:#38bdf8;box-shadow:0 0 0 1px rgba(56,189,248,.4)}
.vx .vx-thumb img{width:100%;height:58px;object-fit:cover;display:block}

.vx .note{margin-top:32px;padding:14px 18px;border-left:3px solid #f59e0b;background:rgba(245,158,11,.07);border-radius:0 8px 8px 0;font-size:13px;color:var(--mu)}
#vx-lb{position:fixed;inset:0;z-index:99999;background:rgba(2,6,23,.95);display:none;flex-direction:column}
#vx-lb.on{display:flex}
.vx-lb-bar{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 16px;background:rgba(15,23,42,.95);border-bottom:1px solid rgba(148,163,184,.25);flex-wrap:wrap;z-index:2;flex-shrink:0}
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
.vx-lb-hint{padding:6px 16px;text-align:center;font:500 11px ui-monospace,Consolas,monospace;color:#64748b;background:rgba(7,11,20,.9);border-top:1px solid rgba(148,163,184,.14);flex-shrink:0}

@media (max-width:640px){
  .vx .vx-thumb img{height:38px}
}
</style>

<div class="vx">

<div class="hero">
  <img class="hero-img" src="/assets/voltrix_hero.png" alt="Voltrix Tick Decoder Lite — Complete CVD Intelligence &amp; Orderflow Suite" />
  <div class="hero-body">
    <div class="badges">
      <span class="badge b1">Primary · Zerodha Kite · 227+ NFO / BFO / MCX</span>
      <span class="badge b2">Secondary · Delta Exchange India · BTC / ETH</span>
      <span class="badge b3">CVD · Footprint · L2 Depth · Straddle Desk</span>
      <span class="badge b4">Windows 10 / 11 (64-bit) · PySide6</span>
    </div>
    <p><strong>Voltrix Tick Decoder Lite :: Unified Suite</strong> is a standalone Windows desktop terminal controlled by a compact <strong>PySide6 Command Center</strong>. Its primary engine — <strong>Zerodha Kite (Port 5057)</strong> — covers <strong>all 227+ NFO, BFO &amp; MCX scripts</strong> with CVD orderflow, level-wise Footprint, 5-level L2 Depth, HiDPI Canvas Straddle Desk, and Major CVD HH/LL tracking. It also bundles a secondary worker for <strong>Delta Exchange India (Port 5058)</strong> covering <code>BTC</code> and <code>ETH</code> perpetuals and daily 12:00 UTC options.</p>
    <div class="cta">
      <a class="btn btn-p" href="https://drive.google.com/file/d/1pukxy4KchoygDPYv_XzW0EDNdSygyHlg/view?usp=sharing" target="_blank" rel="noopener noreferrer">⬇ Download Voltrix Unified Suite (.exe)</a>
      <a class="btn btn-s" href="#kite-slideshow">Live Screenshots ↓</a>
      <a class="btn btn-g" href="#requirements">Requirements &amp; Licensing ↓</a>
    </div>
  </div>
</div>

<h2>Unified Control Panel</h2>
<div class="shot">
  <img src="/assets/voltrix-unified-panel.png" alt="Voltrix Systems Unified Tick Decoder Suite Control Panel running Zerodha Kite on port 5057 and Delta Exchange on port 5058" />
  <p>Compact <strong>PySide6</strong> launcher managing isolated PIDs, dedicated log tabs (<code>All</code>, <code>Kite :5057</code>, <code>Delta :5058</code>), automatic session resume, and a shared local <code>recordings/</code> directory.</p>
</div>

<h2>Core Capabilities <span class="sec-tag pri">Zerodha Kite Primary</span></h2>
<div class="tw">
<table>
<thead><tr><th>Capability</th><th>What it does</th></tr></thead>
<tbody>
<tr><td><span>01</span>227+ NFO / BFO / MCX Scripts</td><td>Dynamically indexes all NFO index &amp; F&amp;O stock option chains alongside <code>NIFTY</code>, <code>BANKNIFTY</code>, <code>FINNIFTY</code>, <code>MIDCPNIFTY</code>, <code>SENSEX</code>, <code>CRUDEOIL</code> and <code>NATURALGAS</code>. Includes an in-Admin <strong>Update Instruments CSV</strong> button.</td></tr>
<tr><td><span>02</span>HiDPI Canvas CVD Overlay</td><td>Dual-layer 60 FPS <code>&lt;canvas&gt;</code> Price vs CVD overlay with <code>ALL / 2H / 1H / 30M</code> selectors, live top-left HUD (<code>Px O→C</code>, <code>VWAP</code>, <code>B/S VW</code>, <code>Eq Px</code>, <code>CVD</code>, <code>CVD VW</code>, <code>Kyle Fair</code>), stale-high <code>Net CVD</code> guard, and session-accurate <code>px_vwap</code>.</td></tr>
<tr><td><span>03</span>Candles &amp; Footprint</td><td>5m / 15m / 30m orderflow candles for FUT and CE+PE with synced crosshairs, POC lines, 3× stacked imbalances, trapped-trader alerts, ΔOI, CNVD and click-to-pin level-wise Footprint ladder.</td></tr>
<tr><td><span>04</span>Live L2 Depth &amp; Tape</td><td>Full 5-level Bid/Ask depth ladders for FUT, CE and PE with TBQ/TSQ imbalance, POC volume nodes, passive iceberg absorption walls and real-time aggressor-classified trade tape.</td></tr>
<tr><td><span>05</span>Dedicated Straddle Desk</td><td>Full-session HiDPI Straddle chart (no 4-hour truncation) with Short/Long <strong>Target %</strong> &amp; <strong>Stop-Loss %</strong> lines, right-axis price pills, <code>±1σ</code> VWAP bands, Time-Adj IV%, Greeks and exact Black-76 P&amp;L attribution.</td></tr>
<tr><td><span>06</span>CVD HH / LL Extremes</td><td>15s-grouped Major Higher Highs &amp; Lower Lows comparing Actual vs Equivalent Price, paired with clickable FUT/CE/PE Sync OHLC cards, Open IV, start-time Open DTE → Live DTE, and Sync SF High/Low/Current.</td></tr>
<tr><td><span>07</span>Tradester Pro (Long-Only)</td><td>Projected Synthetic Forward range levels, CE/PE buy entries with max-chase limits, targets and valuation stop-losses — gated by real-time FUT/CE/PE Net CVD alignment and 5-minute flow checks.</td></tr>
<tr><td><span>08</span>Auto-TOTP Bot &amp; Bridge</td><td>Silent 5-minute Enctoken health probes, zero-drop hot-swap, Mon–Fri Auto-TOTP scheduler, dynamic banner price pills (active recordings only), collapsible tool panel, and <code>keep_recording.py</code> zero-gap rebuild bridge.</td></tr>
</tbody>
</table>
</div>

<h2>Engine Comparison</h2>
<div class="tw">
<table>
<thead><tr><th>Feature</th><th>Zerodha Kite (Primary · 5057)</th><th>Delta Exchange India (Secondary · 5058)</th></tr></thead>
<tbody>
<tr><td>Markets Covered</td><td>227+ NFO / BFO / MCX scripts (Indices, F&amp;O Stocks, Commodities)</td><td>BTC · ETH (Daily 12:00 UTC)</td></tr>
<tr><td>Tabs &amp; Analytics</td><td>Overview/CVD · Candles &amp; Footprint · L2 Depth &amp; Tape · Straddle Desk · CVD HH/LL</td><td>Single-View CVD Matrix · Tradester Pro · Straddle Desk</td></tr>
<tr><td>Auth / Setup</td><td>Local Enctoken, Hot-Swap, or Mon–Fri Auto-TOTP Bot</td><td>Public WebSocket (Zero API Keys)</td></tr>
<tr><td>SQLite Database</td><td><code>ticks_YYYY-MM-DD.db</code> (WAL + Replay)</td><td><code>delta_ticks_YYYY-MM-DD.db</code> (WAL + Replay)</td></tr>
</tbody>
</table>
</div>

<h2 id="requirements">System &amp; Licensing Requirements</h2>
<div class="tw">
<table>
<thead><tr><th>Requirement</th><th>Details</th></tr></thead>
<tbody>
<tr><td>Operating System</td><td>Windows 10 / 11 (64-bit)</td></tr>
<tr><td>Package</td><td>Single compiled standalone executable (<code>voltrix_panel.exe</code>, built with Nuitka + PySide6) — no Python installation required</td></tr>
<tr><td>Network</td><td>Internet access for Zerodha Kite and/or Delta Exchange India WebSocket &amp; REST feeds</td></tr>
<tr><td>Credentials (Optional)</td><td>Delta Exchange runs with zero keys; Zerodha Kite creates a local <code>config.json</code> when you paste your enctoken or save Auto-TOTP settings (never share your personal <code>config.json</code>)</td></tr>
<tr><td>Storage</td><td>Writable folder for the local <code>recordings/</code> SQLite WAL databases</td></tr>
<tr><td>Activation</td><td>Copy your Machine ID (HWID) from the activation dialog, generate a signed token on the Voltrix Systems Air-Gapped Auth Portal, and paste it to unlock.</td></tr>
</tbody>
</table>
</div>

<h2 id="kite-slideshow">Zerodha Kite Screenshots <span class="sec-tag pri">Primary Engine · 5 Slides</span></h2>
<div class="vx-carousel" id="vx-slider" tabindex="0" aria-label="Zerodha Kite Screenshots Slideshow">
  <div class="vx-carousel-hd">
    <span class="vx-carousel-title">Zerodha Kite · Port 5057</span>
    <span class="vx-carousel-count" id="vx-scount">1 / 5</span>
  </div>
  <div class="vx-carousel-stage">
    <button class="vx-snav prev" type="button" aria-label="Previous screenshot" onclick="vxSlide(-1)">&#8249;</button>
    <div class="vx-slide active" data-cap="<b>1. Overview &amp; CVD Desk:</b> Dual-pane HiDPI Price vs CVD overlay with live HUD (Px O→C, VWAP, B/S VW, Eq Px, Kyle Fair), active-recording banner pills, and Tradester Pro levels.">
      <img src="/assets/voltrix-kite-2.png" alt="Voltrix Zerodha Kite Overview and CVD Desk with HiDPI Price vs CVD overlay chart">
    </div>
    <div class="vx-slide" data-cap="<b>2. Candles &amp; Footprint:</b> 5m / 15m / 30m orderflow candles for Futures and Options (CE+PE), synced crosshair tooltips, POC markers, traps, ΔOI, CNVD, and click-to-pin level-wise Footprint ladder.">
      <img src="/assets/voltrix-kite-3.png" alt="Voltrix Zerodha Kite Candles and level-wise Footprint tab">
    </div>
    <div class="vx-slide" data-cap="<b>3. Live L2 Depth &amp; Tape:</b> Full 5-level Bid/Ask depth ladders for FUT, CE and PE with TBQ/TSQ, POC volume nodes, passive absorption walls, and aggressor-classified trade tape.">
      <img src="/assets/voltrix-kite-4.png" alt="Voltrix Zerodha Kite Live L2 Depth and aggressor trade tape">
    </div>
    <div class="vx-slide" data-cap="<b>4. Straddle Desk Analytics:</b> Full-session HiDPI Straddle chart with Short/Long Target &amp; Stop-Loss lines, right-axis price pills, ±1σ VWAP band, Time-Adj IV%, exact Black-76 P&amp;L attribution, and Greeks.">
      <img src="/assets/voltrix-kite-1.png" alt="Voltrix Zerodha Kite Straddle Desk with Target and Stop-Loss lines">
    </div>
    <div class="vx-slide" data-cap="<b>5. CVD HH / LL Extremes:</b> Clickable FUT/CE/PE sync OHLC cards, Open IV &amp; DTE, Sync SF High/Low/Current with IVs, and 15s-grouped Major Higher Highs / Lower Lows comparing Actual vs Equivalent Price.">
      <img src="/assets/voltrix-kite-5.png" alt="Voltrix Zerodha Kite CVD Higher Highs and Lower Lows Extremes tab">
    </div>
    <button class="vx-snav next" type="button" aria-label="Next screenshot" onclick="vxSlide(1)">&#8250;</button>
  </div>
  <div class="vx-carousel-cap">
    <p id="vx-scap"><b>1. Overview &amp; CVD Desk:</b> Dual-pane HiDPI Price vs CVD overlay with live HUD (Px O→C, VWAP, B/S VW, Eq Px, Kyle Fair), active-recording banner pills, and Tradester Pro levels.</p>
    <div class="vx-dots" id="vx-dots">
      <button class="vx-dot active" type="button" aria-label="Slide 1" onclick="vxGo(0)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 2" onclick="vxGo(1)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 3" onclick="vxGo(2)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 4" onclick="vxGo(3)"></button>
      <button class="vx-dot" type="button" aria-label="Slide 5" onclick="vxGo(4)"></button>
    </div>
  </div>
  <div class="vx-thumbs" id="vx-thumbs">
    <button class="vx-thumb active" type="button" onclick="vxGo(0)"><img src="/assets/voltrix-kite-2.png" alt="Overview"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(1)"><img src="/assets/voltrix-kite-3.png" alt="Footprint"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(2)"><img src="/assets/voltrix-kite-4.png" alt="L2 Depth"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(3)"><img src="/assets/voltrix-kite-1.png" alt="Straddle Desk"></button>
    <button class="vx-thumb" type="button" onclick="vxGo(4)"><img src="/assets/voltrix-kite-5.png" alt="CVD HH/LL"></button>
  </div>
</div>

<div class="note"><strong>Disclaimer:</strong> Market data, orderflow signals, and analytics provided by Voltrix Tick Decoder Lite are strictly for educational and research purposes only and do not constitute SEBI-registered financial or investment advice. Exchange names (NSE, BSE, MCX, Delta Exchange) are trademarks of their respective owners.</div>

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
  <div class="vx-lb-hint">Scroll to pan · Ctrl+Wheel or +/− to zoom · Double-click to toggle 1:1 / Fit · ←/→ switch · Esc to close</div>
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
  function start(){stop();timer=setInterval(function(){show(idx+1);},5500);}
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

  /* Enhanced Human-Readable Zoom Lightbox */
  var lb=document.getElementById("vx-lb"),
      stage=document.getElementById("vx-lb-stage"),
      im=document.getElementById("vx-lb-img"),
      titleEl=document.getElementById("vx-lb-title"),
      pctEl=document.getElementById("vx-lb-pct"),
      btnPrev=document.getElementById("vx-lb-prev"),
      btnNext=document.getElementById("vx-lb-next"),
      gallery=[].slice.call(document.querySelectorAll(".vx .shot img, #vx-slider .vx-slide img")),
      lbIdx=0, scale=1, natW=1200;

  function applyScale(s){
    scale=Math.max(0.4,Math.min(3.0,Math.round(s*100)/100));
    im.style.width=Math.round(natW*scale)+"px";
    pctEl.textContent=Math.round(scale*100)+"%";
  }
  function fitReadable(){
    var avail=Math.max(320,stage.clientWidth-40);
    /* Open at comfortable readable width (~95% viewport width up to native size) */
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
    titleEl.textContent=(lbIdx+1)+" / "+gallery.length+" — "+(el.alt||"Screenshot");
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
    el.title="Click to enlarge & zoom";
    el.addEventListener("click",function(e){e.stopPropagation();openAt(i);});
  });

  btnPrev.addEventListener("click",function(){openAt(lbIdx-1);});
  btnNext.addEventListener("click",function(){openAt(lbIdx+1);});
  document.getElementById("vx-lb-in").addEventListener("click",function(){applyScale(scale+0.25);});
  document.getElementById("vx-lb-out").addEventListener("click",function(){applyScale(scale-0.25);});
  document.getElementById("vx-lb-fit").addEventListener("click",fitReadable);
  document.getElementById("vx-lb-orig").addEventListener("click",function(){applyScale(1);});
  document.getElementById("vx-lb-close").addEventListener("click",closeLb);

  /* Click backdrop (not image) closes */
  stage.addEventListener("click",function(e){ if(e.target===stage && !moved) closeLb(); });

  /* Double-click toggles Fit <-> 100% native size */
  im.addEventListener("dblclick",function(e){
    e.stopPropagation();
    if(scale < 0.98) applyScale(1);
    else fitReadable();
  });

  /* Ctrl/Meta + Wheel zoom */
  stage.addEventListener("wheel",function(e){
    if(e.ctrlKey || e.metaKey){
      e.preventDefault();
      applyScale(scale + (e.deltaY < 0 ? 0.18 : -0.18));
    }
  },{passive:false});

  /* Drag-to-pan when zoomed */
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
