# tiny-checkers-01

[![make.fun · tiny-checkers-01](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/natoseptem/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/natoseptem/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic checkers (English draughts) engine that fits in 4 KB of
Python. `main.py` is an iterative-deepening negamax alpha-beta search with
a transposition table, capture extensions past the horizon, piece-square
tables and incremental evaluation, run under a fixed node budget per move
(never a clock, so every game replays move-for-move). The readable source
is compressed with lzma into a small self-unpacking stub: 3,274 bytes as
committed. It plays through the competition env over HTTP — it
asks the env for the game in play, posts each move, and stops when the
env says the trial is done.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

Point `MAKEFUN_ENV_URL` at a running make.fun env server for the
tiny-checkers-01 competition; the engine serves every game the env offers
it. Python 3.13, standard library only.

---
<sub>Entered on [make.fun](https://make.fun/?ref=vd45t2fn&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
