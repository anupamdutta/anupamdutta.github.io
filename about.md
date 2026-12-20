---
layout: page
title: About
permalink: /about/
---

<style>
.ab{--bd:rgba(148,163,184,.22);--ac:#38bdf8;--tx:#cbd5e1;--mu:#94a3b8;color:var(--tx);line-height:1.7}
.ab *{box-sizing:border-box}
.ab h2{margin:40px 0 14px;font-size:22px;border-bottom:1px solid var(--bd);padding-bottom:8px}
.ab .hero{padding:28px;border:1px solid var(--bd);border-radius:12px;background:linear-gradient(135deg,rgba(56,189,248,.08),rgba(15,23,42,.85))}
.ab .hero .lead{font-size:18px;color:#f1f5f9;margin:0 0 12px}
.ab .hero p{margin:0 0 10px}.ab .hero p:last-child{margin:0}
.ab .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:14px;margin:18px 0}
.ab .stat{border:1px solid var(--bd);border-radius:10px;padding:16px;background:rgba(15,23,42,.6)}
.ab .stat b{display:block;font-size:22px;color:var(--ac)}
.ab .stat span{font-size:12px;color:var(--mu);text-transform:uppercase;letter-spacing:.06em}
.ab .tw{overflow-x:auto;border:1px solid var(--bd);border-radius:10px}
.ab table{width:100%;border-collapse:collapse;font-size:14px;margin:0}
.ab th{background:rgba(56,189,248,.1);color:var(--ac);text-align:left;font-size:12px;letter-spacing:.08em;text-transform:uppercase;padding:12px 16px;border-bottom:1px solid var(--bd)}
.ab td{padding:13px 16px;vertical-align:top;border-bottom:1px solid var(--bd);color:#e2e8f0 !important;background:transparent}
.ab tr:last-child td{border-bottom:0}
.ab tbody tr:nth-child(even){background:rgba(148,163,184,.05)}
.ab td:first-child{font-weight:600;color:#fff !important;white-space:nowrap}
.ab td code{color:#7dd3fc !important}
.ab .shots{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:18px;margin-top:18px}
.ab .shot{border:1px solid var(--bd);border-radius:10px;padding:14px;background:rgba(15,23,42,.65)}
.ab .shot h3{margin:0 0 10px;font:600 12px ui-monospace,Consolas,monospace;letter-spacing:.06em;text-transform:uppercase;color:var(--ac)}
.ab .shot img{width:100%;display:block;border-radius:6px;border:1px solid #1e2d47}
.ab .cta{margin-top:20px}
.ab .btn{display:inline-block;padding:11px 22px;border-radius:8px;font-weight:600;font-size:14px;text-decoration:none;background:linear-gradient(135deg,#16a34a,#15803d);color:#fff;box-shadow:0 4px 18px rgba(34,197,94,.3)}
.ab ul.pl{padding-left:20px}.ab ul.pl li{margin:6px 0}
.ab .contact{border:1px solid var(--bd);border-radius:10px;padding:18px 22px;background:rgba(15,23,42,.6)}
.ab .contact p{margin:4px 0}
</style>

<div class="ab">

<div class="hero">
  <p class="lead">I am <strong>Anupam Dutta</strong>. This is not a blog — it is a Quant Research Lab.</p>
  <p>Trading is not just what I do. It is how I think.</p>
  <p>I didn't start in the markets. For over a decade I worked as a mechanical engineer at multinational companies, solving technical problems and managing complex systems. But I wanted something different: the ability to make decisions and live with their outcomes.</p>
  <p>In April 2019, I committed fully to the Indian equity index options market, with Nifty50 as my primary arena.</p>
</div>

<div class="stats">
  <div class="stat"><b>10+ yrs</b><span>Mechanical engineering</span></div>
  <div class="stat"><b>Since 2019</b><span>Full-time options trader</span></div>
  <div class="stat"><b>Nifty50</b><span>Primary arena</span></div>
  <div class="stat"><b>Black-76</b><span>Pricing framework</span></div>
</div>

<h2>Research Focus</h2>
<ul class="pl">
  <li>Open Interest shifts</li>
  <li>Implied Volatility structure</li>
  <li>Volatility surface behavior</li>
  <li>Dealer positioning and gamma flows</li>
</ul>

<h2>What I Built: Voltrix Tick Decoder Lite</h2>
<p>Over time, this research evolved into a structured framework and a working product. <strong>Voltrix Tick Decoder Lite</strong> is a standalone Windows desktop suite that decodes real-time orderflow and options analytics for <strong>Zerodha Kite</strong> (NIFTY, SENSEX, CRUDEOIL, NATURALGAS) and <strong>Delta Exchange India</strong> (BTC, ETH) from one unified control panel.</p>

<div class="tw" style="margin-top:16px">
<table>
<thead><tr><th>Module</th><th>What it does</th></tr></thead>
<tbody>
<tr><td>CVD Intelligence Matrix</td><td>Live orderflow across FUT/Spot, Call (CE) and Put (PE) legs: CVD Open/High/Low/Live, CVD VWAP, Net CVD, 5m/15m imbalance and Price vs CVD overlays.</td></tr>
<tr><td>Black-76 Straddle Desk</td><td>Synchronized pair IV, Straddle VWAP (±1σ), live Greeks, RV/IV ratios and exact P&amp;L attribution (Gamma + Theta + Vega).</td></tr>
<tr><td>Tradester Pro</td><td>Long-only CE/PE entries, targets and stop-losses, gated by real-time Net CVD alignment and 5-minute flow checks.</td></tr>
<tr><td>Recording &amp; Replay</td><td>Multi-stream tick history stored in daily SQLite WAL databases for instant post-market replay.</td></tr>
<tr><td>Licensing</td><td>Offline RSA-2048 hardware-locked activation, verified locally.</td></tr>
</tbody>
</table>
</div>

<div class="shots">
  <div class="shot"><h3>Unified Control Panel</h3><img src="/assets/voltrix-unified-panel.png" alt="Voltrix Unified Control Panel"></div>
  <div class="shot"><h3>Zerodha Kite Terminal</h3><img src="/assets/voltrix-kite-ui.png" alt="Voltrix Zerodha Kite terminal"></div>
</div>

<div class="cta"><a class="btn" href="/voltrix-tick-decoder-lite/">View Voltrix Tick Decoder Lite →</a></div>

<h2>Who It Is For</h2>
<p>The tools are intended for advanced option traders, quantitative researchers and derivatives professionals. To make practical use of the outputs, users should have a sound understanding of:</p>
<ul class="pl">
  <li>Black-76 / Black-Scholes option pricing</li>
  <li>Synthetic Futures and Put-Call Parity dynamics</li>
  <li>Implied Volatility skew and smile structure</li>
  <li>Option Greeks and dynamic dealer hedging</li>
  <li>Indian F&amp;O market microstructure</li>
</ul>
<p>For traders who wish to understand the underlying mathematical framework and its practical application, I also conduct a structured training program covering the theory, quantitative concepts and real-market implementation.</p>

<h2>Philosophy</h2>
<p>I don't believe in prediction. I believe in:</p>
<ul class="pl">
  <li>Understanding what is priced in</li>
  <li>Identifying where pressure builds</li>
  <li>Acting only when asymmetry is visible</li>
</ul>
<p><em>Markets cannot be mastered. But a process can be built.</em></p>

<h2>Contact</h2>
<div class="contact">
  <p><strong>Anupam Dutta</strong></p>
  <p>📧 <a href="mailto:dutta.anupam.02@gmail.com">dutta.anupam.02@gmail.com</a></p>
  <p>☎️ +91-8240775462</p>
</div>

</div>