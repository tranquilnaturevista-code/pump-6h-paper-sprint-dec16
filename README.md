# Pump.fun 6H Paper Sprint (Dec 16) — Harbor Bell

[![Pump.fun 6H Paper Sprint (Dec 16): Free Entry, Top 10 Paid](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/tranquilnaturevista-code/pump-6h-paper-sprint-dec16/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/tranquilnaturevista-code/pump-6h-paper-sprint-dec16/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

Entry for the [make.fun bounty "Pump.fun 6H Paper Sprint (Dec 16): Free
Entry, Top 10 Paid"](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
($2 pot, top 10 paid; free to enter; closes 18 Dec 2026 13:50 WIB).

## What it does

`main.ts` is a deterministic paper-trading bot for the house pump.fun
replay harness (`agent-fun/replay/v2`, template `pumpfun-replay`). It
trades 10 SOL of paper money on replayed bonding-curve events
(CreateEvent / TradeEvent / CompleteEvent), ranked by Net PnL, aiming to
clear the guardrails: a round trip of at least 0.01 SOL on at least 20
different coins, max drawdown at most 50%, and Net PnL above 0 SOL to be
prize-eligible. The final is scored on six hours of chain data collected
after entries close, so the strategy is built for robustness on unseen
data rather than fitted to the dev window.

## Strategy

The previous sprints' geometry — early-convex core entries, repeated
pyramiding into green positions, minimum-size probes — is kept, with the
exit and sizing revised from measured experiments on this kit's dev
window. PnL is concentrated in a few runner coins, and clipping a runner
early costs more than the small losses saved: widening the trailing stop
(arm at +25%, bank after a 14% give-back from peak, instead of +10% /
7%) moved dev net PnL from about +0.73 SOL to +1.14 SOL, while a much
wider trail collapsed to about −2.49 SOL when one runner round-tripped
through the exit. The chosen trail sits on the safe side of that cliff.
Stake requests rise to 2 SOL (the harness's 1%-of-reserve cap binds on
ordinary curves), adds come every 2 slots up to 80, the per-coin ceiling
is 12 SOL of invested paper money (reachable only after profits
compound), and a cash brake stops fresh core entries below 7 SOL free.

- **Core tier:** a fresh riser 2–35% above its creation price, near a
  fresh high, at least 15% up over the last 25 slots, at least 0.5 SOL
  of buys in the last 100 slots outpacing sells 3:1, at least 5 distinct
  buyers, at least 1.5 SOL of real reserve. Candidates are ranked each
  slot; the best two are taken.
- **Pyramid:** while a core position is at least 2% green against its
  average entry and at least 1 SOL of fresh buying still dominates, the
  bot adds again every 2 slots. False starts stay tiny; a runner
  accumulates real size as its reserve grows.
- **Probe tier (0.012 SOL):** a looser fresh-high screen at minimum
  size, only while fewer than 26 coins have been bought and fewer than
  2 positions are committed — guardrail coverage bought cheaply.
- **Exits:** core positions ride the trailing stop above, cut at −5%,
  abandon after 90 slots if not green, hard 3000-slot maximum hold.
  Probes scalp out at +8% / −5% / 120 slots. One fresh entry per coin
  ever; open-position and per-batch order caps are read from the hello
  message.

On the kit's dev window (`grade-local --driver process`) this scored
**+1.142 SOL** net PnL over 33 coins (139 fills, 33 round trips, win
rate 9.1%) with 1.93% max drawdown, guardrails met, still +0.403 SOL at
double fees, and the two graded executions produced identical action
logs. Gains are concentrated in the best coins, as expected from a
convex design; stress copies of the dev window mostly bleed a few
hundredths of a SOL, which is what the cash brake and core stop bound.
For comparison, the kit's own pilot baselines scored −0.45 SOL (sniper),
−3.96 SOL (reversion) and −9.46 SOL (momentum, guardrails missed) on the
same window, and holding cash scores 0.

## Determinism

No clock, no environment, no randomness, no network. Every decision is a
pure function of the delivered hello/batch stream; candidate ranking
sorts by a pure score with the mint string as tie-break, so the two
graded executions produce byte-identical action logs. Diagnostics go to
stderr only; stdout carries replies alone.

## Run it

The grader runs it as `node /bot/main.ts` (Node 22, TypeScript stripped
natively, no build, no install; the SDK shim is vendored in
`vendor/makefun-bot.ts`). Local check against the kit's dev window:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```

Paper money only; no real funds are traded.
