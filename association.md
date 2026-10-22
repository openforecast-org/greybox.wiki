<!--
---
title: Association — Measures of Association
slug: association
summary: Association matrices for mixed numeric and categorical variables, partial and multiple correlations, Cramer's V, and coefficients of determination: association, pcor, mcor, cramer, determination, determ.
status: stable
applies_to: [r, python]
related: [Home, ALM, stepwise]
---
-->

# Association — Measures of Association

These functions measure how strongly variables are related, and help to spot multicollinearity before building a regression with [[ALM]] or [[stepwise]].

## Function signatures

### R

```r
association(x, y=NULL, use=c("na.or.complete","complete.obs","everything","all.obs"),
            method=c("auto","pearson","spearman","kendall","cramer"))
assoc <- association
pcor(x, y=NULL, use=c("na.or.complete","complete.obs","everything","all.obs"),
     method=c("pearson","spearman","kendall"))
mcor(x, y, use=c("na.or.complete","complete.obs","everything","all.obs"))
cramer(x, y, use=c("na.or.complete","complete.obs","everything","all.obs"),
       unbiased=TRUE)
determination(xreg, bruteforce=TRUE, ...)
determ(object, ...)
```

### Python

```python
def association(x, y=None, use="na.or.complete", method: str = "auto") -> dict: ...
assoc = association
def pcor(x, y=None, use="na.or.complete",
         method: Literal["pearson", "spearman", "kendall"] = "pearson") -> dict: ...
def mcor(x, y=None, use="na.or.complete") -> McorResult: ...
def cramer(x, y, use="na.or.complete", unbiased: bool = True) -> CramerResult: ...
def determination(xreg, bruteforce: bool = True) -> np.ndarray: ...
def determ(model) -> np.ndarray: ...
```

`use` takes `"na.or.complete"`, `"complete.obs"`, `"everything"` or `"all.obs"` in both languages, as in R's `cor()`. All the functions are importable from `greybox`.

## association / assoc

A matrix of measures of association between all pairs of variables (`x`, with `y` appended if given). With `method="auto"`, the measure depends on the types of the two variables:

| Pair | Measure |
|---|---|
| numeric – numeric | Pearson correlation |
| numeric – categorical | multiple correlation (`mcor`) |
| categorical – categorical | Cramer's V (`cramer`) |

A variable is categorical if it is a factor (R) or non-numeric (Python), or if it has 10 or fewer distinct values. Other values of `method` use that measure for all pairs.

Returns a list of class `"association"` (R) or a dict (Python) with `value`, `p.value` and `type` (the measure used for each pair). R has a `print()` method for it.

## pcor — partial correlations

The correlation of each pair of variables after removing the linear effect of all the others, computed from regressions. Returns `value`, `p.value` and `method` (a list in R, a dict in Python).

## mcor — multiple correlation

The square root of the R² of the regression of `y` on `x`. Returns an object of class `"mcor"` (R) / `McorResult` (Python) with `value`, `statistic` (F), `df`, `df.residual` / `df_residual` and `p.value` / `p_value`, printed as a summary.

## cramer — Cramer's V

Cramer's V of two categorical variables, bias-corrected when `unbiased=TRUE`. Returns an object of class `"cramer"` (R) / `CramerResult` (Python) with `value`, `statistic` (χ²), `p.value` / `p_value` and `df`.

## determination / determ — coefficients of determination

The R² of the regression of each variable on all the others. A value above 0.9 (VIF = 1 / (1 − R²) above 10) signals serious multicollinearity.

| `bruteforce` | Regression of each variable |
|---|---|
| `TRUE` (default) | On all the other variables; [[stepwise]] instead, with a warning, when there are no more observations than variables. |
| `FALSE` | [[stepwise]] selection among the other variables. |

R passes `...` to `stepwise()`. `determ()` takes a fitted model and computes the coefficients for its regressors: R has methods for `lm` and `alm` and passes other objects to `determination()`; Python takes an `ALM`.

## Examples

Both languages use `mtcars`.

### R

```r
library(greybox)

a <- association(mtcars[, c("mpg","wt","hp","cyl","am")])
round(a$value, 4)
#         mpg      wt      hp    cyl     am
# mpg  1.0000 -0.8677 -0.7762 0.8558 0.5998
# wt  -0.8677  1.0000  0.6587 0.7826 0.6925
# hp  -0.7762  0.6587  1.0000 0.8449 0.2432
# cyl  0.8558  0.7826  0.8449 1.0000 0.4643
# am   0.5998  0.6925  0.2432 0.4643 1.0000
a$type["mpg", ]
#       mpg        wt        hp       cyl        am
#    "none" "pearson" "pearson"    "mcor"    "mcor"

round(pcor(mtcars[, c("mpg","wt","hp","qsec")])$value["mpg", ], 4)
#     mpg      wt      hp    qsec
#  1.0000 -0.7866  0.3358  0.9630

mcor(mtcars[, c("wt","hp")], mtcars$mpg)
# Multiple correlations value: 0.9093
# F-statistics = 69.2112, df: 2, df resid: 29, p-value: 0

cramer(mtcars$cyl, mtcars$am)
# Cramer's V: 0.4643
# Chi^2 statistics = 8.7407, df: 2, p-value: 0.0126

R2 <- determination(mtcars[, c("wt","hp","disp","qsec")])
round(R2, 4)
#     wt     hp   disp   qsec
# 0.8554 0.8065 0.8748 0.6808
round(1 / (1 - R2), 4)     # VIF
#     wt     hp   disp   qsec
# 6.9169 5.1668 7.9854 3.1331

determ(alm(mpg ~ wt + hp + disp + qsec, mtcars))   # the same as R2
```

### Python

```python
import numpy as np
from greybox import association, pcor, mcor, cramer, determination, determ, ALM, formula, mtcars

a = association(mtcars[["mpg", "wt", "hp", "cyl", "am"]])
np.round(a["value"], 4)    # the same matrix as R, without names
a["type"][0]
# array(['none', 'pearson', 'pearson', 'mcor', 'mcor'], dtype=object)

np.round(pcor(mtcars[["mpg", "wt", "hp", "qsec"]])["value"][0], 4)
# array([ 1.    , -0.7866,  0.3358,  0.963 ])

result = mcor(mtcars[["wt", "hp"]], mtcars["mpg"])
print(result)
# Multiple correlations value: 0.9093
# F-statistics = 69.2112, df: 2, df resid: 29, p-value: 0.0
result.value               # 0.9093 (rounded)

print(cramer(mtcars["cyl"], mtcars["am"]))
# Cramer's V: 0.4643
# Chi^2 statistics = 8.7407, df: 2, p-value: 0.0126

R2 = determination(mtcars[["wt", "hp", "disp", "qsec"]])
np.round(R2, 4)            # array([0.8554, 0.8065, 0.8748, 0.6808])
1 / (1 - R2)               # VIF

y, X = formula("mpg ~ wt + hp + disp + qsec", mtcars)
determ(ALM().fit(X, y))    # the same as R2
```

## R vs Python differences

| Feature | R | Python |
|---|---|---|
| Matrices of `association()` and `pcor()` | named by the variables | unnamed arrays, in the order of the columns |
| `determ()` | methods for `lm`, `alm` and others | an `ALM` |
| `...` of `determination()` | passed to `stepwise()` | — |

## References

- Svetunkov, I. (2023). *Statistics for Business Analytics*. https://openforecast.org/sba/
