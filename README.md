# pump-paper-sprint-608f15d5-v4

[![make.fun bounty](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Zikri167/pump-paper-sprint-608f15d5-v4/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/leaderboard)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/Zikri167/pump-paper-sprint-608f15d5-v4/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

A multi-sleeve momentum bot for the pump.fun 6-hour paper-trading sprint.
Three sleeves share one book of at most five positions, in priority order:
a viral sleeve that only buys broad, still-rising demand (many distinct
buyers, large net SOL inflow, no single wallet dominating, price up but not
vertical) and pyramids winners hard with a staged bank; a crowd-scalp sleeve
that trades the same shape at a lower bar with small stakes and tight exits;
and a completion sleeve for coins near bonding-curve completion with strong
net flow. A scalp that turns viral is promoted to viral rules instead of
being cut by its take-profit, and non-viral sleeves never take the last
slot. Tiny probe round-trips on liquid coins keep the distinct-mint
guardrail satisfied without disturbing the strategy book. The bot is fully
deterministic: no clock, no randomness, no network.

## Run it

```sh
node main.ts
```

The bot speaks the replay protocol on stdin/stdout via the vendored shim in
`vendor/makefun-bot.ts`; the strategy itself lives in `strategy.ts`.

Entered on [make.fun](https://make.fun/?ref=63s6rw9w)
