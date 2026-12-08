# tidystata 0.4.2

Latest run: 2026-12-08: https://github.com/r-devel/linux-arm64-checks/actions/runs/48051479881

```
Package: tidystata
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
    ── Failure ('test-stata-parity-pwcorr-options.R:53:3'): spearman() matches Stata with ties and small samples ──
    Expected p to equal `expected[ok]`.
    Differences:
      `actual`: 0.8951322148379 0.2206713619198 0.1472176713891 0.5389488684467
    `expected`: 0.8951322148378 0.2206713619198 0.1472176621206 0.5389488684467
    
    Backtrace:
        ▆
     1. └─tidystata:::expect_stata_equal(out$p, expected$p, label = "p") at test-stata-parity-pwcorr-options.R:53:3
     2.   └─testthat::expect_equal(...) at ./helper-stata.R:16:3
    
    [ FAIL 2 | WARN 0 | SKIP 57 | PASS 13368 ]
    Error:
    ! Test failures.
    Execution halted

```
