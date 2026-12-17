# sapfluxnetr 0.1.5

Latest run: 2026-12-17: https://github.com/r-devel/linux-arm64-checks/actions/runs/50123721164

```
Package: sapfluxnetr [Old version: 0.1.6, New version: 0.1.5]
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
      'test-metrics.R:1087:3', 'test-sfn_data_classes.R:60:3'
    
    ══ Failed tests ════════════════════════════════════════════════════════════════
    ── Error ('test-sfn_data_classes.R:327:3'): get methods returns the correct object ──
    <purrr_error_indexed/rlang_error/error/condition>
    Error in `purrr::map(., dplyr::rename, TIMESTAMP = ".x[[i]]")`: i In index: 1.
    i With name: ARG_TRE.
    Caused by error in `.f()`:
    ! Can't rename columns that don't exist.
    x Column `.x[[i]]` doesn't exist.
    
    [ FAIL 1 | WARN 0 | SKIP 19 | PASS 324 ]
    Error:
    ! Test failures.
    Execution halted

```
