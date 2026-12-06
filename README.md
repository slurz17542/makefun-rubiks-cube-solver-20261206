# Rubik's Cube Solver

A two-phase (Kociemba-style) Rubik's Cube solver written from scratch in a
single TypeScript file, built for the make.fun bounty
[rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).

Cubie move tables are derived geometrically (3D coordinates and rotations)
at startup — no precomputed tables are shipped. Phase 1 orients all corners
and edges and brings the slice edges into the slice; phase 2 solves within
that subgroup. Instead of stopping at the first solution, the solver
enumerates phase-1 sequences of increasing length and keeps the shortest
total solution found within a fixed node budget (never wall-clock time, so
runs are deterministic). The search runs on six variants of each cube —
three choices of phase-1 axis (UD, RL, FB) times the cube and its inverse —
and keeps the best result.

## How to run

Requires Node.js 22 or newer. Input cubes are read from
`$MAKEFUN_INPUT_DIR/<id>/cube.txt` (54 facelet letters in U, R, F, D, L, B
order) and solutions are written to `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt`
as space-separated moves in half-turn metric.

```sh
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

Referral code: 8dv6c370
