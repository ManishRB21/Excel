# 5. Regression (Simple and Multiple)

File: `5.DA_ REGRESSION.xlsx`
Sheets: `Simple Linear Regression` (solved), `Multiple Linear Regression` (solved), `Assignment 1` (hotel, simple), `Assignment 2` (retail, multiple).

## What is this?

Regression builds an **equation** that predicts one number from others.

- **Dependent variable (Y)** = what you want to predict (Sales revenue).
- **Independent variable(s) (X)** = what you predict it from (Advertising spend).

| Type | Number of X's | Equation |
|------|---------------|----------|
| **Simple** linear regression | one | Y = a + bX |
| **Multiple** linear regression | two or more | Y = a + b1X1 + b2X2 + b3X3 + … |

- **a = Intercept**: predicted Y when all X's are 0.
- **b = coefficient / slope**: change in Y when that X goes up by 1 unit (in multiple regression add **"keeping other variables constant"**).

"Why is simple regression appropriate?" → one numeric dependent variable and **one** numeric independent variable, and we want to predict / measure a linear relationship.
"Why multiple?" → the dependent variable is influenced by **more than one** independent variable.

## How to do it in Excel

1. **Data → Data Analysis → Regression → OK**
2. **Input Y Range**: the dependent column with header (simple: `C7:C37`).
3. **Input X Range**: the independent column(s) with header (simple: `B7:B37`; multiple: `B14:E44`). X columns must sit next to each other.
4. Tick **Labels**. Output Range → empty cell → OK.

Quick functions: `=SLOPE(Y,X)`, `=INTERCEPT(Y,X)`, `=RSQ(Y,X)`.

## How to read the SUMMARY OUTPUT — three blocks

**Block 1: Regression Statistics**

| Line | Meaning | How to say it |
|------|---------|---------------|
| **Multiple R** | strength of relationship between actual and predicted Y (0 to 1) | "very strong positive relationship" if near 1 |
| **R Square** | share of variation in Y explained by the model | "__% of the variation in Y is explained by X" |
| **Adjusted R Square** | R² corrected for the number of X's (use it for multiple regression) | "after adjusting for the number of independent variables, __% is explained" |
| **Standard Error** | average distance of actual values from predicted values (smaller = better) | "predictions deviate by about __ on average" |
| Observations | number of rows (n) | |

**Block 2: ANOVA** — is the model as a whole useful?

- H0: the independent variable(s) have **no** significant linear relationship with Y. H1: they do.
- Look at **Significance F** (this is the p-value of the whole model). **< 0.05 → reject H0 → model is significant.**
- df: Regression = number of X's (k); Residual = n − k − 1; Total = n − 1.

**Block 3: Coefficients** — the equation and each variable's test

- Column **Coefficients** → gives a (Intercept row) and b (each X row) → write the equation.
- Column **P-value** for each X → **< 0.05 → that variable is significant**; > 0.05 → not significant.
- Sign of the coefficient: + → positive relationship; − → negative relationship.

## Class example 1 — Simple (Advertising → Sales revenue, 30 months)

| Statistic | Value |
|-----------|------:|
| Multiple R | 0.9989 |
| R Square | 0.9978 |
| Adjusted R Square | 0.9977 |
| Standard Error | 1.0867 |
| F | 12856.09 |
| Significance F | 7.84E-39 |
| Intercept | 13.6445 (p = 8.9E-23) |
| Advertising (X) | 4.8098 (p = 7.84E-39) |

**Equation: Sales revenue = 13.64 + 4.81 × Advertising expenditure**

Model answers (class wording, corrected):
- Multiple R = 0.99, indicating a very strong positive relationship between actual and predicted sales revenue.
- R Square = 0.9978, therefore 99.78% of the variation in sales revenue is explained by advertising expenditure.
- Adjusted R Square = 0.9977: about 99.77% is explained after adjusting for the number of independent variables.
- ANOVA: F = 12856.09, Significance F ≈ 0 < 0.05, so we reject H0 (that advertising has no significant linear relationship with sales). The model is significant.
- Intercept 13.64: when advertising expenditure is 0, predicted sales revenue is ₹13.64 lakh.
- Coefficient 4.81: for every ₹1 lakh increase in advertising, predicted sales revenue increases by ₹4.81 lakh.
- P-value of advertising < 0.05 → advertising has a significant positive relationship with sales revenue.
- Recommendation: the company can consider increasing advertising spend, but should also weigh advertising cost, profit margin, market conditions and the actual return on advertising before deciding.

Prediction question: advertising = ₹10 lakh → Sales = 13.64 + 4.81 × 10 = **₹61.74 lakh**.

## Class example 2 — Multiple (4 X's → Sales revenue)

Multiple R 0.9977 | R² 0.9953 | Adj R² 0.9946 | Std Error 1.666 | F 1336.2 | Significance F 9.5E-29

| Variable | Coefficient | P-value | Decision | Conclusion |
|----------|------------:|--------:|----------|-----------|
| Intercept | 17.77 | 0.088 | — | — |
| Advertising (₹ lakh) | 4.03 | 0.010 | Reject H0 | Significant positive |
| Discount (%) | 0.649 | 0.000001 | Reject H0 | Significant positive |
| Customer footfall | 0.057 | 0.110 | **Fail to reject H0** | **Not significant** |
| Sales employees | −3.894 | 0.004 | Reject H0 | Significant negative |

**Equation: Sales = 17.77 + 4.03(Advertising) + 0.649(Discount) + 0.057(Footfall) − 3.894(Employees)**

- R² = 0.995: about 99.53% of the variation in sales revenue is explained by all four variables together. Adjusted R² = 99.45%.
- Overall model: Significance F < 0.05 → reject H0 → the four variables together have a significant relationship with sales revenue.
- Intercept: when all four variables are 0, predicted sales revenue is ₹17.77 lakh.
- Advertising: every extra ₹1 lakh raises predicted sales by ₹4.03 lakh, keeping other variables constant.
- Discount: every 1% more discount raises predicted sales by ₹0.65 lakh, keeping others constant.
- Footfall: every extra customer raises predicted sales by ₹0.057 lakh, keeping others constant (but not statistically significant).
- Sales employees: every extra employee lowers predicted sales by ₹3.89 lakh, keeping others constant.
- Individually significant at 5%: **Advertising, Discount, Sales employees**. Not significant: Customer footfall.
- Recommendation (class): increase advertising gradually; offer discounts strategically while protecting margins; investigate why footfall is not converting into sales; review productivity of sales staff, since more employees is associated with lower revenue.

## Assignment 1 — Hotel (Room tariff → Room bookings) — answers

1. Dependent (Y): Room bookings. Independent (X): Average room tariff (₹ thousand).
2. Excel: Y Range `C8:C38`, X Range `B8:B38`, Labels ticked.

| Statistic | Value |
|-----------|------:|
| Multiple R | 0.9994 |
| R Square | 0.9987 |
| Adjusted R Square | 0.9987 |
| Standard Error | 1.25 |
| Observations | 30 |

| ANOVA | df | SS | MS | F | Significance F |
|-------|---:|---:|---:|--:|---------------:|
| Regression | 1 | 34190.12 | 34190.12 | 21881.12 | 4.64E-42 |
| Residual | 28 | 43.75 | 1.5625 | | |
| Total | 29 | 34233.87 | | | |

| | Coefficient | Std Error | t Stat | P-value |
|--|-----------:|----------:|-------:|--------:|
| Intercept | 230.05 | 0.727 | 316.40 | 2.7E-51 |
| Room tariff | **−23.26** | 0.157 | −147.92 | 4.64E-42 |

3. Multiple R 0.9994 → very strong relationship between actual and predicted bookings. R² 0.9987 → 99.87% of the variation in bookings is explained by tariff. Adjusted R² 99.87%. Standard error 1.25 → predictions are off by only about 1.25 bookings on average.
4. Significance F ≈ 0 < 0.05 → reject H0 → the model is statistically significant.
5. **Room bookings = 230.05 − 23.26 × Tariff.** Intercept: at a tariff of 0, predicted bookings are about 230 (theoretical only). Slope: every ₹1,000 increase in tariff reduces bookings by about 23.26 rooms.
6. Yes. P-value of tariff (4.64E-42) < 0.05 → tariff has a significant **negative** relationship with bookings.
7. Management: raising tariff costs bookings, so price carefully; use discounts / off-season offers to lift occupancy; aim for the tariff that maximises total revenue (tariff × bookings), not just bookings; consider competitor prices, seasonality and service quality too.

Multiple R is always shown as positive; the direction comes from the **sign of the coefficient** (the actual correlation here is −0.9994).

## Assignment 2 — Retail (4 X's → Sales revenue) — answers

1. Dependent (Y): Sales revenue (₹ lakh). Independent: Advertising, Discount %, Customer footfall (hundreds), Sales employees.
2. Excel: Y Range `F9:F39`, X Range `B9:E39`, Labels ticked.

| Statistic | Value |
|-----------|------:|
| Multiple R | 0.9987 |
| R Square | 0.9974 |
| Adjusted R Square | 0.9970 |
| Standard Error | 3.655 |
| Observations | 30 |

| ANOVA | df | SS | MS | F | Significance F |
|-------|---:|---:|---:|--:|---------------:|
| Regression | 4 | 130116.93 | 32529.23 | 2434.54 | 5.4E-32 |
| Residual | 25 | 334.04 | 13.36 | | |
| Total | 29 | 130450.97 | | | |

| Variable | Coefficient | Std Error | t Stat | P-value | Significant at 5%? | Direction |
|----------|-----------:|----------:|-------:|--------:|--------------------|-----------|
| Intercept | 48.18 | 12.18 | 3.95 | 0.00056 | — | — |
| Advertising | 21.18 | 5.41 | 3.91 | 0.00062 | **Yes** | Positive |
| Discount (%) | 4.29 | 0.96 | 4.47 | 0.00015 | **Yes** | Positive |
| Customer footfall | −9.57 | 2.31 | −4.14 | 0.00035 | **Yes** | Negative |
| Sales employees | 0.145 | 3.04 | 0.05 | 0.962 | **No** | Positive (not significant) |

3. Multiple R 0.9987 → very strong relationship. R² → 99.74% of variation in sales revenue explained by the four variables. Adjusted R² 99.70%. Standard error ≈ ₹3.66 lakh average prediction error.
4. Significance F ≈ 0 < 0.05 → reject H0 → the model is significant overall.
5. **Sales = 48.18 + 21.18(Advertising) + 4.29(Discount) − 9.57(Footfall) + 0.145(Employees)**
6. Keeping other variables constant: +₹1 lakh advertising → sales up ₹21.18 lakh; +1% discount → up ₹4.29 lakh; +100 customers footfall → down ₹9.57 lakh; +1 employee → up ₹0.145 lakh.
7. Significant: Advertising, Discount, Customer footfall. Not significant: Sales employees (p = 0.962).
8. Positive: Advertising, Discount, Sales employees. Negative: Customer footfall.
9. Management: keep investing in advertising and well-planned discounts (strongest positive effects, watching margins); investigate why extra footfall is not converting into revenue (improve conversion, store experience); adding sales staff shows no significant effect, so focus on staff productivity rather than headcount.

Bonus point if asked why footfall is negative: the four X's are almost perfectly correlated with each other (0.996–0.999) — this is **multicollinearity**, which makes individual coefficients and signs unreliable even though the overall model fits well.

## Slips in the class sheet (do not copy)

- "r square = 0.0978 … 97.8%" → correct is **0.9978 → 99.78%**.
- "F-statistic = 12.856" → correct is **12856.09** (the dot was a thousands separator).
- In the multiple-regression decision table, Customer footfall (p = 0.1098, "Fail to reject Null") has conclusion "Significant negative relationship". Correct: **not significant** (and its coefficient is positive).
- "sales revenue decreases by −3.894" → write "decreases by 3.894" (no double negative).

## MCQ facts

- Equation: Y = a + bX. a = intercept, b = slope / regression coefficient.
- R² lies between 0 and 1; R² = (Multiple R)². In simple regression Multiple R = |r| (the correlation).
- Adjusted R² ≤ R²; use it to compare models with different numbers of X's.
- **Significance F** tests the whole model; **P-value of each coefficient** tests that one variable.
- Residual = actual − predicted. Standard Error = typical size of the residuals.
- Residual df = n − k − 1.
- Positive coefficient → direct relationship; negative → inverse.
- "Keeping other variables constant" (ceteris paribus) is required for multiple regression.
- Correlation shows association; regression gives a predictive equation. Neither proves causation.
- Multicollinearity = independent variables highly correlated with each other.
