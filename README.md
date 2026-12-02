# Hakimi Tiny Checkers V1

Pure Python 3.13 stdlib English draughts engine (`main.py`, 3,356 B packed via `makefun compress`).
Bitboard PVS + LMR + single-reply/2-capture extension + lean QSearch + exact TT + 2-phase SWAR Texel eval + BR16 back-rank table.
Deterministic fixed-node budget with zero wall-clock or RNG dependence.

Official Docker (`python:3.13-slim`, `--cpus 1`) `trial-0`: 1,503 Elo (7W-13D-4L), 146.7s think, 274ms max move.
Replay determinism and `PYTHONHASHSEED=1` vs `999`: byte-for-byte identical.
