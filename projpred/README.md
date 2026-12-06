# projpred 3.0.0

Latest run: 2026-12-06: https://github.com/r-devel/linux-arm64-checks/actions/runs/47588520744

```
Package: projpred
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
        ▆
     1. └─projpred (local) fit_draws(droplevels(dat[dat$g != "g1", ])) at test_proj_predfun.R:1085:3
     2.   └─base::lapply(...) at test_proj_predfun.R:1011:5
     3.     └─projpred (local) FUN(X[[i]], ...)
     4.       ├─base::withCallingHandlers(...) at test_proj_predfun.R:1017:7
     5.       └─projpred:::fit_gamm_callback(...) at test_proj_predfun.R:1017:7
     6.         └─base::tryCatch(...)
     7.           └─base (local) tryCatchList(expr, classes, parentenv, handlers)
     8.             └─base (local) tryCatchOne(expr, names, parentenv, handlers[[1L]])
     9.               └─value[[3L]](cond)
    
    [ FAIL 3 | WARN 2 | SKIP 249 | PASS 5202 ]
    Error:
    ! Test failures.
    Execution halted

```
