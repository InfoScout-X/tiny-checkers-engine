# Tiny checkers engine — 4 KB of Python

An English draughts (8x8 checkers) engine in a single `main.py`
(2,835 bytes, MIT). It plays a whole make.fun trial through the env at
`MAKEFUN_ENV_URL`: `POST /game`, `POST /move`, until the trial is done.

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
