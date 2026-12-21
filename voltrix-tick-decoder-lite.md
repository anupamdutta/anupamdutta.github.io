---
layout: page
title: Voltrix Tick Decoder Lite - Unified Suite
permalink: /voltrix-tick-decoder-lite/
image: /assets/voltrix-kite-1.png
description: Pro-grade real-time CVD orderflow, Footprint, L2 Depth, and Black-76 Straddle analytics for Zerodha Kite (primary, 227+ NFO/BFO/MCX scripts) with Delta Exchange India BTC/ETH support.
---

<style>
.vx{--bd:rgba(148,163,184,.22);--ac:#38bdf8;--ac2:#0ea5e9;--ok:#4ade80;--warn:#fbbf24;--tx:#cbd5e1;--mu:#94a3b8;color:var(--tx);line-height:1.65}
.vx *{box-sizing:border-box}
.vx .hero{padding:30px;border:1px solid rgba(56,189,248,.32);border-radius:14px;background:radial-gradient(circle at top right,rgba(56,189,248,.14),transparent 52%),linear-gradient(135deg,rgba(14,22,38,.96),rgba(7,11,20,.98));margin-bottom:18px;box-shadow:0 12px 36px rgba(2,6,23,.45)}
.vx .badges{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.vx .badge{font:700 10.5px/1 ui-monospace,Consolas,monospace;letter-spacing:.06em;padding:6px 11px;border-radius:999px;border:1px solid;text-transform:uppercase}
.vx .b1{color:#7dd3fc;border-color:#38bdf8;background:rgba(56,189,248,.14)}
.vx .b2{color:#fbbf24;border-color:rgba(245,158,11,.55);background:rgba(251,191,36,.08)}
.vx .b3{color:#4ade80;border-color:rgba(34,197,94,.55);background:rgba(34,197,94,.1)}
.vx .b4{color:#c084fc;border-color:rgba(168,85,247,.55);background:rgba(168,85,247,.1)}
.vx .hero h1{margin:0 0 10px;font-size:28px;line-height:1.2;color:#f8fafc;letter-spacing:-.01em}
.vx .hero p{font-size:15.5px;margin:0;color:#cbd5e1;max-width:78ch}
.vx .cta{margin-top:22px;display:flex;gap:12px;flex-wrap:wrap}
.vx .btn{display:inline-flex;align-items:center;gap:8px;padding:11px 22px;border-radius:8px;font-weight:700;font-size:14px;text-decoration:none;transition:transform .15s,box-shadow .15s}
.vx .btn:hover{transform:translateY(-1px)}
.vx .btn-p{background:linear-gradient(135deg,#16a34a,#15803d);color:#fff;box-shadow:0 4px 18px rgba(34,197,94,.3)}
.vx .btn-s{border:1px solid rgba(56,189,248,.5);color:#7dd3fc;background:rgba(56,189,248,.08)}
.vx .btn-g{border:1px solid var(--bd);color:var(--tx)}

.vx .kpi-strip{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin:18px 0 8px}
.vx .kpi{border:1px solid var(--bd);border-radius:10px;padding:14px 16px;background:rgba(15,23,42,.68)}
.vx .kpi b{display:block;font:800 22px/1.1 ui-monospace,Consolas,monospace;color:#38bdf8}
.vx .kpi span{display:block;margin-top:4px;font-size:12px;color:var(--mu)}

.vx h2{margin:42px 0 14px;font-size:21px;color:#f8fafc;border-bottom:1px solid var(--bd);padding-bottom:8px;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.vx .sec-tag{font:700 10px/1 ui-monospace,Consolas,monospace;letter-spacing:.08em;padding:4px 8px;border-radius:5px;text-transform:uppercase}
.vx .sec-tag.pri{color:#070b14;background:#38bdf8}
.vx .sec-tag.sec{color:#fbbf24;border:1px solid rgba(245,158,11,.5);background:rgba(245,158,11,.1)}

/* Primary Kite Slideshow */
.vx .slider{border:1px solid rgba(56,189,248,.38);border-radius:12px;background:rgba(10,16,30,.9);overflow:hidden;box-shadow:0 10px 30px rgba(2,6,23,.45)}
.vx .slider-hd{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 14px;border-bottom:1px solid var(--bd);background:rgba(15,23,42,.85);flex-wrap:wrap}
.vx .slider-title{font:700 12px ui-monospace,Consolas,monospace;letter-spacing:.06em;text-transform:uppercase;color:#38bdf8}
.vx .slider-count{font:600 11.5px ui-monospace,Consolas,monospace;color:var(--mu)}
.vx .slider-stage{position:relative;background:#070b14;overflow:hidden;aspect-ratio:16/9}
.vx .slide{position:absolute;inset:0;opacity:0;pointer-events:none;transition:opacity .35s ease;display:flex;align-items:center;justify-content:center}
.vx .slide.active{opacity:1;pointer-events:auto}
.vx .slide img{width:100%;height:100%;object-fit:contain;display:block;cursor:zoom-in}
.vx .snav{position:absolute;top:50%;transform:translateY(-50%);z-index:4;width:40px;height:40px;border-radius:999px;border:1px solid rgba(148,163,184,.35);background:rgba(7,11,20,.78);color:#f8fafc;font-size:22px;line-height:1;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:background .15s,border-color .15s}
.vx .snav:hover{background:rgba(56,189,248,.22);border-color:#38bdf8}
.vx .snav.prev{left:12px}
.vx .snav.next{right:12px}
.vx .slider-cap{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px 16px;border-top:1px solid var(--bd);flex-wrap:wrap}
.vx .slider-cap p{margin:0;font-size:13.5px;color:#e2e8f0}
.vx .slider-cap p b{color:#7dd3fc}
.vx .dots{display:flex;gap:7px;align-items:center}
.vx .dot{width:9px;height:9px;border-radius:999px;border:0;padding:0;background:rgba(148,163,184,.35);cursor:pointer;transition:all .2s}
.vx .dot.active{width:24px;background:#38bdf8}
.vx .thumbs{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:8px;padding:10px 14px 14px;background:rgba(7,11,20,.65);border-top:1px solid rgba(148,163,184,.12)}
.vx .thumb{border:1px solid var(--bd);border-radius:6px;overflow:hidden;padding:0;background:#070b14;cursor:pointer;opacity:.55;transition:opacity .15s,border-color .15s}
.vx .thumb:hover{opacity:.85}
.vx .thumb.active{opacity:1;border-color:#38bdf8;box-shadow:0 0 0 1px rgba(56,189,248,.4)}
.vx .thumb img{width:100%;height:62px;object-fit:cover;display:block}

/* Feature grid */
.vx .fgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:14px}
.vx .fcard{border:1px solid var(--bd);border-top:2px solid #38bdf8;border-radius:10px;padding:16px 18px;background:rgba(15,23,42,.62)}
.vx .fcard h3{margin:0 0 6px;font-size:14.5px;color:#f8fafc;display:flex;align-items:center;gap:8px}
.vx .fcard h3 code{font-size:11px;color:#7dd3fc;background:rgba(56,189,248,.12);padding:2px 6px;border-radius:4px}
.vx .fcard p{margin:0;font-size:13.2px;color:var(--mu)}

.vx .tw{overflow-x:auto;border:1px solid var(--bd);border-radius:10px}
.vx table{width:100%;border-collapse:collapse;font-size:14px;margin:0}
.vx th{background:rgba(56,189,248,.1);color:var(--ac);text-align:left;font-size:11.5px;letter-spacing:.08em;text-transform:uppercase;padding:12px 16px;border-bottom:1px solid var(--bd)}
.vx td{padding:13px 16px;vertical-align:top;border-bottom:1px solid var(--bd);color:#e2e8f0 !important;background:transparent}
.vx td *{color:inherit}.vx td code{color:#7dd3fc !important}
.vx tr:last-child td{border-bottom:0}
.vx tbody tr:nth-child(even){background:rgba(148,163,184,.04)}
.vx tbody tr:hover{background:rgba(56,189,248,.06)}
.vx td:first-child{font-weight:600;color:#ffffff !important;white-space:nowrap}
.vx td:first-child span{color:var(--ac) !important;font-family:ui-monospace,Consolas,monospace;margin-right:10px}
.vx code{font-size:12.5px}

.vx .shot{border:1px solid var(--bd);border-radius:10px;padding:14px;background:rgba(15,23,42,.62)}
.vx .shot.sec{border-color:rgba(245,158,11,.28)}
.vx .shot h3{margin:0 0 10px;font:700 12px ui-monospace,Consolas,monospace;letter-spacing:.06em;text-transform:uppercase;color:#38bdf8}
.vx .shot.sec h3{color:#fbbf24}
.vx .shot img{width:100%;display:block;border-radius:6px;border:1px solid #1e2d47;cursor:zoom-in;transition:opacity .15s}
.vx .shot img:hover{opacity:.92}
.vx .shot p{font-size:13px;color:var(--mu);margin:10px 2px 0}

.vx .note{margin-top:32px;padding:14px 18px;border-left:3px solid #f59e0b;background:rgba(245,158,11,.07);border-radius:0 8px 8px 0;font-size:13px;color:var(--mu)}
#vx-lb{position:fixed;inset:0;z-index:99999;background:rgba(2,6,23,.93);display:none;align-items:center;justify-content:center;padding:24px;cursor:zoom-out}
#vx-lb.on{display:flex}#vx-lb img{max-width:90vw;max-height:86vh;object-fit:contain;border-radius:8px;box-shadow:0 10px 50px rgba(0,0,0,.75);border:1px solid rgba(148,163,184,.3)}
#vx-lb b{position:absolute;top:14px;right:22px;color:#fff;font:400 34px/1 sans-serif}

@media (max-width:760px){
  .vx .kpi-strip{grid-template-columns:1fr 1fr}
  .vx .hero h1{font-size:22px}
  .vx .thumbs{grid-template-columns:repeat(5,minmax(0,1fr));gap:4px}
  .vx .thumb img{height:40px}
}
</style>

<div class="vx">

<div class="hero">
  <div class="badges">
    <span class="badge b1">Primary · Zerodha Kite · 227+ NFO / BFO / MCX</span>
    <span class="badge b3">HiDPI Canvas Charts · Zero Flicker</span>
    <span class="badge b2">Secondary · Delta Exchange India · BTC / ETH</span>
    <span class="badge b4">PySide6 · Windows 10/11 (64-bit)</span>
  </div>
  <h1>Voltrix Tick Decoder Lite — Pro Orderflow Suite</h1>
  <p>Built primarily for <strong>Zerodha Kite (Port 5057)</strong> across <strong>all 227+ NFO, BFO &amp; MCX instruments</strong> — combining live <strong>CVD Intelligence</strong>, <strong>Orderflow Candles &amp; Footprint</strong>, <strong>5-Level L2 Depth &amp; Tape</strong>, <strong>Black-76 Straddle Desk</strong>, and <strong>Major CVD HH/LL Extremes</strong> in one standalone Windows terminal. Also bundles a secondary isolated worker for <strong>Delta Exchange India (Port 5058)</strong> (BTC &amp; ETH perpetuals and daily 12:00 UTC options).</p>
  <div class="cta">
    <a class="btn btn-p" href="https://drive.google.com/file/d/1pukxy4KchoygDPYv_XzW0EDNdSygyHlg/view?usp=sharing" target="_blank" rel="noopener noreferrer">⬇ Download Voltrix Unified Suite (.exe)</a>
    <a class="btn btn-s" href="#kite-showcase">Explore Kite Showcase ↓</a>
    <a class="btn btn-g" href="#requirements">Requirements &amp; Licensing ↓</a>
  </div>
</div>

<div class="kpi-strip">
  <div class="kpi"><b>227+</b><span>NFO / BFO / MCX scripts loaded dynamically from <code>instruments.csv</code></span></div>
  <div class="kpi"><b>5 Tabs</b><span>Overview/CVD · Footprint · L2 Depth · Straddle Desk · CVD HH/LL</span></div>
  <div class="kpi"><b>60 FPS</b><span>Dual-layer HiDPI <code>&lt;canvas&gt;</code> charts — zero flicker, full-day history</span></div>
  <div class="kpi"><b>100% Local</b><span>SQLite WAL replay + offline RSA-2048 hardware-locked license</span></div>
</div>

<h2 id="kite-showcase">Zerodha Kite Terminal Showcase <span class="sec-tag pri">Primary Engine · Port 5057</span></h2>

<div class="slider" id="vx-slider" tabindex="0" aria-label="Zerodha Kite Screenshots Slideshow">
  <div class="slider-hd">
    <span class="slider-title">Zerodha Kite · Live Terminal Walkthrough</span>
    <span class="slider-count" id="vx-scount">1 / 5</span>
  </div>
  <div class="slider-stage">
    <button class="snav prev" type="button" aria-label="Previous screenshot" onclick="vxSlide(-1)">&#8249;</button>
    <div class="slide active" data-cap="<b>Overview &amp; CVD Desk:</b> Pro dual-pane HiDPI Price vs CVD overlay with live HUD (Px O→C, VWAP, Buy/Sell VWAP, Eq Px, Kyle Fair), dynamic active-recording banner pills, and Tradester Pro levels.">
      <img src="/assets/voltrix-kite-1.png" alt="Voltrix Zerodha Kite Overview and CVD Desk with HiDPI Price vs CVD overlay chart">
    </div>
    <div class="slide" data-cap="<b>Candles &amp; Footprint:</b> 5m / 15m / 30m orderflow candles for Futures and Options (CE+PE), synced crosshair tooltips, POC markers, traps, ΔOI, CNVD, and click-to-pin level-wise Footprint ladder.">
      <img src="/assets/voltrix-kite-2.png" alt="Voltrix Zerodha Kite Candles and level-wise Footprint tab">
    </div>
    <div class="slide" data-cap="<b>Live L2 Depth &amp; Tape:</b> Full 5-level Bid/Ask depth ladders for FUT, CE and PE with TBQ/TSQ, POC volume nodes, passive absorption walls, and aggressor-classified trade tape.">
      <img src="/assets/voltrix-kite-3.png" alt="Voltrix Zerodha Kite Live L2 Depth and aggressor trade tape">
    </div>
    <div class="slide" data-cap="<b>Straddle Desk Analytics:</b> Full-session HiDPI Straddle chart with Short/Long Target &amp; Stop-Loss lines, right-axis price pills, ±1σ VWAP band, Time-Adj IV%, exact Black-76 P&amp;L attribution, and Greeks.">
      <img src="/assets/voltrix-kite-4.png" alt="Voltrix Zerodha Kite Straddle Desk with Target and Stop-Loss lines">
    </div>
    <div class="slide" data-cap="<b>CVD HH / LL Extremes:</b> Clickable FUT/CE/PE sync OHLC cards, Open IV &amp; DTE, Sync SF High/Low/Current with IVs, and 15s-grouped Major Higher Highs / Lower Lows comparing Actual vs Equivalent Price.">
      <img src="/assets/voltrix-kite-5.png" alt="Voltrix Zerodha Kite CVD Higher Highs and Lower Lows Extremes tab">
    </div>
    <button class="snav next" type="button" aria-label="Next screenshot" onclick="vxSlide(1)">&#8250;</button>
  </div>
  <div class="slider-cap">
    <p id="vx-scap"><b>Overview &amp; CVD Desk:</b> Pro dual-pane HiDPI Price vs CVD overlay with live HUD (Px O→C, VWAP, Buy/Sell VWAP, Eq Px, Kyle Fair), dynamic active-recording banner pills, and Tradester Pro levels.</p>
    <div class="dots" id="vx-dots">
      <button class="dot active" type="button" aria-label="Slide 1" onclick="vxGo(0)"></button>
      <button class="dot" type="button" aria-label="Slide 2" onclick="vxGo(1)"></button>
      <button class="dot" type="button" aria-label="Slide 3" onclick="vxGo(2)"></button>
      <button class="dot" type="button" aria-label="Slide 4" onclick="vxGo(3)"></button>
      <button class="dot" type="button" aria-label="Slide 5" onclick="vxGo(4)"></button>
    </div>
  </div>
  <div class="thumbs" id="vx-thumbs">
    <button class="thumb active" type="button" onclick="vxGo(0)"><img src="/assets/voltrix-kite-1.png" alt="Overview"></button>
    <button class="thumb" type="button" onclick="vxGo(1)"><img src="/assets/voltrix-kite-2.png" alt="Footprint"></button>
    <button class="thumb" type="button" onclick="vxGo(2)"><img src="/assets/voltrix-kite-3.png" alt="L2 Depth"></button>
    <button class="thumb" type="button" onclick="vxGo(3)"><img src="/assets/voltrix-kite-4.png" alt="Straddle Desk"></button>
    <button class="thumb" type="button" onclick="vxGo(4)"><img src="/assets/voltrix-kite-5.png" alt="CVD HH/LL"></button>
  </div>
</div>

<h2>What's New in Zerodha Kite <span class="sec-tag pri">Latest Release</span></h2>
<div class="fgrid">
  <div class="fcard">
    <h3>All 227+ NFO / BFO / MCX Scripts <code>NEW</code></h3>
    <p>Dynamically indexes every NFO index &amp; F&amp;O stock option chain alongside <code>NIFTY</code>, <code>BANKNIFTY</code>, <code>FINNIFTY</code>, <code>MIDCPNIFTY</code>, <code>SENSEX</code>, <code>CRUDEOIL</code> and <code>NATURALGAS</code>. Includes an in-Admin <strong>Update Instruments CSV</strong> button.</p>
  </div>
  <div class="fcard">
    <h3>Pro HiDPI Canvas Charts <code>60 FPS</code></h3>
    <p>Upgraded both <strong>Price vs CVD Overlay</strong> and <strong>Straddle Desk</strong> to dual-layer HiDPI <code>&lt;canvas&gt;</code> rendering — eliminating flicker, jumping and history truncation across full NFO &amp; MCX sessions. Includes <code>ALL / 2H / 1H / 30M</code> range selectors.</p>
  </div>
  <div class="fcard">
    <h3>Straddle Target &amp; Stop-Loss Lines <code>PRO</code></h3>
    <p>Plot live dashed <strong>Entry</strong> (<code>Open</code> / <code>VWAP</code> / <code>Custom ₹</code>), green <strong>Target %</strong>, and red <strong>Stop-Loss %</strong> lines with right-axis price pills for both Short and Long Straddles inside the dedicated <strong>Straddle Desk</strong> tab.</p>
  </div>
  <div class="fcard">
    <h3>Candles &amp; Level-Wise Footprint <code>PORTED</code></h3>
    <p>5m / 15m / 30m orderflow candles for FUT and CE+PE with synced crosshairs, POC lines, 3× stacked imbalances, trapped-trader detection, ΔOI, CNVD and click-to-pin footprint inspection.</p>
  </div>
  <div class="fcard">
    <h3>Live L2 Depth &amp; Aggressor Tape <code>FULL 184B</code></h3>
    <p>5-level Bid/Ask depth ladders for FUT, CE and PE with TBQ/TSQ imbalance, POC volume nodes, passive iceberg absorption wall alerts and real-time aggressor-classified trade tape.</p>
  </div>
  <div class="fcard">
    <h3>CVD HH / LL Extremes Tab <code>REPLAY OK</code></h3>
    <p>Logs 15s-grouped Major CVD Higher Highs and Lower Lows comparing Actual Price vs Equivalent Price, paired with clickable FUT/CE/PE Sync OHLC cards, Open IV, DTE Open → Live, and Sync SF High/Low/Current.</p>
  </div>
  <div class="fcard">
    <h3>Precision Orderflow &amp; Start-Time DTE <code>AUDIT</code></h3>
    <p>Open DTE anchors to exact recording start time (not fixed 09:15). Separates undecayed session <code>px_vwap</code> from 20m-decayed Kyle-Lambda fair price, guards <code>Net CVD</code> gates against stale morning highs, and displays Buy/Sell VWAP in the live HUD.</p>
  </div>
  <div class="fcard">
    <h3>Dynamic Banner &amp; Collapsible Panel <code>UI</code></h3>
    <p>Top banner displays live price pills only for active recordings, adds a persistent <strong>Hide / Show Panel</strong> toggle, upgraded vector NSE/BSE/MCX badges, and improved mobile responsiveness.</p>
  </div>
  <div class="fcard">
    <h3>Auto-TOTP Bot &amp; Zero-Gap Bridge <code>OPS</code></h3>
    <p>5-minute Enctoken health probes, zero-drop hot-swap, Mon–Fri Auto-TOTP scheduler, and headless <code>keep_recording.py</code> bridge so live recordings continue uninterrupted during rebuilds.</p>
  </div>
</div>

<h2>Unified PySide6 Command Center</h2>
<div class="shot">
  <h3>PySide6 Control Panel · Compact Dark UI</h3>
  <img src="/assets/voltrix-unified-panel.png" alt="Voltrix Systems Unified Tick Decoder Suite Control Panel running Zerodha Kite on port 5057 and Delta Exchange on port 5058" />
  <p>Migrated from PyQt6 to a sleek, compact <strong>PySide6</strong> launcher managing isolated PIDs, dedicated log tabs (<code>All</code>, <code>Kite :5057</code>, <code>Delta :5058</code>), automatic session resume, and a shared local <code>recordings/</code> directory.</p>
</div>

<h2>Secondary Engine: Delta Exchange India <span class="sec-tag sec">Secondary · Port 5058</span></h2>
<div class="shot sec">
  <h3>Delta Exchange India Terminal · BTC / ETH Options &amp; Perps</h3>
  <img src="/assets/voltrix-delta-ui.png" alt="Voltrix Tick Decoder Lite Delta Exchange India Web UI showing BTC 47000 live CVD Intelligence, Tradester Pro, and Straddle Desk Analytics" />
  <p>Streams live public <code>BTC</code> and <code>ETH</code> perpetuals and daily 12:00 UTC options with zero API keys, exact taker-aggressor CVD, multi-strike recording and auto-resume.</p>
</div>

<h2>Engine Comparison</h2>
<div class="tw">
<table>
<thead><tr><th>Feature</th><th>Zerodha Kite (Primary · 5057)</th><th>Delta Exchange India (Secondary · 5058)</th></tr></thead>
<tbody>
<tr><td>Markets Covered</td><td>227+ NFO / BFO / MCX scripts (Indices, F&amp;O Stocks, Commodities)</td><td>BTC · ETH (Daily 12:00 UTC)</td></tr>
<tr><td>Dedicated Tabs</td><td>Overview/CVD · Candles &amp; Footprint · L2 Depth &amp; Tape · Straddle Desk · CVD HH/LL</td><td>Single-View CVD Matrix · Tradester Pro · Straddle Desk</td></tr>
<tr><td>Charts</td><td>HiDPI dual-layer <code>&lt;canvas&gt;</code> with TGT/SL lines &amp; live HUD</td><td>CVD Overlay &amp; Straddle Desk charts</td></tr>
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
<tr><td>Activation</td><td>Copy your Machine ID (HWID) from the matching PySide6 activation dialog, generate a signed token on the Voltrix Systems Air-Gapped Auth Portal, and paste it to unlock.</td></tr>
</tbody>
</table>
</div>

<div class="note"><strong>Disclaimer:</strong> Market data, orderflow signals, and analytics provided by Voltrix Tick Decoder Lite are strictly for educational and research purposes only and do not constitute SEBI-registered financial or investment advice. Exchange names (NSE, BSE, MCX, Delta Exchange) are trademarks of their respective owners.</div>

</div>

<div id="vx-lb" role="dialog" aria-label="Enlarged screenshot"><b>&times;</b><img alt=""></div>
<script>
(function(){
  var slides=document.querySelectorAll("#vx-slider .slide"),
      dots=document.querySelectorAll("#vx-dots .dot"),
      thumbs=document.querySelectorAll("#vx-thumbs .thumb"),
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
      if(e.key==="ArrowLeft") show(idx-1);
      else if(e.key==="ArrowRight") show(idx+1);
    });
    start();
  }
  var lb=document.getElementById("vx-lb"),im=lb.querySelector("img");
  document.querySelectorAll(".vx .shot img, #vx-slider .slide img").forEach(function(i){
    i.title="Click to enlarge";
    i.addEventListener("click",function(){im.src=i.src;im.alt=i.alt;lb.classList.add("on");});
  });
  lb.addEventListener("click",function(){lb.classList.remove("on");});
  document.addEventListener("keydown",function(e){if(e.key==="Escape")lb.classList.remove("on");});
})();
</script>
