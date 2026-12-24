# Project 3: Constant-Beta Futures Overlay

**Excel, VBA, Solver**

## Goal
Keep the Project 1 portfolio's market risk (beta) at a constant 0.96 through 2025 by trading S&P 500 E-mini futures every month.

## What I did
- Forecast the portfolio's beta each month from an EWMA covariance estimate (lambda chosen with Solver), divided by VIX-implied market variance.
- Calculated how many E-mini contracts to buy or sell each month to move beta back to the 0.96 target.
- Tracked the hedged portfolio against the unhedged one through 2025.

## Key results
| Metric | Result |
|---|---|
| Contracts held per month | 4–12 |
| Futures exposure | $1.25M–$3.37M |
| Hedged return (2025) | **28.94%** |
| Unhedged return (2025) | 21.10% |
| Outperformance | +7.84 points, about $391K |
| Low point vs. unhedged (April) | −$149,910 |

![Portfolio value](images/portfolio_value.png)

## What I learned
Forecast beta came in below historical beta every month (0.25–0.71 vs. the 0.96 target), so the strategy kept adding market exposure. Part of the outperformance came from extra leverage in a rising market, not precise risk control, and that same exposure hurt during the March–April tariff selloff, when the hedged portfolio fell about $150K behind the unhedged one.

## Excel model
The workbook is not posted because it contains licensed CRSP data from WRDS. Screenshots of the model are available on request.

## Report
See [`report/`](report/).
