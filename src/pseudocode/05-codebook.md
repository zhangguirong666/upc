# 05 Codebook

```text
ALGORITHM 5: UPC CODEBOOK CONSTRUCTION

INPUT:
    TRAINING-FAMILY PATHLETS ONLY
    CODEBOOK SIZE K
    FEATURE DEFINITION
    CODEBOOK SEED

1. Exclude validation-family and test-family pathlets.
2. Derive an abstract geometric descriptor for each training pathlet.
3. Fit feature normalization on training descriptors only.
4. Transform training descriptors using the fitted normalization.
5. Run K-means with fixed K, initialization policy, seed, restart count,
   and maximum iteration count.
6. Save a manifest containing codebook version, K, feature-schema identifier,
   normalization-schema identifier, fitting split, random seed, training hashes,
   and convergence summary.
7. Keep learned centroid values private unless explicitly released.
RETURN codebook reference and manifest.
```
