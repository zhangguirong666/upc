# 09 Runtime Benchmark

```text
ALGORITHM 9A: MODEL-ONLY LATENCY

START after the UPC-B tensor is already resident on the accelerator.
STOP when the model prediction is complete.

EXCLUDE font I/O, shaping, rendering, binarization, thinning, topology repair,
graph/pathlet extraction, UPC-B encoding, disk I/O, CPU-to-accelerator transfer,
and output postprocessing.

PROTOCOL:
    evaluation mode;
    gradients disabled;
    warm-up iterations;
    synchronization before and after timing;
    repeated measurements;
    report mean, standard deviation, median, P95, throughput,
    batch size, precision, and hardware.

ALGORITHM 9B: END-TO-END LATENCY

START at font-file access.
STOP after prediction postprocessing.

INCLUDE font loading, shaping, rendering, binarization, thinning, repair,
graph construction, pathlet extraction, UPC-B encoding, data transfer,
model inference, and output postprocessing.

OPTIONALLY REPORT stage-level time for every included component.
```
