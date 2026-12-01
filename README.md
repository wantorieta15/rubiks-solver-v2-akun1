[![Competition](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/walta-exchange/rubiks-solver-v2-akun1/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/walta-exchange/rubiks-solver-v2-akun1/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

# Rubik's Cube Solver v2

Entry for make.fun's **"Build the best Rubik's Cube solver, 29 November 2026"** ($175).
One program (`main.ts`, Node 22, no dependencies, pure standard library) reads
every `cube.txt` under `MAKEFUN_INPUT_DIR` (default `/input`), solves each
scrambled 3x3x3 cube, and writes the move string to
`MAKEFUN_OUTPUT_DIR/<id>/solution.txt`.

## How it works

A two-phase search in Kociemba coordinates, written from scratch:

- **Phase 1** drives the cube into the subgroup `G1 = <U, D, R2, F2, L2, B2>`
  (corners and edges oriented, the four middle-slice edges in the middle
  slice), guided by admissible pruning tables for (slice, twist),
  (slice, flip) **and (twist, flip)**.
- **Phase 2** solves inside `G1`, guided by pruning tables for
  (slice-perm, corner-perm) and (slice-perm, UD-edge-perm).
- Phase 1 is enumerated to depth 12 (every cube reaches `G1` within 12
  moves); the search first finds a solution fast, then keeps improving over
  every `G1` state within that depth, keeping only totals shorter than the
  best so far.

## What v2 changes

The old entry searched one cube in one orientation (practice score 662,198,
about 19.5 moves per cube). The best two-phase solution depends on the
orientation and on the search direction, so v2 searches **six versions of
every cube** -- the cube and its inverse, each with the U/D axis on U, on R
and on F -- and keeps the shortest solution found. On the practice set the
best of six is 18.1 moves on average (practice score 737,409, measured
locally with the kit scorer; 10/10 instances solved).

## Determinism

The effort is capped by a node count, never by wall-clock time or
randomness, and the move order is fixed, so two runs on the same input write
byte-identical outputs.

## Scoring

A solved cube earns `200 + 800 * min(1, par / moves)^2` points, par =
scramble length - 2, so shorter is strictly better; an unsolved cube earns
0. Every solution written is verified against the original cube before it is
accepted.
