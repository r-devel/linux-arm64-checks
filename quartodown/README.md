# quartodown 0.1.1

Latest run: 2026-12-06: https://github.com/r-devel/linux-arm64-checks/actions/runs/47690072818

```
Package: quartodown
Check: tests
AMD64: OK
    Running ‘testthat.R’
ARM64: ERROR
    Running ‘testthat.R’
  Running the tests in ‘tests/testthat.R’ failed.
  Last 13 lines of output:
      'test-rd2qmd.R:440:1', 'test-rd2qmd.R:498:1', 'test-render.R:89:3',
      'test-render.R:97:3', 'test-render.R:108:3', 'test-workers.R:9:3'
    
    ══ Failed tests ════════════════════════════════════════════════════════════════
    ── Failure ('test-links.R:245:3'): a vignette without a site links to CRAN ─────
    Expected `href_article(link_context(external = "all"), "grid", "grid")` to equal "https://cran.rstudio.com/web/packages/grid/vignettes/grid.pdf".
    Differences:
    `actual`:   NA                                                             
    `expected`: "https://cran.rstudio.com/web/packages/grid/vignettes/grid.pdf"
    
    
    [ FAIL 1 | WARN 0 | SKIP 16 | PASS 813 ]
    Error:
    ! Test failures.
    Execution halted

```
