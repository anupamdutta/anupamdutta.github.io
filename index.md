---
layout: home

---

<style>
.hm{--bd:rgba(148,163,184,.22);--ac:#38bdf8;--tx:#cbd5e1;--mu:#94a3b8;color:var(--tx);line-height:1.7}
.hm *{box-sizing:border-box}
.hm h2{margin:44px 0 16px;font-size:22px;border-bottom:1px solid var(--bd);padding-bottom:8px}
.hm .hero{display:flex;gap:24px;align-items:center;flex-wrap:wrap;padding:28px;border:1px solid var(--bd);border-radius:14px;background:linear-gradient(135deg,rgba(56,189,248,.10),rgba(15,23,42,.88))}
.hm .hero img{width:104px;height:104px;border-radius:50%;object-fit:cover;border:2px solid var(--ac);box-shadow:0 0 18px rgba(56,189,248,.4)}
.hm .eyebrow{font:600 11px ui-monospace,Consolas,monospace;letter-spacing:.14em;text-transform:uppercase;color:var(--ac);margin-bottom:6px}
.hm .hero h1{margin:0 0 6px;font-size:28px;color:#f8fafc;line-height:1.25}
.hm .hero p{margin:0 0 14px;color:var(--tx)}
.hm .btns{display:flex;gap:10px;flex-wrap:wrap}
.hm .btn{display:inline-block;padding:10px 20px;border-radius:8px;font-weight:600;font-size:14px;text-decoration:none}
.hm .btn-p{background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;box-shadow:0 4px 16px rgba(14,165,233,.3)}
.hm .btn-s{border:1px solid var(--bd);color:var(--tx)}
.hm .quote{margin:22px 0 0;font-size:18px;font-style:italic;color:#e2e8f0;text-align:center}
.hm .chart{text-align:center;margin-top:8px}
.hm .chart img{width:100%;max-width:560px;border-radius:12px;border:1px solid rgba(56,189,248,.25);box-shadow:0 10px 30px rgba(0,0,0,.6)}
.hm .chart p{margin:10px 0 0;font:13px ui-monospace,Consolas,monospace;color:var(--mu)}
.hm .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
.hm .card{border:1px solid var(--bd);border-radius:12px;padding:20px;background:rgba(15,23,42,.6);transition:transform .15s,border-color .15s}
.hm .card:hover{transform:translateY(-2px);border-color:rgba(56,189,248,.5)}
.hm .card .ic{font:700 12px ui-monospace,Consolas,monospace;color:var(--ac);letter-spacing:.1em;margin-bottom:8px}
.hm .card h3{margin:0 0 6px;font-size:17px;color:#f1f5f9}
.hm .card p{margin:0;font-size:14px;color:var(--mu)}
.hm .steps{counter-reset:s;list-style:none;padding:0;margin:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
.hm .steps li{counter-increment:s;border:1px solid var(--bd);border-radius:10px;padding:16px 16px 16px 54px;position:relative;background:rgba(15,23,42,.5);margin:0}
.hm .steps li:before{content:counter(s);position:absolute;left:14px;top:14px;width:28px;height:28px;border-radius:50%;background:rgba(56,189,248,.15);color:var(--ac);font-weight:700;text-align:center;line-height:28px}
.hm .feat{display:flex;gap:20px;align-items:center;flex-wrap:wrap;border:1px solid rgba(56,189,248,.35);border-radius:14px;padding:24px;background:linear-gradient(135deg,rgba(34,197,94,.08),rgba(15,23,42,.85))}
.hm .feat div{flex:1 1 320px}
.hm .feat h3{margin:0 0 6px;font-size:20px;color:#f8fafc}
.hm .feat p{margin:0;color:var(--tx);font-size:14.5px}
.hm .posts{list-style:none;padding:0;margin:0}
.hm .posts li{padding:14px 0;border-bottom:1px solid var(--bd)}
.hm .posts li:last-child{border-bottom:0}
.hm .posts .post-meta{font:12px ui-monospace,Consolas,monospace;color:var(--mu)}
.hm .posts h3{margin:2px 0 6px;font-size:17px}
.hm .principle{margin-top:44px;padding:24px;text-align:center;border:1px solid var(--bd);border-radius:12px;background:rgba(15,23,42,.6);font-size:17px;color:#e2e8f0}
.hm .principle b{display:block;font:600 11px ui-monospace,Consolas,monospace;letter-spacing:.14em;color:var(--ac);text-transform:uppercase;margin-bottom:8px}
</style>

<div class="hm">

<div class="hero">
  <img src="/assets/anupam.png" alt="Anupam Dutta">
  <div>
    <div class="eyebrow">GammaGrid Insights · Quant Research Lab</div>
    <h1>Hello, I am Anupam Dutta.</h1>
    <p>I work on volatility structure, gamma positioning and systematic option pricing.<br>Threads: <a href="https://www.threads.net/@gammagrid">@gammagrid</a></p>
    <div class="btns">
      <a class="btn btn-p" href="/about/">About me →</a>
      <a class="btn btn-s" href="/voltrix-tick-decoder-lite/">Voltrix Tick Decoder Lite</a>
    </div>
  </div>
</div>

<p class="quote">“Market structure is not random.”</p>

<h2>Net GEX Flow Analytics</h2>
<div class="chart">
  <img src="/assets/daily/{{ site.data.latest.image }}" alt="Net GEX flow, Nifty50 option chain">
  <p>EOD Nifty50 Option Chain on {{ site.data.latest.date }}</p>
</div>

<h2>Featured Product</h2>
<div class="feat">
  <div>
    <div class="eyebrow">Windows Desktop Suite</div>
    <h3>Voltrix Tick Decoder Lite</h3>
    <p>Real-time CVD orderflow and Black-76 straddle analytics for Zerodha Kite and Delta Exchange India, in one unified control panel.</p>
  </div>
  <a class="btn btn-p" href="/voltrix-tick-decoder-lite/">View product →</a>
</div>

<h2>What I Study</h2>
<p>I don’t predict direction. I track <strong>pressure, positioning and volatility expansion</strong>.</p>
<div class="grid">
  <div class="card"><div class="ic">01 · IV</div><h3>IV Analysis</h3><p>Understanding expansion, compression and mispricing.</p></div>
  <div class="card"><div class="ic">02 · GAMMA</div><h3>Gamma Structure</h3><p>Where dealers are forced to hedge, and where markets get pinned or pushed.</p></div>
  <div class="card"><div class="ic">03 · FLOW</div><h3>Liquidity-Driven Moves</h3><p>Structural inefficiencies and the flows behind them.</p></div>
  <div class="card"><div class="ic">04 · LOGS</div><h3>Trade Logs</h3><p>Actual executions. No hindsight. No storytelling.</p></div>
</div>

<h2>Framework</h2>
<p>This is not discretionary noise. It is a structured approach:</p>
<ol class="steps">
  <li>Observe volatility regime</li>
  <li>Map gamma exposure</li>
  <li>Identify forced flows</li>
  <li>Execute only when asymmetry exists</li>
</ol>

<h2>Recent Logs</h2>
<ul class="posts">
{% for post in site.posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %d, %Y" }}</span>
    <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
    <div>{% for tag in post.tags %}<span class="tag">{{ tag }}</span>{% endfor %}</div>
  </li>
{% endfor %}
</ul>

<div class="principle"><b>Operating Principle</b>Trade less. Observe more. Execute only when structure aligns.</div>

</div>