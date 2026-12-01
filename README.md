[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jas1229/musegame-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jas1229/musegame-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine (make.fun: tiny-checkers-01-run-20261201)

`main.py` (3,611 bytes, Python 3.13 stdlib only) plays 8x8 English
draughts through the env at `MAKEFUN_ENV_URL`. It is the compressed
form (kit `makefun compress`, LZMA stub) of the readable source
`dev/main_v5.py` in the build folder; see `../BUILD_NOTES.md`.

Engine: negamax alpha-beta with iterative deepening to ONE shared
node budget of 60,000 nodes/move (never a clock), transposition
table with exact/lower/upper bounds, killer moves + history
heuristic, capture quiescence (leaves never have a capture to
make). TT/killers/history persist across moves within a game.
Evaluation: man 100, king 200, piece-square terms (advancement,
centre, back-rank guard). Deterministic: same positions always
give the same moves. Forced single legal moves are played at
once, without searching.

Local results: 3-trial mean Elo 1,123 (king-200 version; trial-0
1,214 for this final build). See `../BUILD_NOTES.md`.
