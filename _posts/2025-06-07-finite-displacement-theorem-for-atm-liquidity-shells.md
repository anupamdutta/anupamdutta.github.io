---
layout: post
title: "ATM Gamma Shell: A Testable Pinning vs Expansion Rule for Nifty Options"
date: 2026-06-07
tags: [NIFTY50, Gamma, Dealer Hedging, Strategy, Risk Management]
---

> **Status: research hypothesis, not a validated strategy.** This post defines the rule precisely and explains how to test it. No performance claims are made. Nothing here is investment advice.

## The idea in one paragraph

Gamma is concentrated at-the-money. When spot sits inside the cluster of strikes holding most of the open-interest gamma, hedging flows tend to dampen moves (if dealers are net long gamma) or amplify them (if net short). Once price travels far enough from where the structure was built, the stabilising effect fades. The question worth asking each morning is therefore practical: **is today a pinning day or an expansion day, and how much of the day's expected move has already been used?**

## Definitions

Let $F$ be the Synthetic Future (`SF = K + Call - Put`), $K_0$ the ATM strike, $k$ the strike interval (50 for Nifty), $T$ the time to expiry and $\sigma_K$ the Black-76 implied volatility at strike $K$.

**1. Expected move (EM).** Use the market's own number: the ATM straddle price. For reference, the ATM straddle is approximately

$$
\text{EM} \approx 0.8\,F\,\sigma\sqrt{T}
$$

**2. Displacement ratio.** How much of the expected move is already spent:

$$
R = \frac{|F_{\text{now}} - F_{\text{open}}|}{\text{EM}}
$$

**3. Shell gamma share.** Black-76 gamma per strike is

$$
\Gamma_K = \frac{e^{-rT}\,\varphi(d_1)}{F\,\sigma_K\sqrt{T}}
$$

Weight it by open interest and measure how much sits within one strike of ATM:

$$
G = \frac{\sum_{K \in [K_0-k,\,K_0+k]} \text{OI}_K\,\Gamma_K}{\sum_{\text{all }K} \text{OI}_K\,\Gamma_K}
$$

$G$ near 1 means gamma is highly concentrated at the money. $G$ low means it is spread across strikes.

> Open interest shows positions, not who holds them. Dealer sign (long or short gamma) is an assumption; treat $G$ as concentration, not as a certain direction of hedging.

## Decision rule (to be tested)

| Regime | Condition | Bias | Action |
|---|---|---|---|
| Pinned | $G \ge G_{hi}$ and $R < 0.5$ | Mean-reverting | Defined-risk premium selling (iron fly / iron condor), wings at ≥ 1× EM |
| Transition | $0.5 \le R < 1.0$ | Uncertain | No new premium selling; manage existing positions |
| Expansion | $R \ge 1.0$ or $G < G_{lo}$ | Trending | Do not sell premium; trade only with confirmed order flow (e.g. CVD alignment), or stand aside |

Starting thresholds to test, not to trust: $G_{hi}$ = top tercile of the historical $G$ distribution, $G_{lo}$ = bottom tercile.

## Risk rules (non-negotiable)

- Defined-risk structures only. No naked short options.
- Maximum loss per trade ≤ 0.5% of capital; maximum loss per day ≤ 1%.
- Exit when $R$ crosses 1.0, or at the stop, whichever comes first.
- No new entries in the final 45 minutes of an expiry day; gamma changes too fast.
- Skip event days (RBI, Budget, results of index heavyweights, global shocks).

## How to validate it

A rule like this is only worth trading if it survives a clean test.

1. **Data:** daily option-chain snapshots (OI, prices) and spot or SF at fixed times, ideally 3+ years including different volatility regimes.
2. **Compute $G$ and $R$** at a fixed time each day (for example 10:30 IST), using only information available at that time. No look-ahead.
3. **Outcome variables:** distance from the 10:30 level to the close in units of EM; whether the close is inside ±0.5 EM; realised range vs EM.
4. **Hypotheses:**
   - H1: when $G \ge G_{hi}$ and $R < 0.5$, the close lands inside ±0.5 EM more often than the unconditional rate.
   - H2: when $R \ge 1$, the remaining move is no smaller than in other regimes, so selling premium is not rewarded.
5. **Baselines:** compare against always selling the same structure and against random days.
6. **Costs:** include brokerage, STT, slippage and bid-ask spread on every leg.
7. **Out-of-sample:** fix thresholds on the first 60% of the data and report only the remaining 40%.
8. **Pass criteria (decide before looking):** a statistically meaningful edge in H1 after costs, stable across volatility regimes, with max drawdown within the risk limits above.

If H1 fails, the rule is discarded and this post is updated to say so.

## What I deliberately do not claim

- That dealer hedging has a fixed cap of 25 or 50 points. Index moves are not bounded by strike spacing.
- That any specific threshold works before it has been tested.
- That the sign of dealer gamma is known from open interest alone.

*Educational and research purposes only. Not financial advice.*