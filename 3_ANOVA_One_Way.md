# 3. ANOVA — One Way (Single Factor)

File: `3. DA_ANOVA.xlsx`
Sheets: `CLASSWORK_1` (3 training methods, solved), `CLASSWORK_2` (3 promotional strategies, unsolved), `ASSIGNMENT` (3 logistics providers, unsolved).

## What is this?

ANOVA = **AN**alysis **O**f **VA**riance. It answers:

> "I have 3 or more groups. Their averages look different. Is the difference **real**, or just luck?"

Example: 10 employees each got Training A, B or C. Average output was 74, 80.3, 86.4. Is training type really making a difference?

- **Factor / independent variable** = the thing that defines the groups (Training method).
- **Dependent variable** = the number you measure (Production output).
- **One-way / single factor** = only ONE factor. (Your note: "only one factor".)

## Hypotheses (write these every time)

- **H0:** There is no significant difference in the mean [dependent variable] among the [groups]. (μA = μB = μC)
- **H1:** At least one group mean is different.

## How to do it in Excel

1. **Data → Data Analysis → Anova: Single Factor → OK**
2. **Input Range**: the group columns including headers (Classwork 1: `C2:E12`). Not the serial-number column.
3. Grouped By: **Columns**. Tick **Labels in first row**. Alpha: **0.05**.
4. Output Range: an empty cell → OK.

Group means only: `=AVERAGE(C3:C12)`.

## How to read the output

**SUMMARY table**: Count, Sum, **Average** (the group mean), Variance for each group.

**ANOVA table**:

| Column | What it is | How it is calculated |
|--------|-----------|----------------------|
| SS | Sum of Squares (amount of variation) | — |
| df | degrees of freedom | Between = **k − 1**; Within = **n − k**; Total = n − 1 |
| MS | Mean Square | **MS = SS ÷ df** |
| F | F statistic | **F = MS between ÷ MS within** |
| P-value | probability the difference is just chance | compare with 0.05 |
| F crit | cut-off F value | compare with F |

k = number of groups, n = total observations.

- **Between Groups** = variation caused by the factor.
- **Within Groups** = random variation inside each group (error).

**Decision:** p < 0.05 → reject H0. Also F > F crit → reject H0. (`E-08` means ×10⁻⁸, almost 0.)

## Classwork 1 — training methods (solved in class)

| Group | Mean |
|-------|-----:|
| Training A | 74 |
| Training B | 80.3 |
| Training C | 86.4 |

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Between Groups | 768.87 | 2 | 384.43 | **31.99** | 7.55E-08 | 3.354 |
| Within Groups | 324.5 | 27 | 12.02 | | | |
| Total | 1093.37 | 29 | | | | |

Check the arithmetic yourself: df between = 3 − 1 = 2; df within = 30 − 3 = 27; MS = 768.87 ÷ 2 = 384.43; F = 384.43 ÷ 12.02 = 31.99.

**Conclusion (class wording):** As the p-value is < 0.05, we reject the null hypothesis. There is sufficient statistical evidence to conclude that a significant difference exists in average employee performance among the three training programs. Further, the F statistic (31.99) is greater than the F-crit value (3.35), which confirms the rejection. HR should prefer Training C (highest mean 86.4).

## Classwork 2 — promotional strategies (answer)

- Independent variable: Promotional strategy (A, B, C). Dependent variable: Weekly sales revenue (₹ thousands).
- H0: mean sales revenue is the same for all three strategies. H1: at least one differs.

| Group | Mean |
|-------|-----:|
| Strategy A | 108.1 |
| Strategy B | 108.9 |
| Strategy C | 110.0 |

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Between Groups | 18.2 | 2 | 9.1 | **0.38** | **0.687** | 3.354 |
| Within Groups | 645.8 | 27 | 23.92 | | | |
| Total | 664 | 29 | | | | |

**Conclusion:** p = 0.687 > 0.05 and F (0.38) < F crit (3.35) → **fail to reject H0**. There is no statistically significant difference in mean sales revenue among the three strategies. The company cannot conclude that one strategy performs better; the small differences in averages are due to chance.

**Recommendation:** since all perform alike, choose the cheapest / easiest strategy to run, or collect more data before investing in any one.

This is the "opposite" case from Classwork 1 — learn both wordings.

## Assignment — logistics providers (answer)

1. Means: **Provider A = 44.9**, **Provider B = 51.0**, **Provider C = 60.8** minutes.
2. H0: mean delivery time is the same for all three providers. H1: at least one provider's mean delivery time is different.
3. ANOVA at 5%:

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Between Groups | 1286.87 | 2 | 643.43 | **35.71** | 2.61E-08 | 3.354 |
| Within Groups | 486.5 | 27 | 18.02 | | | |
| Total | 1773.37 | 29 | | | | |

4. F = 35.71 > F crit 3.354, and p ≈ 0.00000003 < 0.05 → **reject H0**.
5. Yes, there is a statistically significant difference in delivery time among providers.
6. **Provider A** has the lowest average delivery time (44.9 min).
7. **No.** ANOVA only tells that *at least one* mean differs; it does not say *which pairs* differ. To claim A is faster than both B and C you need a **post-hoc test** (e.g. Tukey HSD) or pairwise t-tests.
8. Give more deliveries to Provider A, review / renegotiate with Provider C (slowest), and confirm with a post-hoc test, also weighing cost and reliability.

## Your own notes from the sheet

- "df = how many independent values are available for calculation"; k = number of groups, n = total observations; between = k − 1; within = n − k.
- "Mean square = sum of squares / df".
- "If E is written then the value is very close to 0."
- "p value < 0.05 → reject null"; "F > F-crit → reject null".
- "Replication means 2 or more observations"; "Interaction impact requires more observations" (this leads into file 4).

## MCQ facts

- ANOVA compares **means** (by analysing variance) of **3 or more** groups. For 2 groups use a t-test.
- Test statistic: **F**. F = MS between / MS within. F is never negative.
- df between = k − 1, df within = n − k, df total = n − 1.
- SS total = SS between + SS within.
- Large F / small p → groups differ. F near 1 → no difference.
- 5% significance level means alpha = 0.05.
- ANOVA does not tell which group differs → post-hoc test.
- Assumptions: independent observations, roughly normal data, equal variances.
