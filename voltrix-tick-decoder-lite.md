---
layout: page
title: Voltrix Tick Decoder Lite
permalink: /voltrix-tick-decoder-lite/
---

<div class="product-header" style="margin-bottom: 28px;">
  <div style="display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px;">
    <span style="background: rgba(56,189,248,0.15); border: 1px solid #38bdf8; color: #38bdf8; padding: 4px 10px; border-radius: 9999px; font-size: 12px; font-family: monospace; font-weight: bold;">
      DELTA EXCHANGE INDIA · BTC / ETH
    </span>
    <span style="background: rgba(34,197,94,0.15); border: 1px solid #22c55e; color: #4ade80; padding: 4px 10px; border-radius: 9999px; font-size: 12px; font-family: monospace; font-weight: bold;">
      EXACT TAKER-AGGRESSOR CVD
    </span>
    <span style="background: rgba(168,85,247,0.15); border: 1px solid #a855f7; color: #c084fc; padding: 4px 10px; border-radius: 9999px; font-size: 12px; font-family: monospace; font-weight: bold;">
      BLACK-76 STRADDLE DESK
    </span>
    <span style="background: rgba(251,191,36,0.15); border: 1px solid #f59e0b; color: #fbbf24; padding: 4px 10px; border-radius: 9999px; font-size: 12px; font-family: monospace; font-weight: bold;">
      WINDOWS 10 / 11 (64-BIT)
    </span>
  </div>

  <p style="font-size: 16px; color: #cbd5e1; line-height: 1.6; margin-top: 6px;">
    <strong>Voltrix Tick Decoder Lite V1.1</strong> is a real-time orderflow and options analytics terminal for <strong>Delta Exchange India</strong> BTC and ETH perpetual futures and daily 12:00 UTC options. Built with zero API-key setup on public WebSocket feeds, it decodes exact taker-aggressor Cumulative Volume Delta (CVD), synchronized pair Implied Volatility, and Black-76 Straddle Desk attribution directly on your desktop.
  </p>

  <div style="margin-top: 20px; display: flex; gap: 12px; flex-wrap: wrap;">
    <a href="https://drive.google.com/file/d/1XoC2sxBRmsj3j1czXSvn2t_Cc5WKsKlv/view?usp=sharing" target="_blank" rel="noopener noreferrer"
       style="display: inline-flex; align-items: center; gap: 8px; background: linear-gradient(135deg, #15803d 0%, #166534 100%); border: 1px solid #22c55e; color: #ffffff; padding: 10px 22px; border-radius: 6px; text-decoration: none; font-family: monospace; font-size: 14px; font-weight: bold; box-shadow: 0 0 16px rgba(34,197,94,0.35); transition: 0.2s;">
      <svg height="18" width="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
        <polyline points="7 10 12 15 17 10"></polyline>
        <line x1="12" y1="15" x2="12" y2="3"></line>
      </svg>
      Download Voltrix Tick Decoder Lite
    </a>

    <a href="#requirements"
       style="display: inline-flex; align-items: center; gap: 8px; background: rgba(15,23,42,0.8); border: 1px solid rgba(56,189,248,0.3); color: #38bdf8; padding: 10px 18px; border-radius: 6px; text-decoration: none; font-family: monospace; font-size: 14px; transition: 0.2s;">
      System &amp; Licensing Requirements ↓
    </a>
  </div>
</div>

---

## Core Capabilities

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 16px; margin: 24px 0;">

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 1. EXACT TAKER-AGGRESSOR CVD ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Streams live <code>all_trades</code> from Delta Exchange India using native <code>buyer_role</code> / <code>seller_role</code> flags. Tracks CVD Open, High, Low, Live, VWAP, Net CVD (High + Low), 5m/15m imbalance, divergences, and absorption across FUT, CE, and PE legs.
    </p>
  </div>

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 2. BLACK-76 STRADDLE DESK ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Computes synchronized pair IV (3 decimal places), Straddle VWAP (&plusmn;1&sigma; bands), live Greeks, Parkinson Realized Vol vs Implied Vol (VR ratio), and exact Black-76 P&amp;L attribution (Gamma/Spot + Theta + Vega).
    </p>
  </div>

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 3. MULTI-STREAM &amp; SQLITE REPLAY ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Record multiple strike/expiry pairs simultaneously over a single WebSocket connection. Every event is persisted locally in daily SQLite WAL databases with instant session replay and auto-resume support.
    </p>
  </div>

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 4. TRADESTER PRO GATE ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Calculates projected SF range levels and long-only CE/PE buy entries, targets, and valuation stop-losses gated by real-time FUT/CE/PE Net CVD alignment and 5-minute orderflow imbalance.
    </p>
  </div>

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 5. ZERO API KEYS REQUIRED ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Connects directly to public Delta Exchange India REST &amp; WebSocket endpoints—no exchange API keys, trading permissions, or credentials needed. Includes a built-in PyQt6 desktop control panel and local web UI on port <code>5058</code>.
    </p>
  </div>

  <div style="background: rgba(15,23,42,0.7); border: 1px solid rgba(56,189,248,0.25); border-radius: 8px; padding: 20px;">
    <div style="color: #38bdf8; font-family: monospace; font-weight: bold; font-size: 14px; margin-bottom: 8px;">
      [ 6. AIR-GAPPED LICENSING ]
    </div>
    <p style="font-size: 13px; color: #cbd5e1; margin: 0; line-height: 1.6;">
      Protected by offline RSA-2048 hardware-locked daily activation tokens verified 100% locally with anti-clock-rollback protection.
    </p>
  </div>

</div>

---

<a id="requirements"></a>
## System &amp; Licensing Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Package:** Single standalone executable (`delta_lite_server.exe`) — no Python installation required
- **Network:** Internet access for Delta Exchange India public REST &amp; WebSocket feeds
- **Storage:** Writable folder for local `recordings/` SQLite databases
- **Activation:** Copy your Machine ID (HWID) from the activation dialog, generate a daily signed token on the Voltrix Systems Air-Gapped Auth Portal, and paste it to unlock.

---

> **Disclaimer:** Market data, orderflow signals, and analytics provided by Voltrix Tick Decoder Lite are strictly for educational and research purposes only and do not constitute financial or investment advice.
