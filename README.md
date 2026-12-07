# Token Launch Radar

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
![Rank](https://make.fun/badge/token-radar-01/Kataji-Repo/token-launch-radar/rank.svg)
![Reward](https://make.fun/badge/token-radar-01/Kataji-Repo/token-launch-radar/reward.svg)

A token launch radar for the [make.fun "Build the best token launch radar" bounty](https://make.fun/bounty/token-radar-01).
It reads a sealed DefiLlama snapshot, finds the protocols that record no token, ranks them by what
their launch would be worth, and shows a reader how to farm each one — as a static web dashboard
with no network requests.

## The model (radar-2)

A flat multiple would rank by TVL alone. This radar calibrates against the market instead: the
multiple for a category is the **median market-cap-per-TVL of the live-token protocols in that
category**, shrunk toward the global median so a category with few live tokens cannot set an extreme
multiple. Then:

```
implied = round( TVL x multiple x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

- **Multiple**: category median of live comps (n ≥ 3), weight n / (n + 3) toward the global
  median; categories with fewer comps use the global median. Clamped to 0.02x–1.5x.
- **Growth**: the protocol's seven-day TVL change, clamped to −60%…+120%.
- **Maturity**: how long it has run with no token, from its first listing date.

No protocol name is special-cased: the same function scores every row. The board covers all 40
watchlist protocols plus 160 early pre-token protocols below the $50M floor — 200 rows. The 24
largest live-token protocols are set aside with their market caps, never mixed into the ranking.

## The dashboard

`dashboard/` is a static page (no framework, no network): a sortable, filterable board with
search, category and chain filters, a watchlist/early scope toggle, a live-token tab, a detail
view for every protocol (implied-value waterfall, the page recomputing the row to prove it
matches `board.json`, and a six-step farm plan with cost and time), and a model panel that
publishes the comps table the multiples come from.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes `board.json` and
`data.js`, copies `dashboard/` and `screenshots/`, and writes `dossier.json` with the vendored
make.fun library (`vendor/makefun-board.ts`).

## License

MIT — see [LICENSE](LICENSE).
