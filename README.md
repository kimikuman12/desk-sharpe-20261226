# Desk Sharpe climb entry: sharpe-climb round of 24 December 2026 — candidate measured on 32 public sample paths at Sharpe 6.88 vs head 6.70 (delta +0.18, below the 0.335 margin), gross 0.547, doubled-cost delta +0.11

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/kimikuman12/desk-sharpe-20261226/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261226)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/kimikuman12/desk-sharpe-20261226/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261226)

This repository is the whole entry for the sharpe-climb desk round opened
24 December 2026 on make.fun: one `DESK.json` naming the campaign, beside
this README and its MIT `LICENSE`. The entry carries no work; points come
from changes to the campaign's shared trading strategy that the desk credits
while the round is open, each checked on 256 synthetic market paths generated
for that submission alone and credited only when its Sharpe ratio beats the
current head by more than the margin, net of costs and surviving doubled
costs.

```json
{"schema":"makefun/desk-entry/v1","campaign":"sharpe-climb"}
```

The strategy trades eight symbols on hourly bars, modelled on eight Solana
pools. A credited change says it was checked on the house's synthetic
markets by the paired test and passed the code quality gate, nothing more:
a gain on the generator's process, never a promise about a live market.
