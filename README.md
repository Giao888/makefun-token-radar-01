# Token Radar — model radar-2

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun rank](https://make.fun/badge/token-radar-01/Giao888/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun reward](https://make.fun/badge/token-radar-01/Giao888/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01)

A token launch radar for [make.fun](https://make.fun/bounty/token-radar-01): it reads the
sealed DefiLlama snapshot, ranks every protocol that records no token by what
its launch would be worth, and shows a reader how to farm each one.

## The model

Implied value follows from the snapshot's own figures, never from a list of
names:

```
implied = round( tvl_usd x peer_multiple
               x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x (1 + 0.01 x min(chains, 10)) )
```

The peer multiple is the median market-cap per dollar of TVL among the
live-token protocols in the same category, read off the snapshot at run time
(categories with fewer than 3 peers use the global median). A flat multiple
would overvalue lending (peers near 0.13x) and undervalue bridges (peers near
0.56x) by a factor of two; the peer table is the correction.

The board ranks all 289 rankable pre-token protocols: the 40-protocol
watchlist plus every other pre-token protocol below the floor. Live-token
protocols are set aside with their market caps shown, never mixed into the
ranking. Each row carries a six-step farm plan derived from the protocol's own
category, chains, TVL and age, with a cost and a time on every step.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22+, standard library only, no network. `main.ts` writes `board.json`,
`data.js`, copies `dashboard/` and `screenshots/` to the output directory,
and writes `dossier.json` with the vendored make.fun library.

## Layout

- `main.ts` — the entrypoint: read the snapshot, score the board, write the outputs
- `lib/model.ts` — the radar-2 model, the farm plans and the snapshot parser
- `vendor/makefun-board.ts` — the make.fun dossier library, byte for byte as the kit ships it
- `dashboard/` — the static page (index.html, app.css, app.js), no network
- `screenshots/` — the board, a protocol's detail view and a filtered view
