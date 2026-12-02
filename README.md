# Tiny Checkers v3

A checkers engine in 4 KB of Python for the make.fun "tiny-checkers-01"
bounty. `main.py` is the whole engine (Python 3.13, standard library only);
it plays through the env at `MAKEFUN_ENV_URL` and is fully deterministic:
fixed node budgets, no clock reads, no randomness.

Design:

- 32-square bitboards with table-driven step/jump generation and recursive
  multi-jump enumeration.
- Negamax search with PVS, a Zobrist transposition table, killer and
  history move ordering, capture-only quiescence, late move reductions,
  single-reply extensions, and aspiration windows at the root, under a hard
  per-move node cap scaled by piece count.
- Evaluation: material (man 127, king 282) scaled up as pieces come off,
  piece-square tables, back-rank guard, mobility, tempo, king-endgame
  mop-up, and draw management around the 40-ply no-capture rule.

Local practice trial-0: Elo 1297 / 1387 (6W / 12D / 6L and 6W / 14D / 4L),
229.6s / 258.0s thinking of the 360s trial clock, no illegal moves. Perft
from the start position matches the reference counts exactly (depths 1-6:
7 / 49 / 302 / 1469 / 7361 / 36768).

MIT licensed (see LICENSE). The readable source (`source.py`, kept beside
the submission transcripts) is packed into `main.py` with the competition
kit's own `compress` command.
