# NASDAQ-100 vs. Gold: Returns and Risk Analysis

## Project Overview

This project compares the historical returns and risks of the NASDAQ-100 and gold from January 2010 to October 2026, with a focus on their performance during market downturns.

## Research Motivation

I majored in Economics and minored in Business Administration in college. As someone who recently started investing in the Chinese stock market, I became interested in the U.S. stock market and its influence on global markets.

I often see discussions about investing in the NASDAQ-100 for long-term growth. At the same time, I have concerns about market risk and want to understand whether gold can provide some protection when the stock market goes down.

## Research Question

How do the returns and risks of the NASDAQ-100 and gold compare from January 2010 to October 2026, especially during market downturns?

## Hypotheses

- H1: The NASDAQ-100 has higher long-term returns than gold.
- H2: Gold has lower overall volatility.
- H3: Gold performs better on average during market downturns.

## Data Sources

- NASDAQ-100: Federal Reserve Economic Data (FRED)
- Gold: World Bank Commodity Markets Data
- S&P 500: Robert Shiller's Historical Stock Market Data
- Time period: January 2010 – October 2026
- Frequency: Monthly average prices
- Sample size: 202 monthly price observations and 201 monthly return observations

## Data Availability

The original datasets can be downloaded from the following sources:

- [NASDAQ-100 – FRED](https://fred.stlouisfed.org/series/NASDAQ100)
- [Gold – World Bank](https://www.worldbank.org/en/research/commodity-markets)
- [S&P 500 – Robert Shiller](https://www.econ.yale.edu/~shiller/data.htm)

For the NASDAQ-100 data, select Monthly frequency and Average aggregation before downloading the CSV file.

For gold, download the historical monthly commodity prices workbook from the World Bank.

The raw datasets are not included in this repository due to data licensing considerations.

Place the downloaded datasets in a folder named `data` using the following filenames:

- `NASDAQ100.csv`
- `CMO-Historical-Data-Monthly.xlsx`
- `ie_data.xls`

## Methodology

- Historical performance: Compare price growth using January 2010 as the starting point (100).
- Descriptive statistics: Compare average monthly returns and volatility.
- Maximum drawdown: Measure the largest percentage decline from a previous peak.
- Investment value comparison: Compare asset values and dollar losses using the same initial investment.
- Market downturn analysis: Compare average returns under different market conditions.
- Correlation analysis: Examine how the two assets move in relation to each other.

Market downturns are defined as months with negative S&P 500 returns.

## Key Findings

### Returns and Risk

| Indicator | NASDAQ-100 | Gold |
|---|---:|---:|
| Average monthly return | 1.48% | 0.71% |
| Monthly volatility | 4.04% | 3.61% |
| Worst monthly return | -15.72% | -7.83% |
| Best monthly return | 12.25% | 11.82% |
| Maximum drawdown | -30.95% | -39.28% |

The NASDAQ-100 had stronger long-term growth and higher monthly volatility. Gold experienced smaller monthly fluctuations, yet its maximum drawdown was 8.33 percentage points larger.

### Performance During Market Downturns

| Market Condition | Months | NASDAQ-100 | Gold |
|---|---:|---:|---:|
| Downturn months | 63 | -2.61% | 0.79% |
| Non-downturn months | 138 | 3.34% | 0.68% |

The values in this table represent average monthly returns.

Gold's average return remained relatively stable across the two market conditions. The NASDAQ-100 performed much better when the stock market was rising or unchanged and experienced larger losses when the market declined.

### Correlation

| Market Condition | Correlation |
|---|---:|
| Overall | 0.015 |
| Downturn months | -0.131 |
| Non-downturn months | 0.128 |

The overall correlation was close to zero, meaning that the monthly returns of the two assets had almost no linear relationship during the study period.

The descriptive results support all three hypotheses.

## Investment Value Comparison

To make the results easier to understand, I assumed an initial investment of $1 million in each asset in January 2010 and held both investments until October 2026 without adding or withdrawing money.

| Indicator | NASDAQ-100 | Gold |
|---|---:|---:|
| Initial investment | $1,000,000 | $1,000,000 |
| Final investment value | $16,213,597 | $3,671,735 |
| Cumulative price growth | 1,521.36% | 267.17% |
| Maximum drawdown | -30.95% | -39.28% |
| Maximum dollar drawdown | $2,715,793 | $847,048 |

One result that surprised me was the difference between percentage losses and dollar losses. Gold had a larger percentage drawdown, while the maximum dollar drawdown of the NASDAQ-100 was more than three times that of gold.

At the end of the study period, the NASDAQ-100 investment was worth approximately 4.42 times as much as the gold investment.

## Practical Implications

I think the NASDAQ-100 has a clear advantage in long-term asset growth based on the period studied. An investor who held only gold during this period would have missed out on a large amount of potential growth.

However, investors also need to consider whether they can handle large losses along the way. In the $1 million investment example, the NASDAQ-100 experienced a decline of approximately $2.72 million from a previous peak. A decline of this size could make it difficult for an individual investor to continue holding the investment, even when the remaining asset value is still above the initial investment.

I also think the risk of investing in gold deserves more attention. Its maximum percentage drawdown reached 39.28%, and the drawdown chart shows that gold remained below a previous peak for several years. Investors who buy gold at a high price may need to wait a long time to recover their losses.

The main advantage I see in gold is its performance during stock market downturns. Its average monthly return changed very little between the two market conditions, and its overall correlation with the NASDAQ-100 was close to zero.

For this reason, I think adding gold to a stock portfolio is worth exploring. The most important question for me is how much long-term return an investor would need to give up to reduce potential losses. The best balance will depend on the investor's financial goals and ability to handle risk.

## Limitations

- This study uses monthly average prices, which may not capture large price changes within a month.
- The analysis does not account for dividends, transaction costs, taxes, or inflation.
- The investment values are hypothetical and based on historical price changes.
- Maximum percentage drawdowns and maximum dollar drawdowns may occur at different times.
- Statistical significance has not yet been tested.
- The results may differ if a different starting date or study period is used.

Historical data can help investors understand risk and form expectations about the future. It cannot accurately predict future market performance.

## Future Research

My next step is to compare portfolios with different proportions of the NASDAQ-100 and gold. I want to measure how adding gold changes long-term returns, volatility, and maximum drawdown.

I would also like to include other factors, such as interest rates and inflation, and explore regression analysis to better understand what drives the performance of both assets.

## Tools and Skills

- Python
- Pandas
- NumPy
- Matplotlib
- Data cleaning and merging
- Descriptive statistics
- Financial data analysis
- Data visualization

## How to Run

1. Download this repository.
2. Download the three datasets from the sources listed above.
3. Create a folder named `data` and place the datasets inside.
4. Install the required Python libraries:

   `pip install -r requirements.txt`

5. Open the notebook in Jupyter Notebook or Google Colab.
6. If using Google Colab, upload the datasets to the `data` folder in the runtime environment.
7. Run all cells in order.

## Project Status

Ongoing research project.
