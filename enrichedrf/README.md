# enrichedrf 0.1.2

Latest run: 2026-12-20: https://github.com/r-devel/linux-arm64-checks/actions/runs/50681086945

```
Package: enrichedrf
Check: tests
AMD64: OK
    Running ‘ref_compare.R’
    Running ‘test-binary-unchanged.R’
    Running ‘test-block-engines.R’
    Running ‘test-compat.R’
    Running ‘test-cond-standalone.R’
    Running ‘test-ct-test.R’
    Running ‘test-edge.R’
    Running ‘test-engines.R’
    Running ‘test-fit-points.R’
    Running ‘test-interface.R’
    Running ‘test-multiclass-CT.R’
    Running ‘test-multiclass-T.R’
    Running ‘test-numeric-helpers.R’
    Running ‘test-numerical.R’
    Running ‘test-parallel.R’
    Running ‘test-predict.R’
    Running ‘test-qtransform.R’
    Running ‘test-welch-cf-engines.R’
ARM64: ERROR
    Running ‘ref_compare.R’
    Running ‘test-binary-unchanged.R’
    Running ‘test-block-engines.R’
    Running ‘test-compat.R’
    Running ‘test-cond-standalone.R’
    Running ‘test-ct-test.R’
    Running ‘test-edge.R’
    Running ‘test-engines.R’
    Running ‘test-fit-points.R’
    Running ‘test-interface.R’
  Running the tests in ‘tests/test-interface.R’ failed.
  Last 13 lines of output:
    [ref_compare] value$q_value: 30 of 90 values differ; max abs 3.28e-13; max rel 2.33e-12
    [ref_compare] value$raw_weight: 84 of 90 values differ; max abs 2.33e-12; max rel 4.11e-12
    [ref_compare] value$weight: 90 of 90 values differ; max abs 2.88e-14; max rel 4.17e-12
    [ref_compare] value$p_value: 36 of 90 values differ; max abs 2.22e-16; max rel 1.07e-14
    [ref_compare] value$q_value: 19 of 90 values differ; max abs 3.33e-16; max rel 4.31e-16
    [ref_compare] value$raw_weight: 65 of 90 values differ; max abs 4.44e-16; max rel 5.77e-15
    [ref_compare] value$weight: 84 of 90 values differ; max abs 1.39e-17; max rel 5.63e-15
    [ref_compare] value$p_value: 86 of 90 values differ; max abs 9.99e-16; max rel 3.59e-13
    [ref_compare] value$q_value: 36 of 90 values differ; max abs 3.66e-15; max rel 2.59e-14
    [ref_compare] value$raw_weight: 83 of 90 values differ; max abs 2.58e-14; max rel 3.56e-14
    [ref_compare] value$weight: 90 of 90 values differ; max abs 3.19e-16; max rel 3.41e-14
    [ref_compare] value$w: 240 of 1080 values differ; max abs 2.78e-17; max rel 8.36e-15
    [ref_compare] value$w: 265 of 1080 values differ; max abs 5.55e-17; max rel 9.36e-15
    Error: differs from reference: erf_ct_neglog; value$w: 87 of 1080 values differ beyond the tolerance; first index 721; max abs 4.24e-09; max rel 3e-06
    Execution halted

```
