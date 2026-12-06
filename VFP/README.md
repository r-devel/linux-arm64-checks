# VFP 1.5

Latest run: 2026-12-06: https://github.com/r-devel/linux-arm64-checks/actions/runs/47586952806

```
Package: VFP
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
    								specified Y-value up to X =9272563.95793181 (CI.type = estimate)!
    No intersection with variance-function found for
    								specified Y-value up to X =9272563.95793181 (CI.type = UCL)!
    No intersection with variance-function found for
    								specified Y-value up to X =9272563.95793181 (CI.type = UCL)!
    No intersection with variance-function found for
    								specified Y-value up to X =9272563.95793181 (CI.type = UCL)!
    No intersection with variance-function found for
    								specified Y-value up to X =9272563.95793181 (CI.type = UCL)!
    No iterations performed.
    No intersection with variance-function found for
    								specified Y-value up to X =9272563.95793181 (CI.type = UCL)!
    Error:
    ! Test failures.
    Execution halted

```
