# Reproducibility Protocol

Every font and glyph sample must have stable identifiers. All styles in the same font family remain in one split. Feature normalization and K-means fitting use training-family pathlets only. Thresholds are selected using validation data only and frozen before test evaluation.

Report separate seeds for family split, codebook, model initialization, data loading, and augmentation. Report physical batch size, gradient accumulation, effective batch size, precision mode, hardware, software, and stopping criteria.
