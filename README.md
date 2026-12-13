# NIFTY 50 Option Pricing & Greeks Analysis Using Black-Scholes-Merton Model

A Python-based options analysis project exploring the Black-Scholes-Merton (BSM) model, implied volatility and option Greeks, with an application to the NIFTY 50 options market.

The idea behind this project was to understand how theoretical option prices are calculated and, more importantly, how different market variables affect an option's value and risk exposure.

I built this notebook using Python, starting with a simulated option chain and then applying the same framework to an NSE NIFTY option chain snapshot.

## Project Overview

The project is divided into two parts:

**1. Simulated Option Chain Analysis (RELIANCE)**

- Fetches the latest available RELIANCE spot price using Yahoo Finance.
- Generates a synthetic call option chain around the at-the-money strike.
- Calculates theoretical option prices using the Black-Scholes-Merton model.
- Solves for implied volatility using the Newton-Raphson method.
- Calculates Delta, Gamma and Vega.
- Visualises how Delta and Gamma change across different strike prices.

**2. NIFTY 50 Option Chain Analysis**

- Reads an NSE NIFTY option chain snapshot from a CSV file.
- Retrieves the NIFTY 50 spot price using Yahoo Finance.
- Processes both call and put option data.
- Calculates theoretical prices using the BSM model.
- Estimates option Greeks using the market implied volatility available in the dataset.
- Filters options within a 10% range around the spot price.
- Displays analysed option data and visualises Greek sensitivities across strike prices.

## Key Concepts Covered

| Concept | What it measures |
|---|---|
| Black-Scholes-Merton | Theoretical European option pricing |
| Implied Volatility | Volatility implied by an option's market price |
| Delta | Sensitivity to changes in the underlying price |
| Gamma | Sensitivity of Delta to underlying price changes |
| Vega | Sensitivity to changes in implied volatility |
| Theta | Daily time decay of an option's value |

The model also includes separate pricing and Greek calculations for call and put options.

## Tools & Libraries

- Python
- Google Colab
- NumPy
- Pandas
- SciPy
- Matplotlib
- yfinance

## How to Run

The project is designed to run in Google Colab.

1. Open the notebook using the link below.
2. Run the initial setup cell to install the required libraries.
3. Execute the notebook cells in sequence.
4. For Part 2, upload the NIFTY option chain CSV snapshot into the Colab working directory.

**Note:** The second part expects the CSV file to be named `option-chain-ED-NIFTY-15-Dec-2026 (1).csv`. The notebook uses a fixed expiry date and configured risk-free rate, so these inputs should be updated when analysing a different expiry.

## Project Notebook

[Open in Google Colab](https://colab.research.google.com/github/0fasana/bsm/blob/main/NIFTY_BSM_Option_Greeks_Analysis.ipynb)

## What I Learned

Working on this project helped me connect option pricing theory with practical market data.

Some of the key takeaways were:

- Understanding how theoretical option prices differ from observed market prices.
- Seeing how Delta and Gamma behave around at-the-money strikes.
- Understanding the relationship between implied volatility and option premiums.
- Exploring how Theta and Vega represent different dimensions of options risk.
- Getting more comfortable working with financial data, numerical methods and visualisation in Python.

## Limitations

This project is primarily an educational and analytical exercise.

- The BSM implementation assumes European-style options.
- The model uses a constant risk-free rate and volatility for individual calculations.
- The RELIANCE option chain is simulated, not actual exchange-traded option data.
- The NIFTY analysis depends on the uploaded option chain snapshot and the configured model inputs.
- Dividends, transaction costs, bid-ask spreads and early exercise features are not incorporated.

The results should not be treated as live trading signals or investment recommendations.

*An independent project exploring derivatives pricing, quantitative finance and market risk analysis.*
