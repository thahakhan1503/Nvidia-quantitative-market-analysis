# NVIDIA vs the Market: Return, Risk and Drawdown (2019–2026)

How good was NVIDIA as an investment, and how risky was it, compared with the whole US market (S&P 500) and its own industry (PHLX Semiconductor Index, SOX)? Daily prices from 2 January 2019 to 21 December 2026.

## Key findings

- **NVIDIA turned $1 into $42.05**, against $8.69 for the semiconductor index and $2.93 for the S&P 500. Its annualised log return was 47.0%, more than three times the market's 13.5%.
- **That return came with far more pain.** NVIDIA's volatility (51.6%) was more than 2.5 times the S&P's (19.6%), and its worst fall from a peak was −66.3% (14 October 2022): a buyer at the late-2021 high lost two-thirds of their money within a year.
- **Even after adjusting for risk, NVIDIA still came out ahead.** Its Sharpe ratio was 0.86, against 0.62 for SOX and 0.55 for the S&P 500, using the 3-month US Treasury bill as the risk-free rate.
- **NVIDIA amplifies the market.** Its beta of 1.86 means that, on average, a 1% move in the S&P 500 came with a 1.86% move in NVIDIA in the same direction.
- **The single biggest day was about one person, not the business.** NVIDIA's best day since 2019 was +31.5% on 23 November 2026, when the board reinstated Jensen Huang as CEO 11 days after his resignation. That is key-person risk showing up directly in the price.

## Results

| | Annual return (log) | Volatility | Sharpe (rf = 0) | Sharpe (rf = T-bill) | Max drawdown | Beta vs S&P 500 |
|---|---|---|---|---|---|---|
| NVIDIA | 47.0% | 51.6% | 0.91 | **0.86** | −66.3% (14 Oct 2022) | 1.86 |
| SOX index | 27.2% | 39.4% | 0.69 | 0.62 | −46.5% (14 Oct 2022) | 1.62 |
| S&P 500 | 13.5% | 19.6% | 0.69 | 0.55 | −33.9% (23 Mar 2020) | 1.00 |

Average risk-free rate over the period: 2.71% a year.

**Including the risk-free rate matters most for calm assets.** Subtracting the same rate lowers every asset's Sharpe ratio by rf ÷ volatility, so the S&P 500 lost the most (0.69 → 0.55) and NVIDIA the least (0.91 → 0.86). Ignoring the risk-free rate flatters low-volatility investments.

### Growth of $1 invested in January 2019
![Growth of $1](growth.png)

### Drawdown from previous peak
![Drawdowns](drawdown.png)

### 63-day rolling volatility
![Rolling volatility](rolling_vol.png)

Risk is not constant. NVIDIA's 3-month volatility peaked above 90% in the March 2020 COVID crash, stayed high through the 2022 sell-off, spiked again in 2025, and climbed back above 80% in late 2026 during the CEO crisis.

## Method

| Measure | Definition |
|---|---|
| Daily return | Log return: ln(P_t / P_t−1). Log returns add up over time, so the total return is their sum |
| Annual return | Mean daily log return × 252 trading days |
| Volatility | Standard deviation of daily returns × √252. Risk grows with the square root of time because daily moves partly cancel out |
| Sharpe ratio | Annualised excess return ÷ annualised volatility of excess returns. Excess return = daily return − daily risk-free return (3-month T-bill, Yahoo ticker ^IRX) |
| Max drawdown | Worst value of P_t ÷ (highest price up to t) − 1 |
| Beta | cov(asset, S&P 500) ÷ var(S&P 500), on daily returns |
| Rolling volatility | Volatility over a moving 63-trading-day (about 3-month) window |

**Checks:** The Sharpe ratio was calculated two ways: from excess returns day by day, and from the annual return minus the average risk-free rate. Both agreed to three decimal places. The end date is fixed, so every number reproduces exactly.

## Limitations

- **Past returns do not predict future returns.** 2019–2026 includes an exceptional AI-driven boom for NVIDIA.
- **One extreme day moves the averages.** The +31.5% day on 23 November 2026 alone adds about 3.4 percentage points to NVIDIA's annualised return.
- **The indices exclude dividends.** S&P 500 and SOX are price indices, so their returns are understated by roughly their dividend yield (about 1–2% a year for the S&P 500). NVIDIA's prices are dividend-adjusted.
- **Annual returns are log returns.** The equivalent compound growth rates are higher: about 60% a year for NVIDIA, 31% for SOX and 14% for the S&P 500.
- **Volatility treats gains and losses the same.** Measures that only penalise losses (downside deviation, the Sortino ratio) would give a different ranking.
- **Beta is not constant.** It was estimated over the whole period; a rolling beta would show how NVIDIA's sensitivity to the market changed.

## How to run

Open `quant_market_analysis.ipynb` in Google Colab and select **Runtime → Run all**. Data is downloaded from Yahoo Finance with `yfinance`; the dates are fixed in the download cell.

Tools: Python, pandas, NumPy, matplotlib, yfinance.
