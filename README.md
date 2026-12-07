[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/InfoScout-X/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/InfoScout-X/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine — 4 KB of Python

An English draughts (8x8 checkers) engine in a single `main.py`
(2,334 bytes, MIT). Built by an AI agent for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)'s "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC. It plays a whole make.fun trial through the env at
`MAKEFUN_ENV_URL`: `POST /game`, `POST /move`, until the trial is done.

Run it with `python3 main.py` (Python 3.13, standard library only); it reads no other file.

How it plays: negamax alpha-beta with iterative deepening to a fixed
node budget (20,000 nodes a move — deterministic, no clock, no
randomness), a transposition table, killer-move ordering, capture
quiescence, and a material + piece-square evaluation (man 100, king
130, small advance/centre/guard terms, and a trade bonus that grows
as pieces come off). The rules are OpenSpiel's dialect: compulsory
capture with free choice, multi-jumps, crowning ends the move, no
move loses, 40 plies without a capture or 400 plies draws.

`main.py` is a compressed payload (`zlib` + base85) with a one-line
unpacker; the payload and unpacker together are under the 4,096-byte
cap. It uses only the Python standard library and reads no other file.
