# Rubik's Cube solver — make.fun `rubiks-cube-solver-01-run-20261129`

A single-file, dependency-free two-phase solver (Kociemba's algorithm,
implemented from scratch) that answers all 10 cubes of a set in one run.

## How it works

- **Cubie model** (`cp/co/ep/eo`) with the six face turns; the 54-char
  facelet string (Kociemba order U,R,F,D,L,B) is parsed into cubies.
- **Coordinates**: corner twist (2187), edge flip (2048), slice-edge
  positions (FRtoBR 11880, slice 495/24), corner permutation URFtoDLF
  (20160), edge permutations URtoDF (20160), URtoUL (1320), UBtoDF (1320),
  and corner parity. Move tables and pruning tables are generated at
  runtime from the cube definition (about 1s).
- **Two-phase search**: phase 1 (all 18 moves) reaches the subgroup
  `<U, D, R2, F2, L2, B2>`; phase 2 (10 moves) solves inside it. Iterative
  deepening on the phase-1 depth, with the pruning tables as admissible
  lower bounds.
- **Key difference from the house baseline**: the baseline stops at its
  FIRST solution of at most 22 moves. This solver keeps every shorter
  solution it finds until a fixed node budget is spent, so it returns the
  shortest two-phase solution the budget allows (typically 19-20 moves
  instead of 21-22).

## Determinism and budget

The search counts nodes, never the wall clock, and explores moves in a
fixed order, so the same input always yields byte-identical output. No
randomness, no wall-clock reads, no network, no files outside
`/bot`, `/input`, `/output`, `/tmp`. Node 22 builtins only.

Node budget: 60,000,000 search nodes per cube. Measured ~27s for a full
10-cube set on this machine, leaving a wide margin under the 60s wall on a
1-CPU sandbox.

## Practice-set result

- Score **670,078** / 1,000,000 (house baseline: 564,967).
- All 10 cubes answered; average solution length 19.3 moves.
- See `REPORT.md` for per-cube numbers, runtime, and determinism checks.

## Run

```
node main.ts            # reads /input/<id>/cube.txt, writes /output/<id>/solution.txt
```

Set `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` to override the directories
(local testing).
