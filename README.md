NIFTY Option Pricing & Greeks (Black-Scholes-Merton)

A from-scratch Python implementation of the Black-Scholes-Merton (BSM) model: European option pricing, Greeks (delta, gamma, vega, theta) and a Newton-Raphson implied volatility solver. The model is first checked on a synthetic option chain, then applied to a real NSE NIFTY 50 option chain with expiry 15-Dec-2026.

Open In Colab

What is in the notebook
Section	What it does
Core engine	BlackScholesModel class (call and put price, delta, gamma, vega, theta) and implied_volatility() (Newton-Raphson)
Part 1: Validation	Builds a synthetic RELIANCE.NS call chain from BSM at a known 18% volatility, then checks that the solver recovers it
Part 2: NIFTY snapshot	Loads an NSE option chain CSV, cleans it, and computes BSM prices and Greeks for calls and puts using NSE-reported IV. Shows tables and Greek curves across strikes

Greek conventions

Greek	Unit
Delta	Change in option price per 1 unit change in spot
Gamma	Change in delta per 1 unit change in spot
Vega	Change in option price per 1 percentage point change in volatility
Theta	Change in option price per calendar day (INR/day)
Results
Part 1: solver validation

Synthetic call chain on RELIANCE.NS (spot ₹1,284.70, 11 strikes from 1,180 to 1,380, 15 days to expiry, r = 6.5%), priced at a true volatility of 18%.

	Result
True volatility	18.00%
Recovered implied volatility, all 11 strikes	17.98% to 18.02%

Part 1: delta and gamma

The prices come from the same model, so this confirms the solver works. It does not test the model against market data.

Part 2: NIFTY option chain snapshot

Inputs: NIFTY spot ₹25,921.80, 1 day to expiry (T = 0.0027 years), risk-free rate 6.75%, volatility taken from the NSE CSV for each strike. Outputs shown in the notebook were generated on 13-Dec-2026.

Part 2: Greeks across strikes

What the output shows:

Delta steps from about 1 (deep in-the-money calls) to about 0 across the money, with put delta mirroring it from 0 to about -1.
Gamma and vega peak sharply at the strikes closest to spot. With only 1 day to expiry, gamma is concentrated in a narrow band around spot.
Theta is most negative at the money for both calls and puts.
Volatility is not flat across strikes. NSE-reported put IV falls from 36.78% at strike 23,350 to 31.64% at strike 23,800 as strikes move toward the money.
How to run
Open the notebook in Colab (badge above), or clone the repo and run it in Jupyter.
Add the option chain CSV to the notebook's working directory. The notebook looks for this exact file name: option-chain-ED-NIFTY-15-Dec-2026 (1).csv
Run all cells.

Dependencies: numpy, pandas, scipy, matplotlib, yfinance (the first cell installs them).

Things to know when reading the results
Part 1 is circular by design. Prices are generated from BSM, so recovering the input volatility only validates the solver.
Part 2 uses NSE's IV column, not the solver. The implied volatility solver is only exercised in Part 1.
The tables show the first 10 strikes of the ±10% window around spot. That means deep in-the-money calls and far out-of-the-money puts (strikes 23,350 to 23,800), not the at-the-money strikes. The charts cover the full chain.
Strikes with no NSE IV use a 15% placeholder. Those rows show 0.00% market IV, delta 1.000 and vega 0.000 in the call table, and they cause the small spikes in the charts away from spot. Their Greeks are not meaningful.
Model prices and last traded prices differ at these strikes. For example, the 23,350 call has LTP ₹2,689.15 against a BSM price of ₹2,576.22, and puts at 23,350 to 23,800 trade at ₹0.90 to ₹1.20 against BSM prices of ₹0.00. Likely causes are stale last-traded prices in illiquid strikes and minimum tick prices. This was not investigated further.
Results depend on the day you run it. Spot is the latest ^NSEI close from Yahoo Finance and days to expiry come from the system clock, so re-running changes the numbers. If the notebook is run on or after the expiry date, it falls back to a 10-day window and the output is not meaningful. The outputs saved in the notebook are from 13-Dec-2026.
Simplifications: no dividend yield, constant risk-free rate, LTP rather than bid-ask mid, no automated tests. BSM assumes European exercise, which matches NIFTY index options.
Next steps
Compute implied volatility from market prices (bid-ask mid) instead of using NSE's IV column
Plot the implied volatility smile
Put-call parity checks and a binomial or Monte Carlo cross-check
Portfolio-level Greeks and a delta-hedging simulation
Disclaimer

Educational project. Not investment advice.
