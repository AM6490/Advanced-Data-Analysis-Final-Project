# Black-Scholes Model Evaluation for Oil Prices

## Overview
This project evaluates the limits of the Black-Scholes framework and Geometric Brownian Motion (GBM) assumptions for modeling crude oil price dynamics using historical WTI spot price data.

## Key Components

### 1. Monte Carlo Coverage Analysis
- Tests three parameter estimation methods under GBM assumptions
- Validates estimator performance across different sample sizes (n=50 to n=1,000)
- Confirms ~95% coverage rates for confidence intervals when GBM assumptions hold

### 2. Empirical Application: WTI Crude Oil Prices
- Analyzes 10,028 daily observations of Cushing, Oklahoma WTI spot prices
- Estimates drift (μ) and volatility (σ) parameters
- Compares Black-Scholes theoretical estimates with empirical moments

### 3. Diagnostic Testing
- Ljung-Box tests for serial correlation in returns and squared returns
- Tests for violations of i.i.d. normal increment assumptions
- Identifies volatility clustering and time-varying behavior

### 4. Time-Varying GBM Extensions
- Explores scenarios with non-constant drift μ(t) and volatility σ(t)
- Evaluates robustness of classical estimation under mild departures from constant-parameter assumptions

### 5. Model Comparison: GBM vs. GARCH
- Compares GBM with GARCH models using log-likelihood and AIC
- Out-of-sample coverage analysis (2007-2016)
- Demonstrates superiority of time-varying volatility models for oil prices

### 6. Machine Learning Extensions
- Implements alternative modeling approaches for price dynamics
- Optimized for computational efficiency

## Key Findings

- **GBM adequacy**: Black-Scholes framework provides reasonable first-order approximation for long-term average behavior
- **Critical violations**: Strong evidence of serial correlation and volatility clustering contradicts i.i.d. assumptions
- **Model limitations**: Constant-volatility GBM misspecifies short-run risk during volatile periods
- **Recommendation**: GARCH-type or stochastic volatility models better capture empirical properties of oil prices

## Requirements
```
numpy
pandas
scipy
statsmodels
matplotlib
```

## Data
Historical WTI crude oil spot prices (Cushing, Oklahoma)

## Authors
Arsh Misra, Chenyu Mu

## License
CC BY 4.0
