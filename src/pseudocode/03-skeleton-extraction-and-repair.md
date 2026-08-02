# 03 Skeleton Extraction And Repair

```text
ALGORITHM 3A: SKELETON EXTRACTION

INPUT:
    GLYPH_MASK
    PREPROCESSING_THRESHOLDS
    SKELETON_CONFIGURATION

1. BINARIZE GLYPH_MASK using the validation-selected threshold.
2. REMOVE connected components smaller than the minimum-area threshold.
3. COMPUTE the topology signature of the binary mask.
4. APPLY a topology-preserving thinning operator.
5. COMPUTE the topology signature of the raw skeleton.
6. CALL TOPOLOGY_REPAIR.
7. COMPUTE the topology signature of the repaired skeleton.
8. VALIDATE repaired topology against the source mask.
9. RETURN raw skeleton, repaired skeleton, signatures, repair log, and status.

ALGORITHM 3B: TOPOLOGY REPAIR

A. CONNECTIVITY REPAIR
    Detect components using 8-neighborhood connectivity.
    Collect endpoints from separate components.
    Form candidate endpoint pairs below the gap threshold.
    For each pair, estimate direction consistency, foreground support, and topology change.
    Add a connecting path only when all predefined conditions are satisfied.

B. SPUR REMOVAL
    Convert the skeleton to a graph.
    Identify short terminal branches.
    Tentatively remove each candidate and retain the removal only when topology is preserved.

C. DUPLICATE-TRACE HANDLING
    Detect short near-parallel duplicate traces.
    Retain the trace with better mask support and smoother geometry.
    Reject any change that invalidates topology.

D. FOREGROUND VALIDATION
    Measure support of skeleton points by the source foreground.
    Remove unsupported points only when topology remains valid.

RETURN repaired skeleton and operation log.

ALGORITHM 3C: TOPOLOGY SIGNATURE

CONVERT skeleton to an undirected graph.
COMPUTE connected-component count, endpoint count, regular-point count,
        branch-point count, edge count, node count, cycle rank,
        largest-component ratio, and isolated-point count.
RETURN topology signature.

ALGORITHM 3D: FAILURE CASE EXPORT

WHEN a sample fails, record font family, Unicode, script, source mask reference,
raw skeleton reference, repaired skeleton reference, difference map reference,
pre/post topology, attempted operations, and failure category.
```
