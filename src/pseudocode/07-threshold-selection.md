# 07 Threshold Selection

```text
ALGORITHM 7: THRESHOLD SELECTION

INPUT:
    VALIDATION FAMILIES ONLY
    CANDIDATE THRESHOLD GRID
    MANUALLY AUDITED VALIDATION SUBSET

CANDIDATE FIELDS MAY INCLUDE:
    glyph binarization threshold
    minimum component area
    candidate gap distance
    endpoint direction consistency
    foreground-support ratio
    maximum removable spur length
    duplicate-trace separation
    prediction probability threshold

FOR each threshold combination:
    run preprocessing on validation samples;
    compare outputs with manually audited references;
    compute pixel overlap, centerline overlap, exact-topology match,
            endpoint F1, branch-point F1, repair frequency,
            failure frequency, and preprocessing time;
    compute the predefined validation score.
SELECT the best validation combination.
WHEN tied, prefer lower topology failure, fewer repairs, then shorter time.
FREEZE thresholds before test evaluation.
DO NOT retune after inspecting test results.
EXPORT the full validation search table.
```
