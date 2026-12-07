[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Yossi97/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Yossi97/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — build the best token launch radar

A pre-token protocol board for make.fun `token-radar-01`, built in Node 22+ with the
standard library only. It reads the sealed DefiLlama snapshot, ranks the protocols that
record no token by what their launch would be worth, and hands in a static dashboard
a reader can use: the board, a detail view for every protocol, a filter, and a farm
plan with costs and times on every row.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` reads the snapshot (default `/input/snapshot.json`), writes the ranked board
to `board.json`, the dashboard's data to `data.js`, copies `dashboard/` and
`screenshots/` to the output, and writes `dossier.json` with the vendored
`vendor/makefun-board.ts` library.

## The model (radar-2)

`implied = round(tvl_usd × comp(category) × growth × maturity)`

- **comp(category)** — the market talking, not a flat multiple. For each category it is
  the median market-cap-per-TVL of the snapshot's protocols whose token already trades
  (CEX excluded), shrunk toward the global median with weight `n / (n + 5)` and clamped
  to `[0.05, 0.75]`. A category median is used only when at least three of its protocols
  already trade — with one or two, a single token (Api3 alone set Risk Curators, Astar
  alone set Chain) would price the whole category — so thinner categories use the global
  median (0.246x on this snapshot). Medians, not means, so one outlier token cannot move
  a category. The table is recomputed from the snapshot on every run; no protocol name
  and no multiple is hard-coded.
- **growth** — `1 + clamp(change_7d, -60, 120) / 100 × 0.5`.
- **maturity** — `0.6 + min(age_days, 1095) / 1095 × 0.4`; age is the time since the
  protocol was first listed, the best record of how long it has run with no token
  (365 days when unlisted).

## The board

- 178 rows: all 40 watchlist protocols (TVL ≥ $50M, no token on record) plus 138
  pre-token protocols below the floor, by TVL.
- A row is ranked only when it records no token **and** is not a wrapped, staked or
  bridged product of a token that already trades — the watchlist's own exclusions
  (Bridge, Liquid Staking, Liquid Restaking, Restaked BTC, CEX categories; wrapped /
  staked / staking names; exchange-prefixed names; versioned names) applied to every
  row, not only to the watchlist.
- Protocols whose token already trades are set aside in the Live token view with their
  market caps shown, never mixed into the ranking.
- Every row carries a 6-step farm plan derived from its own record (category, chains,
  TVL, age): what to do, what it costs, how long it takes.

## Files

- `main.ts` — the entrypoint: snapshot in, board + dashboard + dossier out.
- `lib/model.ts` — the model: comparables, implied value, board, farm plans.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied verbatim from the kit.
- `dashboard/` — the static page (no network, no framework): `index.html`, `app.css`,
  `app.js`. The page recomputes each row's implied value from the same comp table and
  says whether it matches `board.json`.
- `screenshots/` — the board, a protocol's detail view, and a filtered view, taken
  from this dashboard in Chromium at 1440×900.
- `LICENSE` — MIT.

Snapshot: DefiLlama `https://api.llama.fi/protocols`, fetched 2026-11-14. The board's
implied values are the entry's own estimates, never a promise of a launch or a price.
