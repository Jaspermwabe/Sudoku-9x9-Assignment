[Advanced algorithm_assignment 2.pdf](https://github.com/user-attachments/files/35620710/Advanced.algorithm_assignment.2.pdf)
Here is a quick summary of the work in my assignment files (sudoku_assignment_[9x9 Puzzle].py and sudoku_pseudocode.md):

1. Shared Grid Helpers
Built is_ok (checks row, column, and 33 box legality), find_empty (locates the next 0 cell),
and is_valid_solution (verifies a completed board has no empty cells or rule conflicts).

2. Task 1 — Standard Sudoku Validation (check_standard_sudoku):
Checks that the board is 9x9, contains integers 0–9, has no duplicate non-zero digits in any row/column/box,
and uses count_solutions (stopping early at 2) to confirm a unique solution (n == 1) on a copy of the grid.

3. Task 2a — Backtracking Solver (solve_backtracking):
Recursively fills empty cells with valid digits 1–9, undoing choices when a dead end is hit, while tracking calls and backtracks.

4. Task 2b — Constraint Propagation Solver (solve_constraint_propagation):
Repeatedly fills empty cells that have only one legal candidate (possible length 1), detects contradictions (len(possible) == 0),
falls back to recursive guessing on a copied grid if needed, and counts guesses.

5. Benchmarking & Verification (__main__):
Runs both solvers on PUZZLE using time.perf_counter() to compare execution time (in ms) and effort metrics,
and checks that both produce the same valid solution.
