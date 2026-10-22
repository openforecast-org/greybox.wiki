<!--
---
title: stepwise — Forward Stepwise Variable Selection
slug: stepwise
summary: Forward selection of regressors by partial correlations and an information criterion, returning the selected ALM: stepwise (R and Python).
status: stable
applies_to: [r, python]
related: [Home, ALM, CALM]
---
-->

# stepwise — Forward Stepwise Variable Selection

`stepwise()` selects the regressors of an [[ALM]] forward: at each step it adds the variable most correlated with the residuals of the current model, and stops when the information criterion stops improving. It is a simpler and faster alternative to `step()` from R's `stats`.

## Function signatures

### R

```r
stepwise(data, ic=c("AICc","AIC","BIC","BICc"), silent=TRUE, df=NULL,
         formula=NULL, subset=NULL,
         method=c("pearson","kendall","spearman"),
         distribution=c("dnorm","dlaplace","ds","dgnorm","dlogis","dt","dalaplace",
                        "dlnorm","dllaplace","dls","dlgnorm","dbcnorm",
                        "dinvgauss","dgamma","dexp",
                        "dfnorm","drectnorm",
                        "dpois","dnbinom",
                        "dbeta","dlogitnorm",
                        "plogis","pnorm"),
         occurrence=c("none","plogis","pnorm"), ...)
```

### Python

```python
def stepwise(
    data: dict | DataFrame,
    ic: Literal["AICc", "AIC", "BIC", "BICc"] = "AICc",
    silent: bool = True,
    df: int | None = None,
    formula: str | None = None,
    subset: Any | None = None,
    method: Literal["pearson", "kendall", "spearman"] = "pearson",
    distribution: str = "dnorm",
    occurrence: Literal["none", "plogis", "pnorm"] | ALM = "none",
    **kwargs,
) -> ALM: ...
```

## Algorithm

1. Fit the intercept-only model and compute its IC.
2. Compute the correlations (`method`) between the residuals of the current model and the candidate variables.
3. Add the variable with the highest absolute correlation and refit.
4. If the IC decreased, go to 2. Otherwise stop and return the previous model.

Variables are never removed once added.

## Parameters

| Parameter | R | Python | Default | Description |
|---|---|---|---|---|
| Data | `data` | `data` | — | Response in the first column, candidates in the rest. |
| Information criterion | `ic` | `ic` | `"AICc"` | `"AICc"`, `"AIC"`, `"BIC"`, `"BICc"`. |
| Silent | `silent` | `silent` | `TRUE` / `True` | `FALSE` prints each step with its correlations. |
| Degrees of freedom | `df` | `df` | `NULL` / `None` | Degrees of freedom to add, for selection on residuals of another model. |
| Formula | `formula` | `formula` | `NULL` / `None` | Select from the variables of the formula, after their transformations. |
| Subset | `subset` | `subset` | `NULL` / `None` | Observations to use. |
| Correlation | `method` | `method` | `"pearson"` | `"pearson"`, `"kendall"`, `"spearman"`. |
| Distribution | `distribution` | `distribution` | `"dnorm"` | Passed to `alm()` / `ALM`. R accepts the 23 in the signature; Python also accepts `dbinom`, `dgeom` and `dchisq`. |
| Occurrence | `occurrence` | `occurrence` | `"none"` | `"none"`, `"plogis"`, `"pnorm"`, or a fitted occurrence model (`alm` / `ALM`). |
| Other | `...` | `**kwargs` | — | Passed to `alm()` / `ALM`. |

## Return value

The selected model: an `alm` object in R, an `ALM` in Python, with all their elements and methods (see [[ALM]]). Both add the IC of each step, including the last, rejected one:

| Element | R | Python | Description |
|---|---|---|---|
| IC path | `ICs` | `ic_values` | Named vector / dict, first entry `Intercept`. |
| Time elapsed | `timeElapsed` | `time_elapsed` | Seconds for the whole selection. |
| Formula | `formula(model)` | `model.formula` | The selected formula (`mpg ~ 1 + wt + ...` in Python). |

## Examples

### Selection and prediction

#### R

```r
library(greybox)
model <- stepwise(mtcars, subset=c(1:30))
summary(model)
# Response variable: mpg
# Distribution used in the estimation: Normal
# Loss function used in estimation: likelihood
# Coefficients:
#             Estimate Std. Error Lower 2.5% Upper 97.5%
# (Intercept)   7.7000     7.2349    -7.2006     22.6005
# wt           -3.6168     0.7491    -5.1597     -2.0739 *
# qsec          1.2692     0.3024     0.6464      1.8921 *
# am            3.8265     1.5479     0.6387      7.0144 *
# ...

predict(model, tail(mtcars, 2), interval="prediction")
#          Mean Lower bound (2.5%) Upper bound (97.5%)
# [1,] 17.14538           11.42559            22.86516
# [2,] 25.07964           19.58198            30.57729
```

#### Python

```python
from greybox import stepwise, formula, mtcars

model = stepwise(mtcars.head(30))
print(model.summary())      # the same estimates as R
model.formula               # 'mpg ~ 1 + wt + qsec + am'

_, X = formula(model.formula, mtcars.tail(2))
model.predict(X, interval="prediction")
#         mean      lower      upper
# 0  17.145377  11.425593  22.865160
# 1  25.079637  19.581983  30.577291
```

### Selection path

#### R

```r
model <- stepwise(mtcars, silent=FALSE)
# Formula: `mpg`~ 1, IC: 209.1693
#
# Step 1. Formula: `mpg`~ 1+`wt`, IC: 166.8866
# Correlations:
#    cyl   disp     hp   drat     wt   qsec     vs     am   gear   carb
# -0.852 -0.848 -0.776  0.681 -0.868  0.419  0.664  0.600  0.480 -0.551
#
# Step 2. Formula: `mpg`~ 1+`wt`+`qsec`, IC: 158.202
# ...
# Step 4. Formula: `mpg`~ 1+`wt`+`qsec`+`am`+`carb`, IC: 157.9231
# ...

model$ICs
# Intercept        wt      qsec        am      carb
#  209.1693  166.8866  158.2020  156.4271  157.9231
```

#### Python

```python
model = stepwise(mtcars, silent=False)
# Formula: mpg ~ 1, IC: 209.1693
#
# Step 1. Formula: mpg ~ 1 + wt, IC: 166.8866
# Correlations:
#   cyl: -0.852
#   disp: -0.848
#   hp: -0.776
#   drat: 0.681
#   wt: -0.868
#   ...
#   carb: -0.551
# ...

model.ic_values
# {'Intercept': 209.16930921944117, 'wt': 166.88657184901905, 'qsec': 158.20197742170848,
#  'am': 156.42706317659346, 'carb': 157.92310496308414}
```

Adding `carb` raises the IC, so the final model is `mpg ~ wt + qsec + am` in both languages. `ic="BIC"` selects the same model here.

### Count response

The data are written by R and read by Python.

#### R

```r
set.seed(41)
count_data <- data.frame(y=rpois(100, 5), x1=rnorm(100), x2=rnorm(100))
write.csv(count_data, "count.csv", row.names=FALSE)
model <- stepwise(count_data, distribution="dpois")
formula(model)
# y ~ x2
```

#### Python

```python
import pandas as pd

count_data = pd.read_csv("count.csv")
model = stepwise(count_data, distribution="dpois")
model.formula
# 'y ~ 1 + x2'
```

### Occurrence part

```r
# R
data <- mtcars[, c("am", "wt", "hp", "qsec")]
stepwise(data, distribution="plogis")     # am ~ wt + qsec
```

```python
# Python
stepwise(mtcars[["am", "wt", "hp", "qsec"]], distribution="plogis").formula   # 'am ~ 1 + wt + qsec'
```

Such a model can be passed as `occurrence` to `stepwise()` or `alm()` / `ALM` for the sizes.

## References

- Svetunkov, I. (2023). *Statistics for Business Analytics*. https://openforecast.org/sba/
