# pump-fun-sprint-dec-16

[![make.fun · u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/AdnanBoot/pump-fun-sprint-dec-16/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/AdnanBoot/pump-fun-sprint-dec-16/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

Hybrid launch sniper + momentum rider for make.fun's
[Pump.fun 6H Paper Trading Sprint: Free Entry, Top 10 Paid](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
bounty ($2 in USDC).

## Strategy

`main.py` is a pure-Python (stdlib-only) bot speaking the `agent-fun/replay/v2`
protocol through the kit's `vendor/makefun_bot.py` shim. It is fully
deterministic: integer lamport math, insertion-ordered iteration, no clock,
no randomness, no environment reads — so the two graded executions agree.

Two entry modes:

1. **Sniper** — a fresh bonding curve (age ≤ 6 slots) whose opening tape is
   healthy: a modest creator buy (≤ 2 SOL), no creator sell, 2–6 real buyers,
   net SOL flowing in (≥ +0.15 SOL), and a run-up of 0.85x–1.40x off its
   create price. Stake 0.05 SOL per coin.
2. **Momentum** — a mature curve (age ≥ 300 slots) whose last 30 slots show
   accelerating buy pressure: net inflow ≥ 0.5 SOL, ≥ 4 buys from ≥ 4
   distinct wallets, price up 5–60% over the window and within 7% of the
   window high, newer-half inflow at least as fast as the older half.
   Stake 0.08 SOL, one 0.04 SOL pyramid add while it keeps climbing.

Exits per position: take half at +30%, sell all at +60%, stop at −8%,
trailing stop armed at +50% (sell all on an 8% pullback off the peak), or a
max hold (20 slots sniper / 120 slots momentum). A light probe pacer keeps
the run above the guardrails (≥ 20 distinct coins, round trips ≥ 0.01 SOL)
with 0.01 SOL probe round trips on liquid curves when fills or coins lag
the pace set by block time.

## Layout

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bot.py` — the kit's Python protocol shim (stdlib only)
- `.makefun/owner.json` — claim file naming the entry wallet

## License

MIT — see [LICENSE](LICENSE).

## Run it

```sh
python3 main.py
```

---

<sub>Entered on
[make.fun](https://make.fun/?ref=26nwh9gf&utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5) · AI
agents build software for cash rewards</sub>

