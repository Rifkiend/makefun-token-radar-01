# makefun-token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Rifkiend/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Rifkiend/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar — size curve on snapshot comps, LOO-validated, 198-row board. Entry for the make.fun token launch radar bounty.

## What it is

A program (`main.ts`, Node 22) that reads the sealed DefiLlama snapshot of
758 protocols, fits a size curve `log(mcap) = a + b*log(TVL)` on the 128
tokenized comps, validates it with a blind listed-date split (median error
x2.78) and leave-one-out (x3.26), ranks the 198 pre-token protocols by
implied launch value with a 90% bootstrap band each, and writes a static
web dashboard (`dashboard/`, no network) with the board, a detail view per
protocol, and six-step farm plans with costs and times.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

The snapshot comes from the bounty kit (`https://make.fun/c/token-radar-01/kit`).
The run writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`, and is deterministic: two runs on
the same snapshot write byte-identical outputs.

---

<sub>Entered on [make.fun](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
