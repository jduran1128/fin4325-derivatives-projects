# Project 2: Volatility Forecasting & Value-at-Risk

**Excel, VBA, Solver**

## Goal
Forecast the Project 1 portfolio's monthly risk with two volatility models, see which one predicts better, and turn the forecasts into dollar Value-at-Risk.

## What I did
- Built **EWMA** and **GARCH(1,1)** models on a rolling 60-month window and made 12 out-of-sample forecasts for 2025.
- Re-estimated the parameters every month with Excel Solver (lambda for EWMA; omega, alpha and beta for GARCH) and tested how stable they were.
- Compared each model's forecasts to realized risk, including during the April 2025 tariff shock.
- Converted the forecasts into monthly dollar VaR at 97.5% confidence.

## Key results
| Metric | EWMA | GARCH(1,1) |
|---|---|---|
| Total forecast error | 11.42% | **11.10%** |
| Range of monthly forecasts | 3.77%–6.91% | 4.54%–6.01% (more stable) |
| April 2025 tariff shock miss | Under by 1.76% | Off by only **0.09%** |

- Monthly 97.5% VaR peaked in July 2025: about **$641K** under EWMA and **$569K** under GARCH.

![Risk forecasts](images/risk_forecasts.png)

## What I learned
GARCH's pull back toward long-run volatility made its forecasts steadier and better in a shock. EWMA reacted faster but swung more and underestimated risk when it mattered most.

## Excel model
The workbook is not posted because it contains licensed CRSP data from WRDS. Screenshots of the model are available on request.

## Report
See [`report/`](report/).
