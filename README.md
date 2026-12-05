# Hakimi Tiny Checkers V4 (4 KB Quantized SWAR-NNUE)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Pure Python 3.13 stdlib English draughts engine (`main.py`, 4,048 B packed via `makefun compress`).
Quantized perspective-symmetric SWAR-NNUE (`120 -> 2x6 SCReLU -> MG/EG`, 9-bit packed 54-bit/half single-integer accumulator + 2-table split LUT) + Super-Search: 32-bit bitboard (`~235k nps`), iterative `K()` capture generator, depth-3 capture-safe `RFP3`, `LMP`, `PromoExt` + `ForcedExt`, root aspiration windows, 2 killers, history malus, exact mate-ply TT, `qu0>22` quiet decay, proportional 40-ply draw scaling, and 6-ring bitmask king-chasing + double-corner fortress defense.
Deterministic cumulative node cap (`14.6M` nodes, `3.3x+` clock-safe) with zero wall-clock checks, zero RNG, and zero model calls.

Benchmarks:
- 7-trial fixed-seed mean: `1,522.7 Elo` (`+14.7 Elo` over V3).
- Official solo Docker (`python:3.13.17-slim`, `--cpus 1`) `trial-0`: `1,557 Elo`, `108.2 s` container wall, `0` timeout, `0` nondeterministic.
- Determinism: official Docker replay (`state.json` + L1 regrade) and `PYTHONHASHSEED=1` vs `999` byte-for-byte identical.
