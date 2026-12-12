# c14 0.2.0

Latest run: 2026-12-12: https://github.com/r-devel/linux-arm64-checks/actions/runs/48967285387

```
Package: c14
Check: tests
AMD64: OK
    Running ‘spelling.R’
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘spelling.R’
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
     3.     └─base::scan(output_file, character(0), sep = "\n", quiet = T)
     4.       └─base::file(file, "r")
    ── Error ('test-cal_convert.R:69:3'): as_cal_dist.oxcAARCalibratedDatesList works ──
    Error in `file(file, "r")`: cannot open the connection
    Backtrace:
        ▆
     1. └─oxcAAR::oxcalCalibrate(...) at test-cal_convert.R:69:3
     2.   └─oxcAAR::readOxcalOutput(result_file)
     3.     └─base::scan(output_file, character(0), sep = "\n", quiet = T)
     4.       └─base::file(file, "r")
    
    [ FAIL 4 | WARN 4 | SKIP 0 | PASS 221 ]
    Error:
    ! Test failures.
    Execution halted

```
