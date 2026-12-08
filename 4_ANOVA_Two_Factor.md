# 4. ANOVA — Two Factor (with and without replication)

File: `4. DA_ANOVA_ TWO FACTOR.xlsx`
Sheets: `ANOVA 2 FACTOR WITH REPLICATION` (solved), `ANOVA WITHOUT REPLICATION` (solved), `Assignment 1` (with replication), `Assignment 2` (without replication).

Read guide 3 first. This is the same idea with **two factors** at the same time.

## What is this?

One-way ANOVA: does Training method affect productivity?
Two-way ANOVA: do **Training method** AND **Department** affect productivity — and do they **interact**?

**Interaction** = the effect of one factor *depends on* the other. Example: Training C is great in Production but useless in Packaging. If Training C is better by about the same amount in every department, there is **no interaction**.

## With or without replication? (sure question)

| | With replication | Without replication |
|--|------------------|---------------------|
| Observations per combination (cell) | **2 or more** (class: 3 employees per training × department) | **exactly 1** |
| Tests you get | Factor 1, Factor 2, **Interaction** | Factor 1, Factor 2 only |
| Excel rows in ANOVA table | Sample, Columns, Interaction, Within | Rows, Columns, Error |
| Number of hypothesis pairs | 3 | 2 |

**Why no interaction without replication?** With one value per cell there is no variation *inside* a cell, so Excel cannot separate interaction from random error — they are merged into the "Error" row.

## How to do it in Excel

**With replication**

1. **Data → Data Analysis → Anova: Two-Factor With Replication**
2. **Input Range**: the whole table **including the header row and the label column** (class: `A8:C17`).
3. **Rows per sample**: number of repeats per combination (class: **3**).
4. Alpha 0.05 → Output Range → OK.

Data must be stacked like the class sheet: all A rows together, then B rows, then C rows, same count each.

**Without replication**

1. **Data → Data Analysis → Anova: Two-Factor Without Replication**
2. Input Range including headers and label column (class: `A7:E12`). Tick **Labels**. Alpha 0.05 → OK.

## How to read the output

| Excel row | Means |
|-----------|-------|
| **Sample** (with rep.) / **Rows** (without) | the factor written **down the rows** (first column labels) |
| **Columns** | the factor written **across the column headers** |
| **Interaction** | both factors together |
| **Within** / **Error** | random variation |

For **each** row apply the same rule: p < 0.05 (or F > F crit) → reject H0 → that factor matters.

df formulas (a = levels of row factor, b = levels of column factor, r = replications):
Sample = a − 1; Columns = b − 1; Interaction = (a − 1)(b − 1); Within = ab(r − 1); Total = abr − 1.
Without replication: Rows = a − 1; Columns = b − 1; Error = (a − 1)(b − 1); Total = ab − 1.

## Class example 1 — WITH replication (Training × Department)

Factor 1: Training method (A, B, C) — in rows → **Sample**. Factor 2: Department (Production, Packaging) → **Columns**. Dependent: daily productivity. 3 employees per cell.

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Sample (Training) | 919 | 2 | 459.5 | **114.875** | 1.5E-08 | 3.885 |
| Columns (Department) | 264.5 | 1 | 264.5 | **66.125** | 3.2E-06 | 4.747 |
| Interaction | 19 | 2 | 9.5 | **2.375** | **0.135** | 3.885 |
| Within | 48 | 12 | 4 | | | |
| Total | 1250.5 | 17 | | | | |

**A. Training method**
- H0: There is no significant difference in employee productivity among training methods. H1: There is a significant difference.
- p ≈ 0.00 < 0.05; F 114.87 > F crit 3.885 → **Reject H0**.
- Training method has a statistically significant influence on productivity. (Means: A 39.5, B 48, C 57 → C best.)

**B. Department**
- H0: There is no significant difference in productivity between departments. H1: There is.
- p ≈ 0.00 < 0.05; F 66.125 > 4.747 → **Reject H0**.
- Department has a significant influence (Production 52 vs Packaging 44.33). Manager should find out why Packaging is lower — workload, skills, working conditions — and support it.

**C. Interaction**
- H0: The effect of training method on productivity does not differ between departments. H1: It differs across departments.
- p = 0.135 > 0.05; F 2.375 < 3.885 → **Fail to reject H0**.
- Insufficient evidence of interaction: the training effect is the same in both departments.

## Class example 2 — WITHOUT replication (Advertising strategy × Region)

Factor 1: Advertising strategy (A–E) → **Rows**. Factor 2: Region (North, South, East, West) → **Columns**. Dependent: sales revenue. One value per cell.

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Rows (Strategy) | 3962.8 | 4 | 990.7 | **107.296** | 2.8E-09 | 3.259 |
| Columns (Region) | 628.95 | 3 | 209.65 | **22.706** | 3.1E-05 | 3.490 |
| Error | 110.8 | 12 | 9.233 | | | |
| Total | 4702.55 | 19 | | | | |

- **Strategy:** p < 0.05, F 107.296 > 3.259 → Reject H0. Average sales differ significantly among strategies; the choice of strategy matters. (Best: C, mean 143.75.)
- **Region:** p < 0.05, F 22.706 > 3.490 → Reject H0. Average sales differ among regions; use different strategies for different locations. (Best: West, 130.6; lowest: South, 116.)

## Assignment 1 — WITH replication (3 trainings × 3 departments × 3 obs) — answers

1. Factors: Training method (A, B, C) and Department (Production, Packaging, Quality Control). Dependent: daily productivity (units per employee).
2. Hypotheses:
   - Training — H0: no significant difference in mean productivity among training methods; H1: there is.
   - Department — H0: no significant difference in mean productivity among departments; H1: there is.
   - Interaction — H0: the effect of training method does not differ across departments (no interaction); H1: it does.
3. Excel: Input `A13:D22`, Rows per sample = **3**.

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Sample (Training) | 1570.67 | 2 | 785.33 | **543.69** | 8.1E-17 | 3.555 |
| Columns (Department) | 224.67 | 2 | 112.33 | **77.77** | 1.4E-09 | 3.555 |
| Interaction | 5.33 | 4 | 1.33 | **0.92** | **0.472** | 2.928 |
| Within | 26 | 18 | 1.44 | | | |
| Total | 1826.67 | 26 | | | | |

4. Training: p < 0.05, F > F crit → reject H0 (significant). Department: p < 0.05, F > F crit → reject H0 (significant). Interaction: p = 0.472 > 0.05, F 0.92 < 2.928 → fail to reject H0 (not significant).
5. **Training C** has the highest average productivity (58.78; B = 48.78, A = 40.11).
6. **No.** Interaction is not significant, so the training effect is consistent across departments (C is best everywhere).
7. Implications: roll out Training C in all departments; Production is the most productive (53) and Packaging the lowest (46; QC 48.67) → investigate and support Packaging; no need for department-specific training programmes since there is no interaction.

## Assignment 2 — WITHOUT replication (5 strategies × 4 regions) — answers

1. Factors: Advertising strategy (A–E) and Geographical region (N, S, E, W). Dependent: sales revenue (₹ thousands).
2. Hypotheses:
   - Strategy — H0: no significant difference in mean sales revenue among strategies; H1: there is.
   - Region — H0: no significant difference in mean sales revenue among regions; H1: there is.
3. Excel: Input `A13:E18`, tick Labels.

| Source | SS | df | MS | F | P-value | F crit |
|--------|---:|---:|---:|--:|--------:|-------:|
| Rows (Strategy) | 3436.7 | 4 | 859.18 | **752.56** | 2.7E-14 | 3.259 |
| Columns (Region) | 845.8 | 3 | 281.93 | **246.95** | 4.8E-11 | 3.490 |
| Error | 13.7 | 12 | 1.14 | | | |
| Total | 4296.2 | 19 | | | | |

4. Both p-values < 0.05 and both F > F crit → reject both nulls. Strategy and region each significantly affect sales revenue.
5. **Strategy C** has the highest average (144.25). Order: C 144.25, E 137, B 125.5, D 116.5, A 108.25.
6. **West** has the highest average (135.4). North 128.4, East 123.8, South 117.6.
7. Only one observation per strategy–region combination → no within-cell variation → the interaction effect cannot be separated from random error (it is merged in the Error term).
8. Adopt Strategy C (then E); drop or redesign A; put more focus on West and North, and investigate / customise the approach for South; collect repeated observations in future to test interaction.

## Copy-paste slips in the class sheet (do not copy)

- Under "B. Department" and "C. Interactions" the sentence "Training Method has a statistically significant influence…" was pasted again by mistake. Write the department / interaction conclusion instead.
- In the without-replication sheet the notes say "f statistic(2.375) > f-critical value(3.885)" and "f statistic(22) > f-critical value(3.885)". Those numbers were copied from the other sheet. Correct: **107.296 > 3.259** (strategy) and **22.706 > 3.490** (region).

## MCQ facts

- Two-way ANOVA = two independent factors, one numeric dependent variable.
- Replication = 2 or more observations per combination.
- Interaction can be tested **only with replication**.
- With replication → 3 F-tests (Sample, Columns, Interaction). Without → 2 F-tests (Rows, Columns).
- "Sample" in Excel output = the row factor. "Within" = error.
- "Rows per sample" = number of replications.
- F = MS of that source ÷ MS Within (or MS Error).
- If interaction is significant, interpret the main effects with caution — the effect of one factor depends on the level of the other.
