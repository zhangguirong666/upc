# 04 Graph Pathlet Upcb

```text
ALGORITHM 4A: SKELETON GRAPH CONSTRUCTION

USE 8-neighborhood connectivity.
CREATE graph nodes at endpoints, branch points, and designated cycle-start points.
TRACE maximal degree-2 chains as graph edges.
RETURN graph.

ALGORITHM 4B: PATHLET DECOMPOSITION

1. Traverse maximal chains between graph key nodes.
2. For cyclic components without natural endpoints, insert a canonical cycle-start node.
3. Split long or high-curvature chains at candidate split points.
4. If pathlet count exceeds the limit, iteratively merge adjacent pathlets with minimum cost.
5. Define merge cost using endpoint proximity, tangent continuity, curvature discontinuity,
   and resulting length.
6. Canonicalize every pathlet direction.
7. Sort pathlets using a fixed script-independent spatial order.
8. RETURN ordered pathlets.

ALGORITHM 4C: CANONICAL DIRECTION

FOR an open pathlet:
    compare start and end using normalized spatial keys;
    reverse when the end key precedes the start key.
FOR a closed pathlet:
    select a canonical spatial minimum as start;
    enforce one fixed winding orientation.

ALGORITHM 4D: UPC-B ENCODING

FOR each pathlet:
    derive a normalized geometric descriptor;
    assign the nearest codebook token;
    quantize start, end, and center anchors;
    record token, anchors, normalized length, and validity flag.
ADD boundary indicators.
PAD to the maximum pathlet count.
CREATE a padding mask.
RETURN UPC-B record.
```
