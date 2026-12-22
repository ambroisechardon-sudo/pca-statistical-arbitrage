# Statistical Arbitrage with PCA Risk Factors

A market-neutral mean-reversion strategy on US equities, following Avellaneda & Lee (2010). Risk factors come from a PCA of the correlation matrix cleaned with random matrix theory. Each stock's idiosyncratic residual is modeled as an Ornstein-Uhlenbeck process, and the strategy trades the residuals while hedging out the factor exposure.

Everything is in a single notebook: [`pca_statistical_arbitrage.ipynb`](pca_statistical_arbitrage.ipynb). It is saved with its outputs, so it can be read directly on GitHub.

## Method

Universe: 25 US large caps, 5 sectors (banks, energy, tech, healthcare, consumer staples). Daily data 2010-2018, backtest 2011-2018.

1. **Correlation cleaning.** The Marchenko-Pastur upper edge $\lambda_+ = (1+\sqrt{N/T})^2$ separates signal from noise eigenvalues. Bouchaud-Potters clipping replaces the noise eigenvalues by their mean (the trace is preserved) and rescales the matrix to a unit diagonal.
2. **Eigenportfolios.** Factor weights $Q_{ij} = v^{(j)}_i/\sigma_i$ and factor returns $F = RQ$. Without any sector input, the PCA recovers a market factor, a defensive vs cyclical factor and an oil factor.
3. **Factor regression.** $r_{i,t} = \alpha_i + \beta_i^\top F_t + \varepsilon_{i,t}$ by OLS over 60 days.
4. **Ornstein-Uhlenbeck model.** The cumulative residual is fitted as an AR(1), giving the mean-reversion speed $\kappa$, the equilibrium level $m$, $\sigma_{eq}$, the half-life and the s-score $s = (X_L - m)/\sigma_{eq}$.
5. **Rolling estimation.** The whole chain is re-estimated every day on trailing windows (252 days for the PCA, 60 days for the regression), with no look-ahead.
6. **Trading rules.** Open at $|s| > 1.25$, close long at $s > -0.50$ and short at $s < 0.75$, trade only if the half-life is below 30 days.
7. **Hedged backtest.** Net positions $w = \theta - Q(\beta^\top\theta)$ are exactly factor-neutral ($\beta^\top w = 0$, checked numerically to $10^{-16}$). Transaction costs are proportional to the dollars traded.

## Results (2011-2018)

| | Annual return | Volatility | Sharpe | Max drawdown | Corr. to market |
|---|---:|---:|---:|---:|---:|
| Hedged, 0 bp | 2.8% | 5.3% | **0.53** | −11.0% | 0.08 |
| Hedged, 5 bp | −1.0% | 5.3% | −0.20 | −19.3% | 0.08 |
| Hedged, 10 bp | −4.9% | 5.3% | −0.92 | −43.6% | 0.08 |
| Unhedged, 0 bp | 4.8% | 8.3% | 0.57 | −12.3% | 0.23 |
| Market (equal-weighted) | 12.5% | 15.1% | 0.83 | −20.8% | 1.00 |

Returns are daily P&L divided by gross exposure.

![Cumulative returns](figures/cumulative_returns.png)

**Takeaways**
- **The hedge works.** Correlation to the market falls from 0.23 to 0.08, and volatility from 8.3% to 5.3%.
- **The edge is weak.** The Sharpe ratio of 0.53 before costs over 8 years gives $t \approx 1.5$, which is not statistically significant.
- **Costs dominate.** The book trades about 30% of its gross exposure every day (entries, exits and daily hedge rebalancing), so the strategy turns negative at 5 bp.
- **Comparison with Avellaneda & Lee** (Sharpe about 1.4 over 1997-2007). They used about 1000 stocks rather than 25, 15 factors rather than 3, and an earlier period, before the decay in profitability they themselves documented.

![Factor weights](figures/factor_weights.png)

## Limitations and next steps

Limitations: survivorship bias in the stock selection, half-lives biased downward on 60-day windows, a simplified cost model (no borrow cost or market impact), and $k = 3$ chosen on the full sample.

Next steps: rebalance the hedge only on entries and exits, raise the entry threshold, use 5-6 factors (the Laloux et al. noise correction gives $k = 6$), tighten the half-life filter, extend the universe to 100+ stocks, and estimate time-varying betas with a Kalman filter.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook pca_statistical_arbitrage.ipynb
```

Prices are downloaded from Yahoo Finance via `yfinance`. A full run takes about a minute.

## About

This project started as a team assignment. The data pipeline, exploratory analysis and initial PCA were built with a classmate; everything from the Bouchaud-Potters eigenvalue cleaning onwards (rolling factor model, residual regression, Ornstein-Uhlenbeck signals, hedged backtest, transaction-cost analysis) is my own work.

## References

- M. Avellaneda, J.-H. Lee (2010). *Statistical arbitrage in the US equities market*. Quantitative Finance 10(7).
- L. Laloux, P. Cizeau, J.-P. Bouchaud, M. Potters (1999). *Noise dressing of financial correlation matrices*. Physical Review Letters 83.
- J.-P. Bouchaud, M. Potters (2009). *Financial applications of random matrix theory: a short review*. arXiv:0910.1205.
- V. A. Marchenko, L. A. Pastur (1967). *Distribution of eigenvalues for some sets of random matrices*. Mat. Sbornik.
