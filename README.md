# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/6czjrpycfp-prog/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/6czjrpycfp-prog/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks every pre-token protocol in a sealed DefiLlama snapshot by the
implied value of the token it might one day issue, and shows how to farm each one.
The value comes from launched peers, not a hand-kept list: each category's multiple
is the median market-cap-to-TVL of its live-token protocols, shrunk toward the
global median, then adjusted for seven-day growth, age with no token, and how many
chains the protocol runs on. The board covers all 40 watchlist protocols plus every
other pre-token protocol the filter admits — 198 rows on the sealed snapshot.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input token-radar-01-kit/input/snapshot.json
```

Node 22.18 or later, standard library only, no install. The program writes
`out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and
`out/dossier.json`. It needs three screenshots in `screenshots/` (see
SCREENSHOTS.md) before it writes the dossier: the board, a protocol's detail view
and a filtered view.

## The model

`implied = round(TVL x peer_multiple(category) x growth x maturity x farmability)`.
See `dashboard/MODEL.md` for the full reasoning, and `dashboard/` for the static
offline page (no network at runtime).

## Files

- `main.ts` — the entrypoint the grader runs: reads the sealed snapshot, writes the board.
- `lib/model.ts` — the ranking model (radar-2): filter, comparables, implied value, farm plans.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit unchanged.
- `dashboard/` — the static page: board, detail view, filters, model and comparables.
- `screenshots/` — the three screenshots of the dashboard: the board, a protocol's detail view and a filtered view (see SCREENSHOTS.md).

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
