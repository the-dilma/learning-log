# Multiple comparisons (Bonferroni & Holm) — 2026-12-30

Follow-up from [Wilcoxon signed-rank test](2026-12-28-wilcoxon-signed-rank-test.md): if I test 3 models against a baseline, do I need to correct the p-values?

## The problem
With a significance level of α = 0.05, each test has a 5% chance of a false positive ("significant" when it's really just luck).

Run many tests and those chances add up:

| Number of tests | Chance of at least one false positive |
|---|---|
| 1 | 5% |
| 3 | ~14% |
| 10 | ~40% |
| 20 | ~64% |

(Formula: 1 − (1 − 0.05)^m, for m independent tests)

So the more models or features I test, the more likely I "find" something that isn't real.

## Bonferroni correction
Divide α by the number of tests m.
- 3 tests → each must have p < 0.05 / 3 ≈ **0.0167**
- Simple and safe, but **strict** — can miss real effects when m is large

## Holm correction (less strict, still safe)
1. Sort the p-values from smallest to largest
2. Compare the smallest to α/m, the next to α/(m−1), the next to α/(m−2), …
3. Stop at the first one that fails — it and everything after it are not significant

Holm controls false positives just as well as Bonferroni but rejects more often, so it's usually the better default.

## In Python

    from statsmodels.stats.multitest import multipletests

    # made-up p-values: 3 models vs baseline
    p_values = [0.004, 0.019, 0.030]

    for method in ["bonferroni", "holm"]:
        reject, p_adj, _, _ = multipletests(p_values, alpha=0.05, method=method)
        print(method, reject, p_adj.round(3))

    # bonferroni [ True False False] [0.012 0.057 0.09 ]
    # holm       [ True  True  True] [0.012 0.038 0.038]

Same data, different conclusions: Bonferroni keeps only the first model as significant, Holm keeps all three.

## When to correct
- Testing several models/conditions and claiming "X is significantly better" → correct
- One pre-planned main comparison → usually no correction needed
- Always say in the paper which correction was used (or why none was)

## Still need to understand
- [ ] False discovery rate (Benjamini–Hochberg) — used when testing hundreds of things, e.g. genes
