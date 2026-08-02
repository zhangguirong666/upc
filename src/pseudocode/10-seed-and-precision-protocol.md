# 10 Seed And Precision Protocol

```text
ALGORITHM 10A: RANDOM-SEED PROTOCOL

FOR each experimental seed:
    set runtime hash seed;
    set standard-library seed;
    set numerical-library seed;
    set deep-learning CPU seed;
    set accelerator seeds;
    enable deterministic execution when supported;
    record any remaining nondeterministic operation.

REPORT separately:
    family-split seed
    codebook seed
    model-initialization seed
    data-loader seed
    augmentation seed

ALGORITHM 10B: PRECISION PROTOCOL

REPORT training precision, validation precision, final metric-evaluation precision,
runtime-benchmark precision, master-weight precision, and loss-scaling strategy.
REQUIRE identical final quality-evaluation precision for compared models.
REPORT FP32 and mixed-precision runtime separately.
```
