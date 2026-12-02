# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/cryptotainment/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/cryptotainment/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201): bitboards, negamax with alpha-beta, transposition table, history heuristic, capture quiescence, and piece-square evaluation. Iterative deepening to a fixed node budget per move (deterministic, no clock), talking to the house env over HTTP.

`main.py` is the entry, produced by `makefun compress` from `engine_src.py` (the readable source, kept beside it uncommitted for the bundle).
