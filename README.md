# How much does the normal distribution underestimate extreme losses?

VaR and Expected Shortfall of the FTSE MIB with extreme value theory.

Final project of the Master in Data Analytics at Roma Tre University, course Statistics of Extreme Events. The written thesis is in Italian. This repository holds the code.

## Question

If we assume that the daily returns of the FTSE MIB are normal, how much do we underestimate the risk of extreme losses?

We compare two models:

- the normal distribution, fitted on all days;
- Peaks Over Threshold (POT) with a Generalized Pareto Distribution (GPD), fitted with [pyextremes](https://georgebv.github.io/pyextremes/).

With both models we compute Value at Risk (VaR) and Expected Shortfall (ES) at 95% and 99%, and we check the VaR with a backtest.

## Data

Daily closing prices of the FTSE MIB (ticker `FTSEMIB.MI`) from Yahoo Finance, from 2 January 1998 to 20 November 2026. That gives 7,378 daily losses.

The loss is minus the log return, so a bad day is a positive number. If the index falls 2%, the loss is about 0.02.

![Daily losses](figures/01_losses.png)

## Results

The threshold is u = 0.02, chosen with the mean residual life plot and the parameter stability plot. 532 days (7.2%) are above it. The GPD fit gives a shape ξ = 0.135 and a scale σ = 0.0101. A positive ξ means a heavy tail.

|         | Normal | GPD    |
|---------|--------|--------|
| VaR 95% | 0.0242 | 0.0238 |
| VaR 99% | 0.0343 | 0.0429 |
| ES 95%  | 0.0304 | 0.0361 |
| ES 99%  | 0.0393 | 0.0582 |

At 95% the two models give almost the same VaR. At 99% the normal VaR is 20% lower than the GPD VaR, and the normal ES is about one third lower. On the days when the loss was above the GPD VaR 99%, the real average loss was 0.0585, almost the same as the GPD ES.

### Backtest

Number of days when the real loss was above the VaR, out of 7,378:

|         | Expected | Normal | GPD |
|---------|----------|--------|-----|
| VaR 95% | 369      | 362    | 381 |
| VaR 99% | 74       | 150    | 72  |

The normal VaR 99% is exceeded twice as often as it should be. The GPD VaR 99% gets the total right.

![Exceedances by year](figures/04_exceedances_by_year.png)

The exceedances are not spread evenly over time. Most of them fall in crisis years (2008, 2011, 2020), and in calm years like 2004-2007 there are almost none. Both models give one fixed VaR for 29 years, so the GPD is right on the total but not year by year.

## Notebooks

Run them in order. Each one starts from the output of the one before.

| Notebook | What it does |
|----------|--------------|
| `01_losses` | Downloads the prices and computes the daily losses |
| `02_threshold` | Chooses the threshold u |
| `03_gpd_var` | Fits the GPD, checks the fit, computes VaR and ES with both models |
| `04_backtesting` | Counts the days above the VaR, in total and by year |

pyextremes gives return levels but not the ES, so VaR and ES are computed from the fitted GPD parameters with the formulas in notebook 03.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Tested with Python 3.13. The data is not in the repository. Notebook 01 downloads it into `data/`. Yahoo Finance sometimes revises old prices, so a new download can give slightly different numbers.

## Limits

- **Independence.** Extreme value theory assumes independent data, but big losses come in clusters. Every day above u is kept (`r="1h"`), because the VaR formula needs the share of days above u. A GARCH model with a GPD on the residuals would let the VaR change with volatility.
- **In-sample backtest.** The VaR is estimated and tested on the same days.
- **One index.** The result may be different on other markets.

## Author

Simone Felicioni
