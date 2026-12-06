# metaSEM 2.0

Latest run: 2026-12-06: https://github.com/r-devel/linux-arm64-checks/actions/runs/47588041651

```
Package: metaSEM
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
    ── Failure ('test_review_fixes.R:272:5'): floating-point moderator patterns give independent variance constraints ──
    Expected `summary(fit)$degreesOfFreedom` to equal 3.
    Differences:
    1/1 mismatches
    [1] 1 - 3 == -2
    ── Failure ('test_review_fixes.R:272:5'): floating-point moderator patterns give independent variance constraints ──
    Expected `summary(fit)$degreesOfFreedom` to equal 3.
    Differences:
    1/1 mismatches
    [1] 1 - 3 == -2
    
    [ FAIL 6 | WARN 9 | SKIP 36 | PASS 1547 ]
    Error:
    ! Test failures.
    Execution halted

```
