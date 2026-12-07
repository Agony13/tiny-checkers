[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Agony13/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Agony13/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

#  Tiny checkers engine (4 KB)

A checkers engine (8x8 English draughts, OpenSpiel rules) in at most
4,096 bytes of Python, written for the make.fun bounty "The strongest
checkers engine in 4 KB of Python".

`main.py` is the whole engine: a bitboard alpha-beta search with a
transposition table, killer/history move ordering, capture quiescence
and iterative deepening to a fixed node budget (deterministic: no clock,
no unseeded randomness). It talks to the trial env at
`$MAKEFUN_ENV_URL` and plays the house ladder.

The readable source is `engine.py` (not committed); `main.py` is the
same source packed with the kit's `makefun compress` (LZMA stub).

## Run

    MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py

## License

MIT — see LICENSE.
