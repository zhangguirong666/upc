# 00 Master Pipeline

```text
ALGORITHM 0: UPC-B COMPLETE PIPELINE

INPUT:
    FONT_DIRECTORY
    SELECTED_UNICODE_FILE
    FONT_SOURCE_LICENSE_FILE
    CONFIGURATION
    RANDOM_SEEDS = {42, 123, 2024}

OUTPUT:
    FONT_MANIFEST
    FONT_FAMILY_SPLIT
    GLYPH_MASKS
    RAW_SKELETONS
    REPAIRED_SKELETONS
    PATHLET_RECORDS
    UPC_CODEBOOK_MANIFEST
    UPC_B_RECORDS
    MODEL_RESULT_TABLES
    RUNTIME_REPORTS
    FAILURE_CASE_REPORTS

PROCEDURE:
    1. Validate metadata and configuration fields.
    2. Record software and hardware environment.
    3. Build a font manifest.
    4. Group fonts by normalized family identity.
    5. Split complete font families into training, validation, and test sets.
    6. Load and validate the selected Unicode list.
    7. Select preprocessing thresholds using validation data only.
    8. For each valid font-Unicode pair:
           a. shape and render the glyph;
           b. binarize the rendered glyph;
           c. extract a topology-preserving skeleton;
           d. repair small discontinuities and remove spurious branches;
           e. validate topology;
           f. convert the skeleton into a graph;
           g. decompose the graph into canonical pathlets;
           h. save preprocessing metadata and failures.
    9. Fit the UPC codebook using training-family pathlets only.
   10. Encode every valid sample as UPC-B tokens and spatial anchors.
   11. Train all model variants with seeds 42, 123, and 2024.
   12. Evaluate all variants on the same fixed test families.
   13. Aggregate pixel, geometric, and topology metrics.
   14. Benchmark model-only and end-to-end runtime separately.
   15. Export per-seed, per-family, per-script, and macro-average results.
END ALGORITHM
```
