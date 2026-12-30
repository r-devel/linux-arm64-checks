# tsengine 0.1.0

Latest run: 2026-12-30: https://github.com/r-devel/linux-arm64-checks/actions/runs/52799845172

```
Package: tsengine
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
    Differences:
    `actual`:   "function"
    `expected`: "gradient"
    
    ── Failure ('test-modelTF.R:155:3'): a converged exact fit is not reported as non-convergence ──
    Expected `e$convergence` to equal "gradient".
    Differences:
    `actual`:   "function"
    `expected`: "gradient"
    
    
    [ FAIL 3 | WARN 0 | SKIP 1 | PASS 1716 ]
    Error:
    ! Test failures.
    Execution halted

```
