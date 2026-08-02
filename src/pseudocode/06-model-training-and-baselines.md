# 06 Model Training And Baselines

```text
ALGORITHM 6: MODEL TRAINING AND CONTROLLED BASELINES

MODEL VARIANTS:
    M1 Shared UPC-B Transformer: token + anchor input, all training scripts.
    M2 Token-only Transformer: token fields only.
    M3 Anchor-only Transformer: anchor fields only.
    M4 UPC-B recurrent baseline: same UPC-B input with recurrent decoder.
    M5 Deterministic UPC-B decoder: no learned contextual decoder.
    M6 Pixel-input baseline: raster structural input to skeleton output.
    M7 Script-specific UPC-B model: trained independently for each script.

FOR seed in {42, 123, 2024}:
    SET all random-number generators.
    FOR each model variant:
        initialize model;
        use the same fixed split;
        use the reported batch size, optimizer, schedule, and precision;
        train using the predefined stopping rule;
        select checkpoint using validation data only;
        evaluate once on the fixed test set;
        save per-sample predictions and metrics.

FAIRNESS CONDITIONS:
    same train/validation/test families;
    same target resolution;
    same Unicode-selection policy;
    same output threshold;
    same stopping rule;
    same seeds;
    same evaluation implementation;
    same final evaluation precision.

OPTIONAL FACTORIAL STUDY:
    A shared codebook + shared decoder
    B shared codebook + script-specific decoder
    C script-specific codebook + shared decoder
    D script-specific codebook + script-specific decoder
```
