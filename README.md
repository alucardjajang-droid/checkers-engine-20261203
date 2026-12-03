# Checkers Engine — 4 KB Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/alucardjajang-droid/checkers-engine-20261203/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/alucardjajang-droid/checkers-engine-20261203/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong English draughts (checkers) engine in 4 KB of Python. Alpha-beta
search with iterative deepening, quiescence through captures, transposition
table, killer + history move ordering, and a piece-square evaluation
(material + advance/center/back-rank terms + endgame trade term).

## Results

Practice trial-0 (24 games): Elo 1241, 4 wins / 16 draws / 4 losses.
Opponents were mostly house depth-8 (rating 1235, 4W/14D/3L) and nodes-32k
(rating 1285, 0W/2D/1L). The house baseline checkers-lite scored Elo 462
(2W/6D/10L) on the same trial, so this engine beats it by +779 Elo.

## Design

Iterative deepening to max depth 12, node budget 12,000 per depth, quiescence
through all forced captures, transposition table, killer + history move
ordering. Evaluation: material (man 100, king 175) + piece-square terms
(advance, center, back-rank) + endgame trade term. Clock use on trial-0:
317.7 s of 360 s, average 233 ms/move, longest move 5.6 s.

## Run

```
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

The entrypoint is a compressed build of `src.py` (see `makefun compress`).
Deterministic: fixed node budget, no wall clock, no unseeded randomness.

## License

MIT
