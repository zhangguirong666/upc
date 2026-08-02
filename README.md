# UPC-B Methodological Pseudocode

> A GitHub-ready, non-executable methodological repository for the Unified Path Coding (UPC) and UPC-B skeleton-reconstruction pipeline.

[中文说明](README.zh-CN.md)

## Scope

This repository provides **non-executable pseudocode**, metadata schemas, configuration templates, evaluation definitions, and reproducibility protocols. It supports methodological inspection and independent reimplementation.

It does **not** include executable source code, private font files, trained checkpoints, learned codebook centroids, proprietary annotations, or unpublished implementation details. Therefore, this repository cannot directly reproduce the paper's numerical results.

## Included materials

- font manifest and font-family-level train/validation/test splitting;
- selected-Unicode schemas and a Mongolian core example list;
- font-source and license metadata;
- skeleton extraction, thinning, repair, and topology validation pseudocode;
- graph, pathlet, codebook, and UPC-B encoding pseudocode;
- shared, script-specific, deterministic, recurrent, pixel, token-only, and anchor-only controls;
- random seeds, model configuration, batch-size, precision, and threshold protocols;
- pixel, geometric, and topology metrics;
- model-only and end-to-end runtime definitions;
- manual audit and failure-case reporting schemas.

## Repository structure

```text
.
├── .github/
├── codebook/
├── configs/
├── docs/
├── evaluation/
├── examples/
├── metadata/
├── src/pseudocode/
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── README.zh-CN.md
└── RELEASE_CHECKLIST.md
```

## Reading order

1. [`docs/method-overview.md`](docs/method-overview.md)
2. [`src/pseudocode/00-master-pipeline.md`](src/pseudocode/00-master-pipeline.md)
3. [`docs/reproducibility-protocol.md`](docs/reproducibility-protocol.md)
4. [`evaluation/metric-definitions.md`](evaluation/metric-definitions.md)
5. [`docs/disclosure-boundary.md`](docs/disclosure-boundary.md)

## Repository status

Files under `src/pseudocode/` are Markdown descriptions rather than executable implementations. Search for `REPLACE_ME` before public release and replace all applicable metadata and experimental settings.

## Recommended manuscript wording

> We release a non-executable methodological pseudocode and reproducibility-protocol repository that documents the complete UPC/UPC-B workflow. The release supports methodological inspection and independent reimplementation, but does not constitute a full source-code and artifact release.
