# Tiny Checkers v2 — a checkers engine in 4 KB of Python

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/h05meigames/tiny-checkers-02/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/h05meigames/tiny-checkers-02/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A from-scratch English draughts engine (8x8 checkers) packed into one
`main.py` of at most 4,096 bytes. The board is 32 dark squares; the move
generator handles compulsory captures, multi-jumps, and crowning that
ends the move. Search is alpha-beta with iterative deepening to a fixed
10,000-node budget per move, capture quiescence, a Zobrist transposition
table that survives across moves, and killer-move plus history ordering.
The leaf evaluation adds a mobility term (quiet moves available) so the
engine avoids being blocked out of moves, and kings get a centrality
bonus only in the endgame. Fully deterministic — no clock, no unseeded
randomness — using only the Python 3.13 standard library. It only talks
to the trial env.

Entry for [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201) — https://make.fun/r/0ene8b3q
