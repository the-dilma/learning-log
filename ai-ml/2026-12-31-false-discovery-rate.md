# False discovery rate (Benjamini–Hochberg) — 2026-12-31

Follow-up from [Multiple comparisons](2026-12-30-multiple-comparisons.md): what to use when testing *hundreds* of things.

## Why Bonferroni breaks down
Bonferroni and Holm control the chance of **even one** false positive (the family-wise error rate). With 1,000 tests, Bonferroni needs p < 0.00005 — almost nothing passes, so real effects get missed.

## A different goal: control the *proportion* of false positives
The **false discovery rate (FDR)** = out of everything I call significant, what fraction is wrong?
FDR = 0.05 → "about 5% of my discoveries may be false, and I accept that."

Used a lot in genomics (thousands of genes), feature screening and A/B testing many metrics.

## Benjamini–Hochberg procedure
1. Sort the m p-values from smallest to largest: p(1) ≤ p(2) ≤ … ≤ p(m)
2. For each rank k, compute the threshold (k / m) × α
3. Find the **largest** k where p(k) ≤ (k / m) × α
4. Call tests 1 to k significant

## Example (made-up, m = 10, α = 0.05)
| Rank k | p-value | Threshold (k/10 × 0.05) | Pass? |
|---|---|---|---|
| 1 | 0.001 | 0.005 | ✅ |
| 2 | 0.008 | 0.010 | ✅ |
| 3 | 0.039 | 0.015 | ❌ |
| 4 | 0.041 | 0.020 | ❌ |
| 5 | 0.042 | 0.025 | ❌ |
| … | … | … | ❌ |

→ BH: 2 significant. Bonferroni (p < 0.005): only 1.

## In Python

    from statsmodels.stats.multitest import multipletests

    p = [0.001, 0.008, 0.039, 0.041, 0.042, 0.060, 0.074, 0.205, 0.212, 0.216]

    for method in ["bonferroni", "fdr_bh"]:
        reject, p_adj, _, _ = multipletests(p, alpha=0.05, method=method)
        print(method, reject.sum(), "significant")

    # bonferroni 1 significant
    # fdr_bh 2 significant

## Which correction when?
| Situation | Use |
|---|---|
| A few comparisons, any false positive is costly | Holm (or Bonferroni) |
| Many tests, exploring / screening | Benjamini–Hochberg (FDR) |

## Still need to understand
- [ ] Why BH still works when tests are positively correlated
