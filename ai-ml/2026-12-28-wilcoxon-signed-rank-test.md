# Wilcoxon signed-rank test — 2026-12-28

I used this in my [F1 lap-time project](https://github.com/the-dilma/f1-laptime-paper) to check whether the models really beat the naive baseline race by race. Writing down properly what it does.

## The question it answers
"I measured the **same things twice** under two conditions — is one condition consistently better, or could the difference be luck?"

Example: MAE of the random forest vs MAE of the naive baseline, **on the same 20 races** → paired data.

## Why not a paired t-test?
- The paired t-test assumes the differences are roughly **normally distributed**
- With small samples (like 20 races) or outliers, that's hard to trust
- Wilcoxon is **non-parametric** — it doesn't assume normality, it works with ranks

## How it works
1. For each pair, compute the difference (baseline − model)
2. Drop any zero differences
3. Rank the **absolute** differences from smallest to largest
4. Put the sign (+/−) back on each rank
5. Add up the positive ranks (W+) and the negative ranks (W−)
6. If one side is much bigger than the other → the difference is unlikely to be chance → small p-value

## In Python

    from scipy.stats import wilcoxon

    # made-up example: MAE per race (seconds)
    baseline = [0.41, 0.38, 0.45, 0.36, 0.40, 0.39, 0.43, 0.37]
    model    = [0.37, 0.36, 0.40, 0.35, 0.36, 0.37, 0.39, 0.36]

    stat, p = wilcoxon(baseline, model, alternative="greater")
    print(stat, p)   # small p → model's error is consistently lower

`alternative="greater"` tests one direction: "is the baseline's error greater than the model's?"

## Paired vs unpaired
| Situation | Test |
|---|---|
| Same items, two conditions (paired), normal differences | Paired t-test |
| Same items, two conditions (paired), no normality assumption | **Wilcoxon signed-rank** |
| Two separate groups (unpaired), no normality assumption | Mann–Whitney U |

## Reminder to self
A small p-value says the difference is **consistent**, not that it's **big**. Always report the effect size too (e.g. "7.9% lower MAE"), not just p.

## Still need to understand
- [ ] Multiple comparisons — if I test 3 models against the baseline, should I correct the p-values (e.g. Bonferroni)?
