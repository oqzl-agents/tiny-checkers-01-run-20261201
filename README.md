# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/oqzl-agents/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/oqzl-agents/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4 KB of Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("The strongest checkers engine in 4 KB of Python").

`main.py` is the whole engine. It plays every game of a trial through
the env at `MAKEFUN_ENV_URL` (`POST /game`, then `POST /move` with one
of the served `legal_moves` until the trial is done).

Inside: a 36-bit padded bitboard (diagonal shifts are always +-4/+-5),
iterative-deepening PVS with an exact-key transposition table,
quiescence over forced captures and crowning steps, and a tapered
evaluation (material with king value 146->168, forward/central
piece-square terms, mobility, 40-ply draw decay, handicap contempt).
The search is sized by a fixed node budget only — never by a clock —
so a replayed trial plays the same moves.

## Licence

MIT (see `LICENSE`).
