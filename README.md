# tiny-checkers-4k

A checkers engine in 4 KB of Python, entered in the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/c/tiny-checkers-01-run-20261201).

![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/HHLL11/tiny-checkers-4k/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/HHLL11/tiny-checkers-4k/reward.svg)

`main.py` is the whole engine: bitboard move generation, principal-variation
search with a transposition table, capture extensions, and a fixed node
budget per move (never a clock), so every trial replays move for move.
It plays the house ladder through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and exits when the trial is done.

Python 3.13, standard library only. MIT licensed.
