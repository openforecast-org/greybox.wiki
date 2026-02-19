# ALM — Augmented Linear Model

## Overview

The Augmented Linear Model (`alm` in R, `ALM` in Python) is the core estimator in greybox. It extends the standard linear model by supporting 26 distributions and 7 loss functions, enabling regression for a wide variety of data types — continuous, count, binary, bounded, and zero-inflated.

In **R**, `alm()` follows R's formula-based interface: `alm(y ~ x1 + x2, data, distribution="dnorm")`.

In **Python**, `ALM` follows the scikit-learn estimator pattern: construct with `ALM(distribution="dnorm")`, then call `model.fit(X, y)`. The formula module converts R-style formulas to design matrices.

## Usage

### R
```r
library(greybox)

# Generate data
set.seed(42)
x <- rnorm(200, 10, 3)
y <- 5 + 2*x + rnorm(200, 0, 3)
data <- data.frame(y=y, x=x)

# Fit model
model <- alm(y ~ x, data, distribution="dnorm")
summary(model)

# Predict
predict(model, newdata=data.frame(x=c(8, 10, 12)), interval="prediction", level=0.95)
```

### Python
```python
import numpy as np
from greybox import ALM, formula

# Generate data
np.random.seed(42)
x = np.random.normal(10, 3, 200)
y = 5 + 2*x + np.random.normal(0, 3, 200)
data = {"y": y, "x": x}

# Parse formula and fit model
y_vec, X_mat = formula("y ~ x", data)
model = ALM(distribution="dnorm")
model.fit(X_mat, y_vec)
print(model.summary())

# Predict
new_data = {"x": np.array([8, 10, 12])}
_, X_new = formula("y ~ x", {**new_data, "y": np.zeros(3)})
pred = model.predict(X_new, interval="prediction", level=0.95)
print(pred.to_dataframe())
```

## Parameters

### R: `alm(formula, data, ...)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `formula` | formula | — | R formula, e.g. `y ~ x1 + x2` |
| `data` | data.frame | — | Data containing the variables |
| `subset` | vector | `NULL` | Subset of observations to use |
| `na.action` | function | — | How to handle NAs |
| `distribution` | character | `"dnorm"` | Distribution (see table below) |
| `loss` | character | `"likelihood"` | Loss function (see table below) |
| `occurrence` | character | `"none"` | Occurrence model: `"none"`, `"plogis"`, `"pnorm"` |
| `scale` | formula | `NULL` | Scale model formula |
| `orders` | vector | `c(0,0,0)` | ARIMA orders (p,d,q) |
| `parameters` | vector | `NULL` | Initial parameter values |
| `fast` | logical | `FALSE` | Use fast estimation (OLS only) |
| `...` | | | Additional: `alpha`, `size`, `nu`, `shape`, `lambda`, `lambdaBC`, `FI` |

### Python: `ALM(...)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `distribution` | str | `"dnorm"` | Distribution (see table below) |
| `loss` | str | `"likelihood"` | Loss function (see table below) |
| `occurrence` | str | `"none"` | Occurrence model: `"none"`, `"plogis"`, `"pnorm"` |
| `scale_formula` | array-like | `None` | Scale model formula |
| `orders` | tuple | `(0, 0, 0)` | ARIMA orders (p,d,q) |
| `alpha` | float | `None` | Asymmetric Laplace quantile level (0–1) |
| `shape` | float | `None` | Generalized Normal shape parameter |
| `lambda_bc` | float | `None` | Box-Cox lambda (0–1) |
| `size` | float | `None` | Negative Binomial / Binomial size |
| `nu` | float | `None` | Student's t / Chi-squared degrees of freedom |
| `trim` | float | `0.0` | Trim proportion for ROLE loss |
| `lambda_l1` | float | `None` | L1 regularization (LASSO) |
| `lambda_l2` | float | `None` | L2 regularization (RIDGE) |
| `nlopt_kargs` | dict | `{}` | Optimizer settings (see Optimizer section) |
| `verbose` | int | `0` | Verbosity level |

## Distributions

All 26 distributions supported by ALM:

### Continuous (location-scale)

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `dnorm` | Normal | identity | — | General continuous data |
| `dlaplace` | Laplace | identity | — | Heavy-tailed, robust to outliers |
| `ds` | S (half-Laplace) | identity | — | Light-tailed data |
| `dgnorm` | Generalized Normal | identity | `shape` | Flexible tail weight |
| `dlogis` | Logistic | identity | — | Heavy tails, symmetric |
| `dt` | Student's t | identity | `nu` | Heavy tails, small samples |
| `dalaplace` | Asymmetric Laplace | identity | `alpha` | Quantile regression |

### Log-transformed continuous

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `dlnorm` | Log-Normal | identity (log scale) | — | Positive, right-skewed data |
| `dllaplace` | Log-Laplace | identity (log scale) | — | Positive, heavy-tailed |
| `dls` | Log-S | identity (log scale) | — | Positive, light-tailed |
| `dlgnorm` | Log-Generalized Normal | identity (log scale) | `shape` | Positive, flexible tails |

### Bounded / special continuous

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `dfnorm` | Folded Normal | identity | — | Absolute/non-negative data |
| `drectnorm` | Rectified Normal | identity | — | Zero-inflated non-negative |
| `dbcnorm` | Box-Cox Normal | identity | `lambda_bc` | Non-normal, power transform |
| `dlogitnorm` | Logit-Normal | identity (logit scale) | — | Data in (0, 1) |
| `dbeta` | Beta | identity | — | Data in (0, 1), two-part model |

### Non-negative continuous (log-link)

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `dinvgauss` | Inverse Gaussian | log | — | Positive, right-skewed |
| `dgamma` | Gamma | log | — | Positive, right-skewed |
| `dexp` | Exponential | log | — | Time between events |

### Discrete (log-link)

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `dpois` | Poisson | log | — | Count data (mean ≈ variance) |
| `dnbinom` | Negative Binomial | log | `size` | Overdispersed count data |
| `dbinom` | Binomial | log | — | Binary count data |
| `dgeom` | Geometric | log | — | Trials until first success |
| `dchisq` | Chi-squared | squared | `nu` | Sum of squared normals |

### Binary / occurrence

| Code | Name | Link | Extra Param | Use Case |
|------|------|------|-------------|----------|
| `plogis` | Logistic CDF | logistic | — | Binary classification |
| `pnorm` | Normal CDF (probit) | probit | — | Binary classification |

## Loss Functions

| Loss | Description |
|------|-------------|
| `likelihood` | Maximum likelihood estimation (default) |
| `MSE` | Mean Squared Error |
| `MAE` | Mean Absolute Error |
| `HAM` | Half Absolute Moment |
| `LASSO` | Likelihood + L1 penalty (`lambda_l1`) |
| `RIDGE` | Likelihood + L2 penalty (`lambda_l2`) |
| `ROLE` | Robust Likelihood Estimation (trimmed, `trim`) |

## Attributes / Return Values

### R attributes (accessed via `model$...` or generic functions)

| Attribute | Description |
|-----------|-------------|
| `coefficients` | Estimated coefficients |
| `fitted.values` / `fitted` | Fitted values |
| `residuals` | Model residuals |
| `mu` | Location parameter values |
| `scale` | Scale parameter |
| `distribution` | Distribution used |
| `logLik` | Log-likelihood |
| `loss` | Loss function type |
| `lossValue` | Final loss function value |
| `df.residual` | Residual degrees of freedom |
| `df` | Model degrees of freedom |
| `other` | Extra parameter value (alpha, shape, etc.) |
| `timeElapsed` | Computation time (seconds) |
| `FI` | Fisher Information matrix |

### Python properties (accessed via `model.property_name`)

| Property | Type | Description |
|----------|------|-------------|
| `coef` | ndarray | Slope coefficients (excluding intercept) |
| `coefficients` | ndarray | Same as `coef` |
| `intercept_` | float | Intercept value |
| `fitted` | ndarray | Fitted values |
| `residuals` | ndarray | Model residuals |
| `actuals` | ndarray | Original response values |
| `scale` | float | Scale parameter |
| `sigma` | float | Residual standard error |
| `loglik` / `log_lik` | float | Log-likelihood |
| `aic` | float | Akaike Information Criterion |
| `aicc` | float | Corrected AIC |
| `bic` | float | Bayesian Information Criterion |
| `bicc` | float | Corrected BIC |
| `loss_value` | float | Final loss function value |
| `time_elapsed` | float | Computation time (seconds) |
| `df_residual_` | int | Residual degrees of freedom |
| `distribution_` | str | Distribution name |
| `loss_` | str | Loss function name |
| `nobs` | int | Number of observations |
| `nparam` | int | Number of parameters |
| `n_param` | dict | `{"number": nparam, "df": df_residual}` |
| `formula` | str | Formula string (if provided) |
| `other_` | dict | Extra parameter values |
| `data` | ndarray | Alias for `actuals` |

## Methods

| R Generic | Python Method | Description |
|-----------|--------------|-------------|
| `summary(model)` | `model.summary(level=0.95)` | Summary with coefficients, std errors, p-values, significance |
| `predict(model, newdata, interval, level, side)` | `model.predict(X, interval, level, side)` | Predictions with optional intervals |
| `confint(model, parm, level)` | `model.confint(parm, level)` | Confidence intervals for parameters |
| `vcov(model)` | `model.vcov()` | Variance-covariance matrix |
| `coef(model)` | `model.coef` (property) | Extract coefficients |
| `sigma(model)` | `model.sigma` (property) | Residual standard error |
| `logLik(model)` | `model.loglik` (property) | Log-likelihood |
| `nobs(model)` | `model.nobs` (property) | Number of observations |
| `nparam(model)` | `model.nparam` (property) | Number of parameters |
| — | `model.score(X, y, metric)` | Score using metric: `"likelihood"`, `"MSE"`, `"MAE"`, `"R2"` |
| — | `model.get_params()` | Get constructor parameters (sklearn compat) |
| — | `model.set_params(**params)` | Set constructor parameters (sklearn compat) |

## PredictionResult (Python)

The `predict()` method returns a `PredictionResult` object.

### Slots

| Slot | Type | Description |
|------|------|-------------|
| `mean` | ndarray | Point forecasts |
| `lower` | ndarray or None | Lower interval bounds |
| `upper` | ndarray or None | Upper interval bounds |
| `level` | float or list | Confidence level(s) used |
| `variances` | ndarray or None | Variance estimates per observation |
| `side` | str | `"both"`, `"upper"`, or `"lower"` |
| `interval` | str | `"none"`, `"confidence"`, or `"prediction"` |

### Properties and methods

| Method / Property | Description |
|-------------------|-------------|
| `to_dataframe()` | Convert to pandas DataFrame |
| `columns` | Column names of DataFrame representation |
| `shape` | Shape of DataFrame representation |
| `index` | Index of DataFrame representation |
| `values` | Values of DataFrame representation |
| `len(pred)` | Number of observations |
| `pred["mean"]` | Column access by name |

In **R**, `predict()` returns a list with `$mean`, `$lower`, `$upper`, `$level`, `$variances`.

## Examples

### Basic Normal Regression

```r
# R
model <- alm(mpg ~ wt + hp, mtcars, distribution="dnorm")
summary(model)
```

```python
# Python
import numpy as np
from greybox import ALM, formula

data = {"y": np.array([21,22,23,20,18,15,14,24,23,20]),
        "x1": np.array([2.6,2.8,2.3,3.2,3.4,3.8,4.0,2.2,2.5,3.0]),
        "x2": np.array([110,110,93,150,150,245,245,62,95,123])}

y, X = formula("y ~ x1 + x2", data)
model = ALM(distribution="dnorm")
model.fit(X, y)
print(model.summary())
```

### Laplace Distribution (robust)

```r
# R — robust to outliers
model <- alm(y ~ x, data, distribution="dlaplace")
```

```python
# Python
model = ALM(distribution="dlaplace")
model.fit(X, y)
```

### Prediction Intervals

```r
# R — prediction interval
pred <- predict(model, newdata=new_data, interval="prediction", level=0.95)
pred$mean
pred$lower
pred$upper

# One-sided upper interval
pred <- predict(model, newdata=new_data, interval="prediction", level=0.95, side="upper")
```

```python
# Python — prediction interval
pred = model.predict(X_new, interval="prediction", level=0.95)
print(pred.to_dataframe())

# One-sided upper interval
pred = model.predict(X_new, interval="prediction", level=0.95, side="upper")

# Multiple confidence levels
pred = model.predict(X_new, interval="prediction", level=[0.80, 0.95])
```

### Summary Interpretation

```python
# Python
summary = model.summary()
print(summary)
# Output:
# Response variable: y
# Distribution used in the estimation: Normal
# Loss function type: likelihood
# Coefficients:
#                Estimate Std. Error Lower 2.5% Upper 97.5%
#  (Intercept)    5.0123     1.2345     2.5926      7.4320 *
#           x1    2.0045     0.1234     1.7626      2.2464 *
#
# Error standard deviation: 3.0123
# ...
```

## Optimizer Configuration

ALM uses `nlopt` for optimization (`nloptr` in case of R). Settings can be customized via the `nlopt_kargs` parameter (Python) or `...` arguments (R).

### Python `nlopt_kargs` options

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `algorithm` | str | `"NLOPT_LN_NELDERMEAD"` | Optimization algorithm |
| `maxeval` | int | `40 * n_params` | Maximum function evaluations |
| `maxtime` | float | `600` | Maximum time in seconds |
| `xtol_rel` | float | `1e-6` | Relative tolerance on parameters |
| `xtol_abs` | float | `1e-8` | Absolute tolerance on parameters |
| `ftol_rel` | float | `1e-4` | Relative tolerance on function value |
| `ftol_abs` | float | `0` | Absolute tolerance on function value |
| `print_level` | int | `0` | Verbosity (0=none, 3=full) |

### Available algorithms

| Algorithm | Description |
|-----------|-------------|
| `NLOPT_LN_NELDERMEAD` | Nelder-Mead simplex (default, derivative-free) |
| `NLOPT_LN_SBPLX` | Subplex (improved Nelder-Mead) |
| `NLOPT_LN_COBYLA` | COBYLA (constrained) |
| `NLOPT_LN_BOBYQA` | BOBYQA (quadratic approx) |
| `NLOPT_LN_NEWUOA` | NEWUOA (unconstrained quadratic) |
| `NLOPT_LN_PRAXIS` | PRAXIS (gradient-free) |
| `NLOPT_LD_LBFGS` | L-BFGS (gradient-based) |
| `NLOPT_LD_SLSQP` | SLSQP (gradient-based, constrained) |
| `NLOPT_LD_MMA` | MMA (gradient-based, constrained) |

```python
# Example: custom optimizer settings
model = ALM(
    distribution="dnorm",
    nlopt_kargs={
        "algorithm": "NLOPT_LN_SBPLX",
        "maxeval": 1000,
        "xtol_rel": 1e-8,
        "print_level": 1,
    }
)
```

## R vs Python Differences

| Aspect | R | Python |
|--------|---|--------|
| Interface | `alm(formula, data)` | `ALM().fit(X, y)` |
| Formula | Built-in | Via `formula()` → X, y |
| Coefficients | `coef(model)` or `model$coefficients` | `model.coef` property |
| Intercept | Included in `coef()` | Separate `model.intercept_` |
| Predict | `predict(model, newdata=df)` | `model.predict(X)` |
| Summary | `summary(model)` | `model.summary()` |
| Optimizer | `nloptr` | `nlopt` |
| `fast` param | Available (`TRUE` for OLS) | Not implemented |
| sklearn compat | — | `get_params()`, `set_params()`, `score()` |

## References

- Svetunkov, I. (2023). Statistics for Business Analytics. [https://openforecast.org/sba/](https://openforecast.org/sba/)
- Svetunkov, I. (2022). Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM). [https://openforecast.org/adam/](https://openforecast.org/adam/)
