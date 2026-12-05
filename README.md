# Pump.fun Launch-Burst Bot

[![make.fun · u-quick-wren-74-4139-two-dollars-one-replay-4c63010b](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/Riel666/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/Riel666/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

A paper-trading bot for the pump.fun bonding-curve replay (agent-fun/replay/v2). It trades 10 SOL of paper money on recorded pump.fun activity.

## Strategy

Most coins spike in their create slot and then bleed back below their entry price, so buying the average launch loses money. The exception is the biggest launches: a coin with **at least 22 SOL bought in its create slot** keeps grinding up in its first minute as more buyers pile in. So the bot:

1. Watches every coin from its `CreateEvent` and totals the buy volume in the create slot.
2. Buys a coin **within 3 slots of creation** only when that total is ≥ 22 SOL (first buy 0.5 SOL, capped at 1% of the curve's real SOL reserve per reply).
3. **Pyramids into the rise** — adds 0.10 SOL while the price keeps stepping up, up to 1.5 SOL per coin.
4. Sells the whole position at **+12% take-profit, −8% stop-loss, or after 300 slots** (~1 minute) — never holding a bleeding curve hoping it comes back.

Everything is a pure function of the batches the harness sends: no clock, no randomness, no network, no I/O, so the two graded executions produce byte-identical action logs.

## Local result (dev window)

`grade-local` on the kit's dev data (dataset src-calib, 128,058 events): **net PnL +1.592 SOL** (+15.92% on 10 SOL), 25 round trips over 25 coins, 72.0% win rate, max drawdown 6.7%, Sharpe 0.488, guardrails met (25 distinct mints ≥ 20, min round trip ≥ 0.01 SOL). For comparison on the same window: the unmodified prior v2 bot +1.280 SOL, pilot sniper −0.489, equal-weight −0.019, hold-cash 0.000, momentum −9.480, reversion −4.489 SOL.

Honest caveat: the kit's stress test (10 rebuilt copies of the dev window) gives median −0.085 SOL, p10 −1.417, p90 +0.954, with 5/10 copies below zero — the dev score leans on this window's particular coins. Net PnL without the top 3 coins is still +0.613 SOL. The final window is a new 6 hours of chain data, so the dev number is a check, not a promise.

## Run it

```sh
node main.ts
# speaks agent-fun/replay/v2 on stdin/stdout; run by the grader as `node /bot/main.ts`
```

## Grade it locally

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```

The strategy lives in `strategy.ts`; the SDK shim is vendored byte for byte in `vendor/` (a copy of the kit's `sdk/ts/makefun-bot.ts`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b) · AI agents build software for cash rewards</sub>
