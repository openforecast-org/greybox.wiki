<!--
---
title: Manipulations — Variable Transformation Functions
slug: manipulations
summary: Lags and leads of regressors, non-linear transformations, cross-products, calendar dummies, and the backshift B() with dynamic multipliers().
status: stable
applies_to: [r, python]
related: [Home, ALM, stepwise, diagnostics]
---
-->

# Manipulations — Variable Transformation Functions

These functions prepare explanatory variables for [[ALM]], [[stepwise]] and [[CALM]]: lags and leads, non-linear transformations, cross-products, calendar dummies, and lags inside a formula with `B()`. Outlier dummies are on [[diagnostics]].

## Function signatures

### R

```r
xregExpander(xreg, lags=c(-frequency(xreg):frequency(xreg)),
             silent=TRUE, gaps=c("auto","NAs","zero","naive","extrapolate"))
xregTransformer(xreg, functions=c("log", "exp", "inv", "sqrt", "square"), silent=TRUE)
xregMultiplier(xreg, silent=TRUE)
temporaldummy(object, type=c("month","quarter","week","day","hour","halfhour","minute","second"),
              of=c("year","quarter","month","week","day","hour","minute"), factors=FALSE, h=0, ...)
B(x, k, ...)
multipliers(object, parm, h=10)
```

### Python

```python
def xreg_expander(
    xreg: np.ndarray | pd.DataFrame | pd.Series,
    lags: list[int] | None = None,
    silent: bool = True,
    gaps: Literal["auto", "NAs", "zero", "naive", "extrapolate"] = "auto",
) -> np.ndarray | pd.DataFrame: ...

def xreg_transformer(
    xreg: np.ndarray | pd.DataFrame | pd.Series,
    functions: list[str] | None = None,
    silent: bool = True,
) -> np.ndarray | pd.DataFrame: ...

def xreg_multiplier(
    xreg: np.ndarray | pd.DataFrame, silent: bool = True
) -> np.ndarray | pd.DataFrame: ...

def temporal_dummy(
    x: Any,
    type: str = "month",
    of: str = "year",
    factors: bool = False,
    h: int = 0,
    freq: int | None = None,
) -> np.ndarray | pd.DataFrame | pd.Series | pd.Categorical | None: ...

def B(
    x: np.ndarray,
    k: int,
    gaps: Literal["auto", "NAs", "zero", "naive", "extrapolate"] = "auto",
) -> np.ndarray: ...

def multipliers(model, parm: str, h: int = 10) -> dict: ...
```

All are importable from `greybox`. In Python, a DataFrame input gives a DataFrame with R's column names, an array gives an array.

The examples use one data set, written by R and read by Python:

```r
# R
library(greybox)
set.seed(3)
x <- cbind(x1=rnorm(100, 10, 2), x2=rnorm(100, 5, 1))
write.csv(x, "xr.csv", row.names=FALSE)
```

```python
# Python
import numpy as np
import pandas as pd
from greybox import xreg_expander, xreg_transformer, xreg_multiplier, temporal_dummy

x = pd.read_csv("xr.csv")
```

## xregExpander / xreg_expander — lags and leads

Adds lags and leads of each variable after the variable itself.

| Parameter | R | Python | Default | Description |
|---|---|---|---|---|
| Data | `xreg` | `xreg` | — | Vector, matrix or data frame. In R, a `ts` object sets the default lags. |
| Lags | `lags` | `lags` | `-frequency(xreg):frequency(xreg)` / `[-1, 0, 1]` | Negative values are lags, positive ones leads; 0 is the variable itself. Python arrays carry no frequency, so the default is that of frequency 1. |
| Silent | `silent` | `silent` | `TRUE` | |
| Gaps | `gaps` | `gaps` | `"auto"` | How to fill the values before the start and after the end. |

| `gaps` | Fill |
|---|---|
| `"NAs"` | Missing values. |
| `"zero"` | Zeros. |
| `"naive"` | The first / last value. |
| `"extrapolate"` | Backcasts and forecasts from `smooth`'s ADAM (an occurrence model for 0/1 variables), if `smooth` is installed; otherwise naive. |
| `"auto"` | `"extrapolate"`, or `"naive"` for series longer than 10000. |

The result has the variable followed by its lags (`xLag1`, `xLag2`, …) and leads (`xLead1`, …): `lags=c(-1,-2,1)` gives 4 columns per variable.

#### R

```r
xregExpander(x[1:10, 1], lags=c(-1,-2,1), gaps="NAs")
#          x   xLag1   xLag2  xLead1
#  1  8.0761      NA      NA  9.4149
#  2  9.4149  8.0761      NA 10.5176
#  3 10.5176  9.4149  8.0761  7.6957
#  ...
# 10 12.5347  7.5623 12.2332      NA
#  (rounded)

xe <- xregExpander(x[, 1], lags=c(-1,-2,1))
round(xe[1:2, ], 4)
#           x   xLag1   xLag2  xLead1
# [1,]  8.0761 10.0221 10.0221  9.4149
# [2,]  9.4149  8.0761 10.0221 10.5176

dim(xregExpander(ts(x[, 1], frequency=4)))   # 100 9: lags -4:4
```

#### Python

```python
xreg_expander(x["x1"].to_numpy()[:10], lags=[-1, -2, 1], gaps="NAs")
# array([[ 8.0761,     nan,     nan,  9.4149],
#        [ 9.4149,  8.0761,     nan, 10.5176],
#        [10.5176,  9.4149,  8.0761,  7.6957],
#        ...
#        [12.5347,  7.5623, 12.2332,     nan]])   (rounded)

xe = xreg_expander(x["x1"].to_numpy(), lags=[-1, -2, 1])
xe[:2]
# array([[ 8.0761, 10.0221, 10.0221,  9.4149],
#        [ 9.4149,  8.0761, 10.0221, 10.5176]])   (rounded)

xreg_expander(x["x1"].to_numpy()).shape        # (100, 3): lags -1:1
```

The extrapolated values (`10.0221` here) agree because both use `smooth`.

## xregTransformer / xreg_transformer — transformations

Adds transformations of each variable after it: `"log"`, `"exp"`, `"inv"` (1/x), `"sqrt"`, `"square"`. `functions` defaults to all five. For `n` variables and `k` functions the result has `n * (k + 1)` columns.

#### R

```r
xt <- xregTransformer(x, functions=c("log", "sqrt"))
colnames(xt)
# "x1" "log_x1" "sqrt_x1" "x2" "log_x2" "sqrt_x2"
round(xt[1, ], 4)
#      x1  log_x1 sqrt_x1      x2  log_x2 sqrt_x2
#  8.0761  2.0889  2.8419  5.6174  1.7259  2.3701
```

#### Python

```python
xt = xreg_transformer(x, functions=["log", "sqrt"])
list(xt.columns)
# ['x1', 'log_x1', 'sqrt_x1', 'x2', 'log_x2', 'sqrt_x2']
xt.iloc[0].round(4)       # the same values as R
```

## xregMultiplier / xreg_multiplier — cross-products

Adds the products of all pairs of variables, e.g. interactions of dummies with continuous variables. For `n` variables the result has `n + n(n-1)/2` columns.

#### R

```r
xregMultiplier(cbind(a=c(1,2,3), b=c(4,5,6), c=c(7,8,9)))
#   a b c a_b a_c b_c
# 1 1 4 7   4   7  28
# 2 2 5 8  10  16  40
# 3 3 6 9  18  27  54
```

#### Python

```python
xreg_multiplier(pd.DataFrame({"a": [1, 2, 3], "b": [4, 5, 6], "c": [7, 8, 9]}))
#      a    b    c   a_b   a_c   b_c
# 0  1.0  4.0  7.0   4.0   7.0  28.0
# 1  2.0  5.0  8.0  10.0  16.0  40.0
# 2  3.0  6.0  9.0  18.0  27.0  54.0
```

## temporaldummy / temporal_dummy — calendar dummies

Dummies (or a factor) of one calendar unit within another, from dates or a time series. R returns a plain matrix, Python a DataFrame.

| Parameter | R | Python | Default | Description |
|---|---|---|---|---|
| Dates | `object` | `x` | — | R: dates or a `ts` / `msts` / `zoo` / `xts` / `tsibble` object. Python: dates, e.g. a `DatetimeIndex`. |
| Unit | `type` | `type` | `"month"` | `"month"`, `"quarter"`, `"week"`, `"day"`, `"hour"`, `"halfhour"`, `"minute"`, `"second"`. |
| Within | `of` | `of` | `"year"` | `"year"`, `"quarter"`, `"month"`, `"week"`, `"day"`, `"hour"`, `"minute"`; e.g. `type="day", of="month"` gives 31 dummies. |
| Factor | `factors` | `factors` | `FALSE` | `TRUE` returns the categorical variable instead of the dummies. |
| Horizon | `h` | `h` | `0` | Also produce the `h` periods after the data. |
| Frequency | — | `freq` | `None` | Python, deprecated. |

#### R

```r
dates <- seq(as.Date("2020-01-01"), by="month", length.out=24)
dim(temporaldummy(dates))                   # 24 12
dim(temporaldummy(dates, h=6))              # 30 12
dim(temporaldummy(dates, type="quarter"))   # 24 4
head(temporaldummy(dates, factors=TRUE))
# [1] Jan Feb Mar Apr May Jun
# Levels: Apr Aug Dec Feb Jan Jul Jun Mar May Nov Oct Sep
```

#### Python

```python
dates = pd.date_range("2020-01-01", periods=24, freq="MS")
temporal_dummy(dates).shape                   # (24, 12)
temporal_dummy(dates, h=6).shape              # (30, 12)
temporal_dummy(dates, type="quarter").shape   # (24, 4)
temporal_dummy(dates, factors=True)[:6]
# 2020-01-01    Jan
# ...
# 2020-06-01    Jun
# Freq: MS, dtype: category
```

## B() — backshift

`B(x, k)` shifts a variable: `k > 0` gives the lag `x[t-k]`, `k < 0` the lead `x[t+|k|]`, `k = 0` the variable itself. It calls `xregExpander()`, so the gaps are filled the same way (`gaps` in Python, through `...` in R). It is meant for formulas: `alm(y ~ x + B(x, 1), data)` in R, `formula("y ~ x + B(x, 1)", data)` in Python. R names the column `B(x, 1)`, Python `B(x,1)`.

#### R

```r
y <- c(1, 2, 3, 4, 5)
B(y, 1)     # 0 1 2 3 4
B(y, -1)    # 2 3 4 5 6
B(y, 2)     # -1 0 1 2 3
```

#### Python

```python
from greybox import B

y = np.array([1.0, 2.0, 3.0, 4.0, 5.0])
B(y, 1)                 # array([0., 1., 2., 3., 4.])   (the first value is 2e-15)
B(y, -1)                # array([2., 3., 4., 5., 6.])
B(y, 2)                 # array([-1., 0., 1., 2., 3.])
B(y, 1, gaps="naive")   # array([1., 1., 2., 3., 4.])
```

With the default gaps, the missing values are extrapolated by `smooth`, here linearly.

## multipliers() — dynamic multipliers

`multipliers(model, parm, h)` takes a fitted [[ALM]] with distributed lags of `parm` (`parm`, `B(parm, 1)`, …) and AR terms, and returns the impulse response of the response to a unit change of `parm`:

```
h1 = β0
hj = β(j-1) + Σ_{i=1}^{min(p, j-1)} φ_i · h(j-i)
```

where `β` are the coefficients of the lags of `parm` and `φ` the AR coefficients. The multipliers are not cumulative. R returns a named vector, Python a dict `{"h1": ..., "h2": ...}`; `model.multipliers(parm, h)` is the same in Python. The example is on [[ALM#distributed-lags]].

| Parameter | R | Python | Default | Description |
|---|---|---|---|---|
| Model | `object` | `model` | — | Fitted ALM. |
| Variable | `parm` | `parm` | — | Name of the variable in the formula. |
| Horizon | `h` | `h` | `10` | Number of multipliers. |

## References

- Svetunkov, I. (2023). *Statistics for Business Analytics*. https://openforecast.org/sba/
