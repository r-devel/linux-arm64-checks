# rhymer 1.2.4

Latest run: 2026-12-04: https://github.com/r-devel/linux-arm64-checks/actions/runs/47280635210

```
Package: rhymer [Old version: 1.2.5, New version: 1.2.4]
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
    Saving _problems/test_rhymer-35.R
    [ FAIL 1 | WARN 0 | SKIP 0 | PASS 36 ]
    
    ══ Failed tests ════════════════════════════════════════════════════════════════
    ── Failure ('test_rhymer.R:35:3'): get_means_like returns dataframe of words ───
    Expected `"quiz" %in% means_like_data$word` to be TRUE.
    Differences:
    `actual`:   FALSE
    `expected`: TRUE 
    
    
    [ FAIL 1 | WARN 0 | SKIP 0 | PASS 36 ]
    Error:
    ! Test failures.
    Execution halted

```
