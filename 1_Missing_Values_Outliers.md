# 1. Missing Values and Outliers

File: `1. DA _missing value_outliers.xlsx`
Sheets: `CLASS WORK P-1` (raw data + blank counts), `East`, `North` (data filtered by zone), `E-New Values`, `N-New Values` (the fixing work), `ASSIGNMENT` (do it yourself), `Notes`.

## What is this?

Real data is dirty. Before any analysis you must clean it. Two problems:

- **Missing value** = an empty cell (customer age not recorded).
- **Outlier** = a value far away from the rest, usually a typing mistake or a freak case (delivery time 500 minutes when the rest are ~30).

The data: 60 food-delivery orders with Customer age, Order value, Delivery time, Rating (1–5), Payment method, Delivery zone.

## The whole method in 4 steps

1. **Count the blanks** in every column.
2. **Find outliers** with the IQR rule.
3. **Decide what to fill with**: mean, median or mode.
4. **Fill** blanks/outliers using a formula in a new column.

## Step 1 — Count blanks

```
=COUNTBLANK(B2)            → 1 if that one cell is empty, else 0
=COUNTBLANK($B$2:$B$61)    → how many blanks in the whole column
```

Class result for `CLASS WORK P-1`:

| Column | Blanks | Which orders |
|--------|-------:|--------------|
| Customer age | 4 | 1011, 1030, 1044, 1055 |
| Order value | 4 | 1013, 1025, 1047, 1055 |
| Delivery time | 3 | 1003, 1012, 1038 |
| Rating | 1 | 1008 |
| Payment method | 0 | — |
| Delivery zone | 0 | — |

## Step 2 — Find outliers (IQR rule) — MEMORISE

| Term | Meaning | Excel |
|------|---------|-------|
| Q1 | value below which 25% of data lies | `=QUARTILE.INC(range,1)` |
| Q3 | value below which 75% of data lies | `=QUARTILE.INC(range,3)` |
| IQR (Inter Quartile Range) | Q3 − Q1 (the middle 50%) | `=Q3cell-Q1cell` |
| Lower boundary | Q1 − 1.5 × IQR | `=Q1-(1.5*IQR)` |
| Upper boundary | Q3 + 1.5 × IQR | `=Q3+(1.5*IQR)` |

**Anything below the lower boundary or above the upper boundary is an outlier.**

Label each row:

```
=IF(C3="","Missing Value",IF(OR(C3<$L$3,C3>$M$3),"Outlier","Within Range"))
```

Read it: if blank → "Missing Value"; else if smaller than lower OR bigger than upper → "Outlier"; else "Within Range".

`QUARTILE.INC` vs `QUARTILE.EXC` (from your Notes sheet): **Inclusive includes 0 and 100** (the min and max are counted in the percentile range), **Exclusive excludes 0 and 100**. Class used INC.

## Step 3 — Mean, median or mode? (from your Notes sheet — sure MCQ)

| Fill with | When |
|-----------|------|
| **Mean** (`=AVERAGE`) | numeric column with **few / no outliers** |
| **Median** (`=MEDIAN`) | numeric column with **more outliers** (median is not pulled by extreme values) |
| **Mode** (`=MODE.SNGL`, or the most frequent text) | **categorical** column (Payment method, Zone) |

Why: one order of ₹25,000 drags the mean up to 1145 while the median stays 630. Median is "robust".

## Step 4 — Fill

Fill blanks with the mean (class did this for East zone order value):

```
=IF(C5="",AVERAGE(East!$C$2:$C$16),C5)
```

Replace outliers with the median (class did this for North zone customer age):

```
=IFS(N3="Within Range",B3,N3="Outlier",MEDIAN(North!$B$2:$B$15))
```

## What the class actually did (zone by zone)

Teacher's approach: do not treat all 60 rows as one. **Filter by Delivery zone**, copy that zone to its own sheet (`East`, `North`), and compute quartiles only for that zone, because zones behave differently.

How to filter: click any header → **Data → Filter** → dropdown on Delivery zone → tick only East → copy visible rows to a new sheet.

**East zone, Order value** (sheet `E-New Values`):

| Q1 | Q3 | IQR | Lower | Upper |
|---:|---:|----:|------:|------:|
| 490 | 700 | 210 | 490 − 315 = **175** | 700 + 315 = **1015** |

No East value is outside 175–1015 → no outliers → note in the sheet says **"Mean can be used"**. The two blank East orders (1047, 1055) were filled with the East mean **604.62**.

**North zone, Customer age** (sheet `N-New Values`):

| Q1 | Q3 | IQR | Lower | Upper |
|---:|---:|----:|------:|------:|
| 24 | 39.75 | 15.75 | 24 − 23.625 = **0.375** | 39.75 + 23.625 = **63.375** |

Order 1013 has age **−4** → below 0.375 → Outlier → replaced by the North median.

## Whole-data answers (if the exam asks without splitting by zone)

`CLASS WORK P-1`, all 60 rows:

| Column | Q1 | Q3 | IQR | Lower | Upper | Outliers |
|--------|---:|---:|----:|------:|------:|----------|
| Age | 28 | 36.25 | 8.25 | 15.625 | 48.625 | 1013 (−4) |
| Order value | 497.5 | 855 | 357.5 | −38.75 | 1391.25 | 1014 (1800), 1021 (25000), 1040 (1600), 1057 (1400) |
| Delivery time | 29 | 41 | 12 | 11 | 59 | 1006 (500), 1026 (−10), 1028 (360), 1037 (230), 1050 (280), 1057 (350) |
| Rating | 4 | 5 | 1 | 2.5 | 6.5 | 1006 (2), 1032 (7) |

Delivery time has many outliers → fill with **median (34)**, not mean (60.9).

Also dirty in this sheet (worth mentioning in an answer): Payment method has `UPI1` and `upi ` (typos of UPI); age −4, delivery time −10 and rating 7 are **impossible** values, not just extreme ones.

## ASSIGNMENT sheet — answers (all 60 rows, QUARTILE.INC)

| Column | Blanks | Q1 | Q3 | IQR | Lower | Upper | Outliers | Fill with |
|--------|-------:|---:|---:|----:|------:|------:|----------|-----------|
| Customer Age | 1 (2006) | 24.5 | 52 | 27.5 | −16.75 | 93.25 | 2030 (age 142) | median 31 |
| Order Value | 2 (2003, 2033) | 2033.5 | 4283.75 | 2250.25 | −1341.875 | 7659.125 | 2012 (28000), 2045 (32000) | median 3215.5 |
| Delivery Time | 1 (2054) | 37.5 | 81 | 43.5 | −27.75 | 146.25 | 2008 (240), 2036 (310) | median 63 |
| Customer Rating | 1 (2027) | 3 | 5 | 2 | 0 | 8 | none | mean 4.07 or median 4 |
| Payment Method | 0 | — | — | — | — | — | typos `UPI1`, `upi `, `Card ` (trailing space) | mode = **UPI** (19 after fixing typos) |
| Delivery Zone | 1 | — | — | — | — | — | — | mode = **West** (18) |

If your teacher wants it zone-wise, repeat the same steps after filtering each zone; the numbers will differ.

## Mistakes inside the class sheet (do not copy them)

- In `E-New Values` columns V–AK the formula is `=QUARTILE.INC(C3:$C$62,1)`. The first `C3` is not locked, so the range shrinks as it is dragged down and every row gets a different Q1. Correct: `=QUARTILE.INC($C$3:$C$62,1)`. **Always lock the range with `$`** (press F4).
- Cell AO3 checks `J3` instead of the rating cell `E3`, so it wrongly prints "Missing Value".

## MCQ facts

- IQR = Q3 − Q1. Fence multiplier = 1.5.
- Outlier if value < Q1 − 1.5·IQR or > Q3 + 1.5·IQR.
- Mean → few outliers. Median → many outliers. Mode → categorical.
- `COUNTBLANK` counts empty cells. `QUARTILE.INC(range,1)` = Q1, `(range,2)` = median, `(range,3)` = Q3.
- `$B$2` = absolute reference (does not move when dragged).
- A box plot shows Q1, median, Q3 and the outliers.
