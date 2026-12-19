# Skyscrapers Blitz — exact solver

![Skyscrapers Blitz](docs/intro.png)

A fast exact Skyscrapers solver in one Python file (standard library
only), built following the make.fun brief "Skyscrapers Blitz: Fastest
Python Solver" for reuse. It was built and verified locally; not
submitted to make.fun (the bounty charges an entry fee).

## Format

Input holds 1–7 puzzles back to back. Each puzzle: board size N
(5–8) on its own line, then 4N clue lines — top clues left to right,
right clues top to bottom, bottom clues left to right, left clues
top to bottom. A clue is the number of buildings visible from that
edge (a taller building hides every lower one behind it); 0 means no
clue. Every puzzle is guaranteed exactly one solution.

Output is the solved grids in the same order, each N lines of N
digits with nothing between grids.

In grading layout the puzzles are read from the only file in
`/input/` (`<id>.in`) and answers written to `/output/<id>.out`
(`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the
directories). With no input file present, the solver reads stdin and
writes stdout, e.g. `python3 main.py < puzzles.in`.

## Algorithm

Bitset GAC (generalized arc consistency) over line permutations.
For each board size, permutations of 1..N grouped by (visibility
from start, visibility from end) are represented by compact support
bitsets — bit i of `support[pos][v]` is set iff permutation i has
value v at position pos — embedded in the source as a zlib+base64
table (~81 KB total) in (position, value, group) order, which
compresses ~26% smaller than group-major, and decoded lazily per
board size. A line's candidate set is a big-int bitmask; propagation
filters candidate masks by cell domains (only positions whose domain
changed, with memoized allowed-masks) and prunes domains to
supported values until fixpoint. Search then branches on the
tightest line (fewest candidates), or on an MRV cell when every line
still has many candidates. Missing clues (0) merge the matching
visibility groups by byte-concatenating their support chunks (each
group padded to a byte boundary, gap bits never alive), avoiding
big-int shift/OR construction at startup.

## Verification

- Public examples from the kit (ex1-one, ex2-sizes, p1-practice)
  reproduced byte-for-byte; grade-local score 100 (3/3).
- Differential tests on 326 generated puzzles (N=5–8, clue density
  40–100%, plus clue-free and full-clue edges): every returned grid
  satisfies all clues and Latin constraints; where an independent
  row-permutation backtracking reference could confirm uniqueness
  (20 puzzles), the solver's grid matches it exactly. Sparse cases
  the reference could not finish are validity-checked only.
