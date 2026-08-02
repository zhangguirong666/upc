# Timing Protocol

## Model-only
Start after UPC-B tensors are resident on the accelerator and stop when prediction completes. Exclude preprocessing, disk I/O, encoding, CPU-to-accelerator transfer, and postprocessing.

## End-to-end
Start at font-file access and include shaping, rendering, thinning, repair, graph and pathlet extraction, UPC-B encoding, transfer, inference, and postprocessing.

Report warm-up count, measurement count, synchronization policy, mean, standard deviation, median, P95, throughput, batch size, precision, and hardware.
