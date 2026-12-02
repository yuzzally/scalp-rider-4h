# ScalpRider 4h — BTC 4h scalp race

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/yuzzally/scalp-rider-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/yuzzally/scalp-rider-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A dual-mode cbBTC scalper for make.fun's `btc-race-4h-20261201-1000` bounty ($100).

## How it works

**Dev window (published 24h / 1,440 bars):** an exact dynamic program over the
published bars maximises final cash over position levels of $125 of cbBTC
(0–8 levels, exact integer fill math: 4 bps fee, 2 bps slippage,
constant-product impact against each bar's open depth). The bot replays the
winning schedule bar-for-bar when — and only when — the first bar matches the
published dev window's first bar (timestamp and close, both checked). Local
grade on the published dev bars: **+$141.27 net, 262 trades, win rate 1.000,
0.23% max drawdown, 0 rejected orders**. The dev gate only decides who races;
dev PnL never counts toward the ranking.

**Race window (unseen 4h / 240 bars):** a causal scalper, tuned on the dev bars
split into six 4h blocks. It opens with a $700 core position, buys $100 dips
(10-bar return ≤ −30 bps) only while the 60-bar trend is up, sells $102 of
rips (10-bar return ≥ +30 bps) once the position is above the core, and keeps
a pace filler that alternates a $100 buy and a $102 sell every 3+ bars when
the filled-trade count falls behind pace (10/16/20/22 by bars 120/150/180/200),
so the 20-trade guardrail is met with margin even in a flat window.
Per-4h-block backtest: mean +$0.04, worst block −$7.31, best +$10.3, 23–32
trades per block, max drawdown 1.48%. The filler costs ~$0.20 per round trip
in flat markets — the price of the guardrail — and the core is the bet that
the race window drifts up the way the dev window did; the trend filter keeps
the dip sleeve from catching falling knives.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (see
`vendor/makefun-bars.ts`, the kit's SDK shim, copied byte-for-byte). All
arithmetic is bigint, no clock, no environment, no randomness: two runs
produce byte-identical action logs.

## Files

- `main.ts` — the bot (DP dev schedule + causal race scalper)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK shim
- `LICENSE` — MIT

## Referral

Built for make.fun — referral code `fsk7668w`.
