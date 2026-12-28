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
6. **Trading rules.** Open at $|s| > 1.25$ (Avellaneda & Lee's entry threshold), close when the residual is back to equilibrium ($s = 0$), trade only if the half-life is below 30 days. With Avellaneda & Lee's exits ($-0.50$ / $+0.75$), transaction costs wiped out the gross return; since costs come mostly from opening and closing positions, exiting at equilibrium reduces round trips and cuts turnover by about 40% (from 28% to 17.5% of the book per day) for the same gross Sharpe ratio.
7. **Hedged backtest.** Net positions $w = \theta - Q(\beta^\top\theta)$ are exactly factor-neutral ($\beta^\top w = 0$, checked numerically to $10^{-16}$). Transaction costs are proportional to the dollars traded.

## Results (2011-2018)

| | Annual return | Volatility | Sharpe | Max drawdown | Corr. to market |
|---|---:|---:|---:|---:|---:|
| Hedged, 0 bp | 2.5% | 4.8% | **0.52** | −11.4% | 0.06 |
| Hedged, 5 bp | 0.2% | 4.8% | 0.05 | −15.1% | 0.06 |
| Hedged, 10 bp | −2.1% | 4.8% | −0.43 | −23.0% | 0.06 |
| Unhedged, 0 bp | 2.0% | 6.3% | 0.31 | −13.2% | 0.10 |
| Market (equal-weighted) | 12.5% | 15.1% | 0.83 | −20.8% | 1.00 |

Returns are daily P&L divided by gross exposure.

![Cumulative returns](figures/cumulative_returns.png)

**Takeaways**
- **The hedge works.** Correlation to the market falls from 0.10 to 0.06, and volatility from 6.3% to 4.8%; the hedge also raises the Sharpe ratio from 0.31 to 0.52 by removing factor noise.
- **The edge is weak.** The Sharpe ratio of 0.52 before costs over 8 years gives $t \approx 1.5$, which is not statistically significant.
- **Costs decide the outcome.** The book trades about 17.5% of its gross exposure every day, mostly when opening and closing positions (the stock and its hedge legs), so the strategy roughly breaks even at 5 bp and loses money at 10 bp.
- **Comparison with Avellaneda & Lee** (Sharpe about 1.4 over 1997-2007). They used about 1000 stocks rather than 25, 15 factors rather than 3, and an earlier period, before the decay in profitability they themselves documented.

![Factor weights](figures/factor_weights.png)

## Limitations and next steps

Limitations: survivorship bias in the stock selection, half-lives biased downward on 60-day windows, a simplified cost model (no borrow cost or market impact), $k = 3$ chosen on the full sample, and the exit rule changed after seeing the cost impact of Avellaneda & Lee's exits on this backtest (which slightly flatters the net results).

Next steps: extend the universe to 100+ stocks (with about 13 simultaneous positions, diversification is the main lever), size positions by residual risk ($\pm 1/\sigma_{eq}$), use 5-6 factors (the Laloux et al. noise correction gives $k = 6$), tighten the half-life filter, and estimate time-varying betas with a Kalman filter.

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
