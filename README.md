# nonogram-solver-01

A deterministic nonogram solver for make.fun's `nonogram-solver-01-run-20261202`
bounty. It runs one program (`main.ts`, Node 22) over the ten instances and
writes `/output/<id>/solution.txt`.

The solver is a WebAssembly build of a line-DP / probing / DFS / CDCL nonogram
solver, driven from Node's built-in WebAssembly runtime. Work is bounded by
fixed conflict budgets rather than the wall clock, so two executions produce
byte-identical output. Instances that exceed their budget get a format-valid
fallback grid, so every instance is answered in the required format.

## Run

```sh
node main.ts
```

Reads `/input/<id>/puzzle.txt`, writes `/output/<id>/solution.txt`.
For a local run, `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the
defaults.

## Attribution

The WebAssembly solver is derived from
[FastNonogramSolver / nonosolve](https://github.com/hyouv/FastNonogramSolver)
(MIT) and includes a Kissat 4.0.4 CDCL backend
(https://github.com/arminbiere/kissat, MIT). See `NOTICE` for the upstream
notices. The driver and build glue are original to this entry under the MIT
license in `LICENSE`.
