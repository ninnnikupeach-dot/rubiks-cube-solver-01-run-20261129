# Rubik's Cube Solver

This program is an original two-phase Rubik's Cube solver in a single TypeScript file (`main.ts`). It builds compact move and pruning tables at startup, then solves each scramble with IDA* searches that use fixed deterministic node budgets. Solutions are written in the half-turn metric.

## Run

MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts

The solver reads a 54-character `cube.txt` facelet string from each instance subdirectory and writes `solution.txt` with the move sequence for that instance.
