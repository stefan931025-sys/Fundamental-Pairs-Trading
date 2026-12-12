# Fundamental Pairs & Relative-Value Spread Research

[![Fundamental Pairs Trading CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Fundamental-Pairs-Trading/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A relative-value pairs research framework in Python combining fundamental business and macro co-driver checks (such as payment networks like Visa and Mastercard) with Engle–Granger cointegration testing, ADF stationarity diagnostics, and z-score spread analysis for decision support.

---

## Strategy & Research Architecture

* **Fundamental Co-Drivers:** Evaluates pairs based on shared macroeconomic exposure, business-model linkage, pricing power, and operating dynamics rather than correlation alone.
* **Relative-Value Spread Dislocation:** Studies short-term spread divergences around cointegrated fundamental relationships caused by flow imbalances, earnings-cycle timing, or liquidity shifts.

---

## Research Methodology & Signal Diagnostics

### 1. Engle–Granger Two-Step Cointegration Check

Tests whether paired price series share a stationary linear combination to avoid spurious relationships:

* **OLS Spread Estimation:** Estimates the hedge ratio ($\hat{\beta}$) via Ordinary Least Squares (OLS) regression to construct the spread series.
* **Augmented Dickey–Fuller (ADF) Test:** Evaluates spread residuals for mean reversion and stationarity before treating dislocations as relative-value setups.

### 2. Z-Score Spread Monitoring

* **Rolling Spread Z-Score:** Tracks standardized spread deviations over a rolling window to contextualize dislocations against recent variance.
* **Threshold & Mean-Reversion Review:** Flags extreme z-score band moves (e.g., $\pm 2.0\sigma$) and normalization toward baseline spread levels for research and risk review.

---

## Mathematical Specifications

### 1. Cointegrating Regression & Spread

$$Y_{1,t} = \alpha + \beta Y_{2,t} + \varepsilon_t$$

$$S_t = Y_{1,t} - \hat{\beta} Y_{2,t}$$

Where $\hat{\beta}$ is the OLS-estimated hedge ratio and $S_t$ represents the spread tested for stationarity.

### 2. Augmented Dickey–Fuller (ADF) Unit Root Test

$$\Delta S_t = \alpha + \gamma S_{t-1} + \sum_{i=1}^{p} \delta_i \Delta S_{t-i} + u_t$$

Tests the null hypothesis $H_0: \gamma = 0$ (non-stationary / unit root) against $H_1: \gamma < 0$ (stationary / mean-reverting spread).

### 3. Normalized Z-Score Signal

$$Z_t = \frac{S_t - \mu_t}{\sigma_t}$$

Where $\mu_t$ and $\sigma_t$ denote the rolling mean and standard deviation of $S_t$ over the lookback window.

---

## Repository Structure

```text
Fundamental-Pairs-Trading/
├── .devcontainer/              # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions automated test workflow
├── src/
│   └── pairs_framework.py      # OLS, ADF cointegration & z-score research module
├── tests/
│   └── test_pairs_framework.py # Automated pytest suite
├── .gitignore
├── README.md                   # Research framework documentation
└── repo_auditor.py             # Static AST analysis governance tool
