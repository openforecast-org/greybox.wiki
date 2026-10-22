<!--
---
title: Resources
slug: Resources
summary: Academic references, books, and DOIs cited across the greybox wiki, collected in one place.
status: stable
applies_to: [all]
related: [Home, measures, ALM, EDA]
---
-->

# Resources

Academic references and learning resources cited across the greybox wiki,
collected here so individual pages can link rather than repeat them.

## Books and online texts

- Svetunkov, I. (2023). *Statistics for Business Analytics*. Online:
  [https://openforecast.org/sba/](https://openforecast.org/sba/). The primary
  companion text for greybox.
- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic
  Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online:
  [https://openforecast.org/adam/](https://openforecast.org/adam/).
- Burnham, K.P. and Anderson, D.R. (2002). *Model Selection and Multimodel
  Inference: A Practical Information-Theoretic Approach*. Springer-Verlag,
  New York. [doi:10.1007/b97636](https://doi.org/10.1007/b97636). Basis for
  AIC/AICc-based selection ([[stepwise]], [[CALM]]).
- Levenbach, H. (2021). *Four P's in a Pod: e-Commerce Forecasting and
  Planning for Supply Chain Practitioners*. Independently published.
  ISBN 979-8461733575. Source of the Seasonality/Trend/Irregular (STI)
  classification implemented in [[EDA]].

## Information criteria

- McQuarrie, A.D. (1999). A small-sample correction for the Schwarz SIC model
  selection criterion. *Statistics & Probability Letters*, 44(1), pp.79-86.
  [doi:10.1016/S0167-7152(98)00294-6](https://doi.org/10.1016/S0167-7152(98)00294-6).
  Basis for `BICc`.

## Forecast accuracy measures ([[measures]])

- Hyndman, R.J. and Koehler, A.B. (2006). Another look at measures of forecast
  accuracy. *International Journal of Forecasting*, 22, pp.679-688.
- Davydenko, A. and Fildes, R. (2013). Measuring Forecasting Accuracy: The Case
  Of Judgmental Adjustments To SKU-Level Demand Forecasts. *International
  Journal of Forecasting*, 29(3), pp.510-522.
  [doi:10.1016/j.ijforecast.2012.09.002](https://doi.org/10.1016/j.ijforecast.2012.09.002).
- Petropoulos, F. and Kourentzes, N. (2015). Forecast combinations for
  intermittent demand. *Journal of the Operational Research Society*, 66,
  pp.914-924.
- Wallstrom, P. and Segerstedt, A. (2010). Evaluation of forecasting error
  measurements and techniques for intermittent demand. *International Journal
  of Production Economics*, 128, pp.625-636.
- Kourentzes, N. (2014). The Bias Coefficient: a new metric for forecast bias.
  [https://kourentzes.com/forecasting/2014/12/17/the-bias-coefficient-a-new-metric-for-forecast-bias/](https://kourentzes.com/forecasting/2014/12/17/the-bias-coefficient-a-new-metric-for-forecast-bias/)
- Svetunkov, I. (2017). Naughty APEs and the quest for the holy grail.
  [https://openforecast.org/2017/07/29/naughty-apes-and-the-quest-for-the-holy-grail/](https://openforecast.org/2017/07/29/naughty-apes-and-the-quest-for-the-holy-grail/)

## Half-moment measures

- Svetunkov, I., Kourentzes, N. and Svetunkov, S. (2023). Half Central Moment
  for Data Analysis. *Working Paper of Department of Management Science,
  Lancaster University*, 2023:3, pp.1-21.

## Scoring rules and cross-validation

- Gneiting, T. and Raftery, A.E. (2007). Strictly proper scoring rules,
  prediction, and estimation. *Journal of the American Statistical
  Association*, 102(477), pp.359-378.
- Tashman, L.J. (2000). Out-of-sample tests of forecasting accuracy: an
  analysis and review. *International Journal of Forecasting*, 16(4),
  pp.437-450. Background for [[rolling_origin]].

## Comparison of methods ([[RMCB]])

- Demšar, J. (2006). Statistical Comparisons of Classifiers over Multiple Data
  Sets. *Journal of Machine Learning Research*, 7, pp.1-30.
  [https://www.jmlr.org/papers/volume7/demsar06a/demsar06a.pdf](https://www.jmlr.org/papers/volume7/demsar06a/demsar06a.pdf)
- Newey, W.K. and West, K.D. (1994). Automatic lag selection in covariance
  matrix estimation. *Review of Economic Studies*, 61(4), pp.631-653. Basis of
  the `correction="hac"` bandwidth.
- Svetunkov, I. (2018). greybox 0.3.0 — what's new.
  [https://openforecast.org/2018/08/07/greybox-0-3-0-whats-new/](https://openforecast.org/2018/08/07/greybox-0-3-0-whats-new/)

## Smoothers ([[Smoothers]])

- Cleveland, W.S. (1979). Robust Locally Weighted Regression and Smoothing
  Scatterplots. *Journal of the American Statistical Association*, 74(368),
  pp.829-836.
  [doi:10.1080/01621459.1979.10481038](https://doi.org/10.1080/01621459.1979.10481038).
- Friedman, J.H. (1984). *A Variable Span Smoother*. Technical Report 5
  (SLAC-PUB-3477; STAN-LCS-005), Laboratory for Computational Statistics,
  Stanford University. [OSTI 1447470](https://www.osti.gov/biblio/1447470).

## Demand analysis ([[AID]])

- Svetunkov, I. and Sroginis, A. (2025). Why do zeroes happen? A model-based
  approach for demand classification. arXiv:2504.05894.
  [doi:10.48550/arXiv.2504.05894](https://doi.org/10.48550/arXiv.2504.05894).

## Distributions ([[distributions]])

- Loader, C. (2000). Fast and accurate computation of binomial probabilities.
  Technical report. The saddle-point form used by `dgamma`.

## Diagnostics

- Cook, R.D. and Weisberg, S. (1982). *Residuals and Influence in Regression*.
  Chapman and Hall. Background for [[diagnostics]].

## Software

- Svetunkov, I. greybox: Toolbox for Model Building and Forecasting. R package.
  [https://cran.r-project.org/package=greybox](https://cran.r-project.org/package=greybox)
- greybox (Python). [https://pypi.org/project/greybox/](https://pypi.org/project/greybox/)
- Source repository: [https://github.com/openforecast-org/greybox](https://github.com/openforecast-org/greybox)
