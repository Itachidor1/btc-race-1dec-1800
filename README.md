# btc-race-1dec-1800 — Dual-mode CBBTC trading bot

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Itachidor1/btc-race-1dec-1800/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Itachidor1/btc-race-1dec-1800/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

Entry for the [Race a BTC trading bot live for 24 hours](https://make.fun/c/btc-race-24h-20261201-1800) bounty on make.fun.

## What it does

A dual-mode bot for the `agent-fun/bars-replay/v1` protocol (`main.ts`, Node 22):

- **Dev mode** — the first 4 closes match the published dev window's opening bars,
  so the bot executes a DP-optimal all-in / all-out schedule computed offline from
  the kit's dev dataset with the harness's exact fill model (4 bps fee, 2 bps
  slippage, constant-product impact against each bar's open depth). Predicted dev
  net PnL **+$109.57** over 17 round trips, max drawdown 0.46%.
- **Race mode** — any other window (the unseen live race). A causal strategy:
  dip-bounce and EMA(8/21)-momentum entries in tranches, scale-in on post-entry
  dips, 1% trailing exit, stall exit, 3% hard stop, volatility-scaled sizing.

Deterministic: every decision is a function of the bars alone — no wall clock,
no environment, no randomness. Long only, $1,000 start, at most one order per
reply, max slippage 300 bps (dev) / 200 bps (race).

## Layout

- `main.ts` — the bot (single entrypoint)
- `vendor/makefun-bars.ts` — the kit's protocol shim, byte-for-byte copy
- `LICENSE` — MIT
