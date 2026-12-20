# minpack.lm 1.3-0

Latest run: 2026-12-20: https://github.com/r-devel/linux-arm64-checks/actions/runs/50559879639

```
Package: minpack.lm
Check: tests
AMD64: OK
    Running ‘test-bounds.R’
    Running ‘test-NIST-StRD.R’
    Running ‘test-nls.lm.R’
    Running ‘test-nlsLM-regressions.R’
    Running ‘test-nlsLM-vs-nls.R’
    Running ‘test-wfct.R’
ARM64: ERROR
    Running ‘test-bounds.R’
    Running ‘test-NIST-StRD.R’
    Running ‘test-nls.lm.R’
    Running ‘test-nlsLM-regressions.R’
  Running the tests in ‘tests/test-nlsLM-regressions.R’ failed.
  Last 13 lines of output:
    > set.seed(4); x4 <- 1:15; y4 <- fun(x4, 3, -.2) + rnorm(15, sd = .01)
    > expect_no_error(nlsLM(y4 ~ fun(x4, a, b), start = c(a = 1, b = -.1)))
      ok   nlsLM(y4 ~ fun(x4, a, b), start = c(a = 1, b = -0.1)) 
    > expect_no_error(nlsLM(~ y4 - fun(x4, a, b), start = list(a = 1, b = -.1)))
      ok   nlsLM(~y4 - fun(x4, a, b), start = list(a = 1, b = -0.1)) 
    > ## objects in nlsLM's own frame must not shadow user variables
    > n <- 99; m <- "not a model"; env <- NULL
    > expect_no_error(nlsLM(y4 ~ fun(x4, a, b), start = c(a = 1, b = -.1)))
      ok   nlsLM(y4 ~ fun(x4, a, b), start = c(a = 1, b = -0.1)) 
    > 
    > finish()
    
    47 tests, 1 failed
    Error: 1 test(s) failed
    Execution halted

```
