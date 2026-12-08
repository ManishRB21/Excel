# START HERE — 5-hour plan and the one rule that runs through everything

## What your 5 Excel files are

| # | File | Topic in one line | Guide |
|---|------|-------------------|-------|
| 1 | DA_missing value_outliers | Clean dirty data: find blanks, find crazy values, fix them | `1_Missing_Values_Outliers.md` |
| 2 | DA_Correlation | Do two numbers move together? (r between −1 and +1) | `2_Correlation.md` |
| 3 | DA_ANOVA | Are the averages of 3+ groups really different? (one factor) | `3_ANOVA_One_Way.md` |
| 4 | DA_ANOVA_TWO FACTOR | Same, but with two factors at once (+ interaction) | `4_ANOVA_Two_Factor.md` |
| 5 | DA_REGRESSION | Predict Y from X with an equation Y = a + bX | `5_Regression.md` |

Your own note in the regression file (cell M13) says: **"10 mcq, 10×3, 20×1"** — looks like the paper pattern your teacher gave. Short answers and one-line interpretations matter, so memorise the answer templates in each guide.

## Suggested use of 5 hours

| Time | Do this |
|------|---------|
| 0:00–0:15 | This page. Turn on the Excel add-in (below). |
| 0:15–1:00 | Guide 3 (one-way ANOVA) — do Classwork 2 yourself in Excel, compare with my answer. |
| 1:00–1:50 | Guide 4 (two-factor ANOVA) — do both Assignments. |
| 1:50–2:50 | Guide 5 (regression) — do both Assignments. Biggest topic. |
| 2:50–3:30 | Guide 2 (correlation). |
| 3:30–4:15 | Guide 1 (missing values / outliers) — formulas need typing practice. |
| 4:15–5:00 | Re-read only the "Answer template" and "MCQ facts" sections of every guide. |

## Turn on the tool you need for files 2–5 (do this first)

1. Excel → **File → Options → Add-ins**
2. Bottom: *Manage: Excel Add-ins* → **Go**
3. Tick **Analysis ToolPak** → OK
4. Now **Data tab → Data Analysis** (far right) exists.

| You want | Pick this in Data Analysis |
|----------|---------------------------|
| Correlation table | Correlation |
| 1 factor, 3+ groups | Anova: Single Factor |
| 2 factors, several values per cell | Anova: Two-Factor With Replication |
| 2 factors, one value per cell | Anova: Two-Factor Without Replication |
| Predict Y from X('s) | Regression |

Always tick **Labels** (or "Labels in first row") when your selection includes the header row.

## The ONE rule (used in ANOVA and regression)

Every test starts with two statements:

- **Null hypothesis (H0)** = "nothing is happening" (no difference / no relationship).
- **Alternative hypothesis (H1)** = "something is happening".

Excel gives a **p-value**. Compare it with 0.05 (the "5% significance level"):

| Excel shows | Decision | Meaning |
|-------------|----------|---------|
| **p < 0.05** | **Reject H0** | The effect is real / statistically significant |
| **p > 0.05** | **Fail to reject H0** | Not enough evidence; treat as no effect |

Same decision, second way (ANOVA): **F > F crit → reject H0**; F < F crit → fail to reject. Both ways always agree.

Reading tiny numbers: `7.55E-08` means 0.0000000755 — basically 0, so it is < 0.05 → reject H0.

Never write "accept H0". Write "fail to reject H0".

## Which technique? (classic MCQ)

| Situation | Technique |
|-----------|-----------|
| Blanks / impossible values in data | Missing value treatment, IQR outlier check |
| Strength + direction of relation between two numeric variables | Correlation |
| Compare means of 3+ groups, one factor | One-way ANOVA (Single Factor) |
| Two factors, repeated observations per combination | Two-way ANOVA with replication |
| Two factors, one observation per combination | Two-way ANOVA without replication |
| Predict a numeric Y from one X | Simple linear regression |
| Predict a numeric Y from several X's | Multiple linear regression |
