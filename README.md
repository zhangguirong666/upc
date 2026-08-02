# UPC-B Methodological Code and Reproducibility Resources

> A GitHub-ready methodological and reproducibility repository for the Unified Path Coding (UPC) and UPC-B skeleton-reconstruction pipeline.

[中文说明](README.zh-CN.md)

## Scope

This repository provides methodological specifications, algorithmic procedures, metadata schemas, configuration templates, evaluation definitions, and reproducibility protocols for the UPC/UPC-B framework.

The repository documents the complete workflow from font organization and skeleton preprocessing to UPC-B encoding, model evaluation, and runtime measurement. It supports methodological inspection, experimental verification, and independent implementation.

The repository does not include the full production implementation, private font files, trained checkpoints, learned codebook centroids, proprietary annotations, or unpublished engineering components. Exact reproduction of the numerical results therefore requires the corresponding experimental data, trained artifacts, and complete implementation environment.

## Included materials

- font manifest construction and font-family-level train/validation/test splitting;
- selected-Unicode schemas and a Mongolian core example list;
- font-source and license metadata;
- skeleton extraction, thinning, connectivity repair, and topology validation procedures;
- skeleton graph construction, pathlet decomposition, codebook construction, and UPC-B encoding;
- shared, script-specific, deterministic, recurrent, pixel-based, token-only, and anchor-only comparison protocols;
- random seeds, model configurations, batch-size settings, precision modes, and threshold-selection procedures;
- pixel-level, geometric, and topology-level evaluation metrics;
- model-only and end-to-end runtime measurement protocols;
- manual audit procedures and failure-case reporting schemas.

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
├── src/methods/
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── README.zh-CN.md
└── RELEASE_CHECKLIST.md
