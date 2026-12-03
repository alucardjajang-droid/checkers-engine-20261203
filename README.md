# Checkers Engine — 4 KB Python

[![checkers](https://img.shields.io/badge/checkers-engine-blue)](https://github.com/alucardjajang-droid/checkers-engine-20261203)
[![python](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)

A strong English draughts (checkers) engine in 4 KB of Python. Alpha-beta
search with iterative deepening, quiescence through captures, transposition
table, killer + history move ordering, and a piece-square evaluation
(material + advance/center/back-rank terms + endgame trade term).

## Run

```
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

The entrypoint is a compressed build of `src.py` (see `makefun compress`).
Deterministic: fixed node budget, no wall clock, no unseeded randomness.

## License

MIT
