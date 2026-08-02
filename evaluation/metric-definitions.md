# Evaluation Metric Definitions

## Pixel and centerline metrics

- Dice
- IoU
- pixel precision and recall
- centerline Dice (clDice)

## Geometric metrics

- symmetric Chamfer distance
- average symmetric skeleton distance

## Topology metrics

- connected-component count error
- endpoint precision, recall, and F1
- branch-point precision, recall, and F1
- cycle-rank absolute error
- isolated-component count
- exact-topology-match rate

## Exact topology match

A sample is an exact topology match only when all predefined conditions are satisfied,
including component count, cycle rank, and tolerance-bounded endpoint and branch-point
counts. Tolerances must be frozen before test evaluation.
