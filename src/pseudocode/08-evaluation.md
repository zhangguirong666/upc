# 08 Evaluation

```text
ALGORITHM 8A: RECONSTRUCTION EVALUATION

FOR each sample:
    binarize prediction using the frozen threshold;
    compute Dice, IoU, precision, recall, and centerline Dice;
    compute symmetric Chamfer distance and average skeleton distance;
    compute connected-component error, endpoint F1, branch-point F1,
            cycle-rank error, isolated-component count, and exact-topology match;
    store model, seed, family, Unicode, script, pathlet count, and metrics.

AGGREGATE per glyph, family, script, seed, and model.
REPORT macro-average across scripts, micro-average across glyphs,
and mean plus standard deviation across seeds.

ALGORITHM 8B: ZERO-SHOT SCRIPT EVALUATION

FOR each held-out script S:
    exclude S from training, codebook fitting, model selection, and threshold tuning;
    train using the remaining scripts;
    evaluate on the fixed test families of S;
    compare shared, script-specific, deterministic, and pixel baselines.

ALGORITHM 8C: SHARED-CODEBOOK ANALYSIS

FOR each codebook token:
    count scripts using it;
    compute frequency per script;
    estimate script-distribution entropy;
    classify as broadly shared, sparsely shared, or script-concentrated.
REPORT token-sharing proportions and their relationship to reconstruction quality.
```
