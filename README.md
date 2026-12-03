# Hakimi Tiny Checkers V35

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Pure Python 3.13 stdlib English draughts engine (`main.py`, 4,095 B packed via `makefun compress`).
Bitboard PVS + LMR + lazy TT move + 2 killers + history malus + single-reply/2-capture extension + lean QSearch (400-ply quiet draw guard) + exact TT (mate-ply adjusted) + 2-phase SWAR Texel eval + BR16 + runaway + endgame king-chase + double-corner defense.
Deterministic fixed-node budget (3.0x stampede-safe) with zero wall-clock or RNG dependence.

Official Docker (`python:3.13-slim`, `--cpus 1`) `trial-0`: 1,451 Elo (8W-12D-4L; 7W-7D-3L vs nodes-125k), 98.77s bot think (129.3s wall), 173ms max move.
Replay determinism (`state.json` + L1 regrade) and `PYTHONHASHSEED=1` vs `999` (4W-19D-1L): byte-for-byte identical.
