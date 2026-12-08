# 2. Correlation

File: `2. DA_Correlation (1).xlsx`
Sheets: `CLASS WORK_1` (30 retail stores, solved), `CLASS WORK_2` (90 hotels, matrix only), `ASSIGNMENT` (90 manufacturing batches, solved), `Notes` ("Use Data Analysis tool; if not available go to options and add Analysis ToolPak").

## What is this?

Correlation answers: **when one variable goes up, does the other go up, go down, or do nothing?**

The answer is one number, **r** (correlation coefficient), always between **−1 and +1**.

- **Sign = direction.** Positive: both rise together. Negative: one rises, the other falls.
- **Size = strength.** Close to 1 (or −1) is strong; close to 0 is no relationship.

## Strength scale your class used (use exactly this)

| \|r\| (ignore the sign) | Label |
|-----------|-------|
| 0.00 – 0.10 | No relationship |
| 0.10 – 0.40 | Weak |
| 0.40 – 0.60 | Moderate |
| above 0.60 | Strong |

Then add "positive" or "negative" from the sign. Example: r = −0.25 → **weak negative**. r = 0.85 → **strong positive**.

## How to do it in Excel

1. **Data → Data Analysis → Correlation → OK**
2. **Input Range**: select all numeric columns **with headers** (Class work 1: `B1:H31`). Do not include the ID column.
3. Grouped By: **Columns**. Tick **Labels in first row**.
4. Output Range: click an empty cell (e.g. `J2`) → OK.

One pair only: `=CORREL(B2:B31,H2:H31)`

## How to read the output (the matrix)

- It is a triangle. Find the row of one variable and the column of the other; the cell where they meet is r.
- The diagonal is always **1** (a variable with itself).
- Upper half is blank because it would repeat the lower half.

## Answer template (one line per pair)

> **[Strength] [direction]** (r = ___). [Units] with higher **[variable 1]** tend to have higher/lower **[variable 2]**.

For "no relationship": "[Variable 1] has no linear relationship with [variable 2]."

Use "tend to" — never "causes".

## Class work 1 — retail stores (solved in class)

Key pairs with Sales revenue:

| Variable | r with Sales revenue | Strength | Meaning |
|----------|---------------------:|----------|---------|
| Customer footfall | 0.887 | Strong positive | More visitors → higher revenue (strongest driver) |
| Advertising expenditure | 0.706 | Strong positive | More ad spend → higher revenue |
| Average basket value | 0.444 | Moderate positive | Bigger baskets → higher revenue |
| Sales employees | 0.241 | Weak positive | Little link |
| Customer satisfaction | −0.040 | No relationship | — |
| Discount (%) | −0.319 | Weak negative | Higher discount stores earn slightly less |

Also: Advertising vs Footfall = **0.853 strong positive** (ads bring people in).

## Class work 2 — hotels (matrix given, interpretation is for you)

With Monthly revenue:

| Variable | r | Strength |
|----------|--:|----------|
| Room occupancy % | 0.739 | Strong positive |
| Website visits | 0.647 | Strong positive |
| Marketing expenditure | 0.517 | Moderate positive |
| Average room rate | 0.457 | Moderate positive |
| Staff per 100 rooms | 0.246 | Weak positive |
| Guest satisfaction | −0.013 | No relationship |
| Cancellation rate % | −0.362 | Weak negative |

Other strong pairs: Marketing vs Website visits **0.843**; Website visits vs Occupancy **0.791**; Marketing vs Occupancy **0.628**. Occupancy vs Cancellation **−0.502** (moderate negative).

Managerial line: revenue is driven mostly by occupancy and web traffic; marketing spend raises web visits; reducing cancellations helps occupancy; satisfaction score shows no linear link with revenue in this data.

## Assignment — manufacturing batches (solved)

With Batch revenue:

| Variable | r | Strength |
|----------|--:|----------|
| Units produced | 0.689 | Strong positive |
| Machine hours | 0.639 | Strong positive |
| Raw material cost | 0.483 | Moderate positive |
| On-time delivery % | 0.434 | Moderate positive |
| Inspection hours | −0.215 | Weak negative |
| Defect rate % | −0.387 | Weak negative |
| Downtime hours | −0.464 | Moderate negative |

Other notable pairs: Machine hours vs Units produced **0.867** (strong +); Defect rate vs Downtime **0.726** (strong +); Defect rate vs On-time delivery **−0.848** (strong −); Downtime vs On-time delivery **−0.798** (strong −).

Managerial line: more machine hours and output raise revenue; defects and downtime go together and both badly hurt on-time delivery and revenue → invest in maintenance and quality control.

## Wrong labels in the class sheets (do not copy)

| Where | Sheet says | Correct |
|-------|-----------|---------|
| CW1: Discount vs Sales employees, r = −0.076 | Strong Negative | **No relationship** |
| CW1: Basket value vs Satisfaction, r = 0.052 | Weak Positive | No relationship (below 0.10) |
| Assignment: Defect rate vs On-time delivery, r = −0.848 | Weak Negative | **Strong negative** |
| Assignment: Downtime vs On-time delivery, r = −0.798 | Weak Negative | **Strong negative** |
| Assignment: Downtime vs Batch revenue, r = −0.464 | Weak Negative | Moderate negative |
| Assignment: Inspection hours vs On-time delivery, r = −0.444 | Weak negative | Moderate negative |

## MCQ facts

- r ranges from −1 to +1. r = +1 perfect positive, −1 perfect negative, 0 no linear relationship.
- **Correlation does not imply causation.**
- Correlation measures only **linear** relationships.
- r has no units; r(X,Y) = r(Y,X) — the matrix is symmetric.
- Diagonal of a correlation matrix = 1.
- r² (in regression) = "R Square" = share of variation explained.
- Correlation needs **numeric** variables; a scatter plot is the matching chart.
- Excel functions: `CORREL` or `PEARSON`.
- Difference from regression: correlation gives strength/direction only; regression gives an equation to predict.
