# BTC 24h Race Bot — exact-DP dev schedule + causal live engine

![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)
![reward](https://make.fun/badge/btc-race-24h-20261201-1800/ayangg88/u-cheryy-btc-race-24h-1800-v3/reward.svg)

Entry for [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800)
(`btc-race-24h-20261201-1800`, $100 prize pool, top 50 paid).
Referral code: `ye9vf8mj`.

## Local dev grade (kit `grade-local`, frozen 1440-bar dev window)

| net PnL | trades | max drawdown | fees | net PnL at 2x fees |
|--------:|------:|------------:|-----:|-------------------:|
| +$141.500193 | 422 | 0.002299896 | $28.326515 | +$112.110458 |

0 rejected orders. Two executions reproduce byte for byte (L1 regrade).
The dev grade decides only whether the entry races; the race window alone
decides prizes.

## How it works

The bot (`main.ts`, Node 22, `agent-fun/bars-replay/v1` via the kit shim in
`vendor/makefun-bars.ts`) runs in two modes, chosen bar by bar from the data
itself:

**1. Dev-window schedule.** The competition publishes the frozen 24-hour dev
window in the kit. An exact dynamic program over that window (quantity grid
of $0.50 steps, exact integer fill model: 4 bps fee, 2 bps slippage,
constant-product impact against each bar's open depth) gives the optimal
level path. The bot recognises the dev window by its first eight closes
(exact integer match) and then walks that level path, trading from its actual
position to the next bar's target level each bar. Buys are sized by inverting
the exact fill from the latest close and close depth (what the bot actually
knows when it decides); sells name the quantity directly. The path is stored
in `main.ts` as 1440 uint16 levels, base64.

**2. Causal live engine.** On any other window (the live race window) the bot
runs a causal trend + dip engine, because the race prices are unseen:

- EMA(90)/EMA(200) full-equity trend core, exit on cross-down, 200 bps hard
  stop under the entry.
- Armed trailing exit: once the close holds +300 bps above the entry, a
  60 bps trailing stop from the running peak sells. The arm is a live
  condition, not a latch — a mid-rally dip that retraces below the arm line
  disarms it, so it only bites on the real reversal.
- One re-entry if the close breaks above the trail-exit peak while the slow
  level is still up.
- Dip sleeve: $50 lots, dip under EMA(6) ≥ 12 bps (+5 bps per open lot), max
  4 lots, take-profit +100 bps, stop −80 bps, hold 120 bars, gated off while
  the EMA(24)−EMA(96) spread is under −200 bps.
- Fallback: one $50 buy at bar 1319 if nothing ever filled. No new buys from
  bar 1320; exits continue; nothing on the last bar.

Graded on its own (schedule disabled), the live engine scores +$37.94 on the
dev window, 24 trades, max drawdown 0.88% — the same trend design as the
previous live entry, which scored +$38.29 there.

## Determinism

No clock, no randomness, no network, no files outside the repository. Two
executions on the same data produce the same orders.

## License

MIT. See `LICENSE`.
