# Hakimi Tiny Checkers V3 (4 KB Quantized SWAR-NNUE)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lingxiansen2/hakimi-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Pure Python 3.13 stdlib English draughts engine (`main.py`, 4,087 B packed via `makefun compress`).
Gen-4 quantized perspective-symmetric SWAR-NNUE (`120 -> 2x6 SCReLU -> MG/EG`, 10-bit packed single-integer accumulator + 60-bit split LUT eval) + Super-Search (PVS, LMR, capture-safe RFP, promotion extension, root aspiration windows, 2 killers, history malus, exact mate-ply TT, proportional 40-ply draw scaling, 6-ring bitmask king-chasing).
Deterministic fixed-node budget (`3.5x+` stampede-safe, `~204k nps` in Docker Python 3.13) with zero wall-clock, RNG, or model calls.

Benchmarks:
- 7-trial fixed-seed mean: `1,508.0 Elo` (`26W-36D-0L` undefeated in 62 even-material games vs `depth-8`/`nodes-32k`/`nodes-125k`; `39.3%` vs `nodes-32k+1`; `avgThink = 104.8s`).
- Same-ballot `nodes-32k+1` duel (24 games, down a man): `43.8%` (`2W-17D-5L`) vs V2's `20.8%` (`0W-10D-14L`).
- Official Docker (`python:3.13-slim`, `--cpus 1`) `trial-0`: `1,523 Elo` (`5W-18D-1L`), `100.40s` bot think (`128.3s` wall), `268ms` max move (`124ms` p95).
- Determinism: official Docker replay (`state.json` + L1 regrade) and `PYTHONHASHSEED=1` vs `999` (`4W-14D-6L`) byte-for-byte identical.
