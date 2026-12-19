# VMDecomp 1.0.3

Latest run: 2026-12-19: https://github.com/r-devel/linux-arm64-checks/actions/runs/50529520685

```
Package: VMDecomp
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
     1. └─VMDecomp (local) expect_same_vmd_2d(x, 500, 0, K, DC, 0, 1e-04) at test-F2-two-dimensional-convergence.R:105:7
     2.   └─testthat::expect_lt(...) at test-F2-two-dimensional-convergence.R:70:5
    ── Failure ('test-F2-two-dimensional-convergence.R:105:7'): the 2-dimensional modes equal the reference for K, DC, init, tau and odd sizes ──
    Expected difference of omega, size = 12, tau = 0, K = 4, DC = FALSE, init = 0, tol = 1e-04 < `tolerance`.
    Actual comparison: 0.00000017 >= 0.00000001
    Difference: 0.00000016 >= 0
    Backtrace:
        ▆
     1. └─VMDecomp (local) expect_same_vmd_2d(x, 500, 0, K, DC, 0, 1e-04) at test-F2-two-dimensional-convergence.R:105:7
     2.   └─testthat::expect_lt(...) at test-F2-two-dimensional-convergence.R:70:5
    
    [ FAIL 2 | WARN 0 | SKIP 0 | PASS 487 ]
    Error:
    ! Test failures.
    Execution halted

```
