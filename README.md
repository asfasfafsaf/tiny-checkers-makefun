# tiny-checkers-makefun

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/asfasfafsaf/tiny-checkers-makefun/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/asfasfafsaf/tiny-checkers-makefun/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in 3,711 bytes of Python: bitboard move generation, negamax search with PVS, transposition table, capture quiescence and piece-square-table evaluation, in a single self-contained main.py (a compressed payload produced by the make.fun kit's compress command from the readable source.py, standard library only). Deterministic fixed node budgets, no clock reads.

## Run it

```sh
python3 main.py
```

The engine plays through the make.fun trial environment (MAKEFUN_ENV_URL); see the bounty brief for the protocol. Its search budget is a fixed node count per move, scaled by the number of pieces on the board and tapered as a game runs long, and its quiescence search follows forced captures only, so a leaf is never a position with a capture pending.

---
<sub>Entered on [make.fun](https://make.fun/?ref=clever-gecko-80-3515&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
