# NIFTY 50 Option Pricing & Greeks Analysis

A Python-based derivatives analysis project using the **Black-Scholes-Merton (BSM) model** to calculate theoretical option prices and measure options risk through the Greeks.

The project combines a simulated RELIANCE option chain with an NSE NIFTY 50 option chain snapshot to explore how option prices respond to changes in underlying price, volatility and time to expiry.

## What the Project Covers

**1. RELIANCE – Simulated Option Chain**

- Fetches the underlying spot price using Yahoo Finance.
- Generates 11 simulated call options around the at-the-money strike.
- Uses a 15-day maturity, 18% volatility and 6.5% risk-free rate.
- Calculates theoretical option prices.
- Estimates implied volatility using the Newton-Raphson method.
- Analyses Delta, Gamma and Vega across strike prices.

**2. NIFTY 50 – Market Option Chain Analysis**

- Imports an NSE option chain snapshot from the repository.
- Analyses both call and put contracts.
- Calculates theoretical prices using the Black-Scholes-Merton model.
- Uses market implied volatility from the option chain data.
- Calculates all four Greeks: Delta, Gamma, Vega and Theta.
- Filters options within ±10% of the NIFTY spot price.
- Visualises Greek sensitivities across different strike prices.

## Key Model Parameters

| Parameter | RELIANCE Simulation | NIFTY Analysis |
|---|---:|---:|
| Risk-free rate | 6.50% | 6.75% |
| Volatility | 18% | Market IV |
| Option types | Calls | Calls & Puts |
| Maturity | 15 days | Configured expiry |
| Strike range | 11 strikes | ±10% of spot |

## Tools & Libraries

- Python
- Google Colab
- NumPy & Pandas
- SciPy
- Matplotlib
- yfinance

## Visual Analysis

The notebook includes visualisations covering:

- Delta sensitivity across strike prices.
- Gamma concentration around the underlying price.
- Vega exposure to changes in implied volatility.
- Theta and daily time decay for calls and puts.

## Running the Project

1. Open the notebook in Google Colab.
2. Run the setup cells to install the required libraries.
3. Execute the notebook sequentially.
4. The NIFTY option chain CSV is hosted separately in this GitHub repository and loaded by the notebook.

**[Open Notebook in Google Colab](https://colab.research.google.com/github/0fasana/bsm/blob/main/NIFTY_BSM_Option_Greeks_Analysis.ipynb)**

## Limitations

- The RELIANCE option chain is simulated.
- The BSM model assumes European-style options.
- The NIFTY analysis uses a historical option chain snapshot downloaded directly from the NSE India website. It is a point-in-time dataset, not a continuously
  updated live feed.
- Dividends, transaction costs and bid-ask spreads are not incorporated.

This is an educational project and is not intended to generate trading signals.

---



*Derivatives | Quantitative Finance | Risk Analysis | Market Risk*
