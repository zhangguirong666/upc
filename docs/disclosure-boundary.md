# Disclosure Boundary

## Disclosed

- pipeline stages and ordering;
- input/output definitions;
- font-family split rules;
- selected-Unicode schema;
- font-source and license metadata schema;
- skeleton extraction and topology-repair logic at algorithmic level;
- UPC pathlet and UPC-B encoding logic;
- codebook construction protocol;
- model comparison design;
- random-seed policy;
- threshold-selection protocol;
- evaluation metrics;
- model-only and end-to-end timing definitions;
- batch-size and precision reporting fields.

## Withheld

- executable implementation;
- exact low-level morphology kernels and proprietary repair heuristics;
- learned codebook centroid arrays;
- trained checkpoints;
- non-redistributable fonts;
- private annotations;
- unpublished failure-handling rules;
- internal engineering optimizations.

This boundary allows methodological review without transferring a production-ready
implementation.
