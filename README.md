# Option Pricing, Implied Volatility & Greeks Analysis Suite

![Quantitative Finance](https://img.shields.io/badge/Domain-Quantitative%20Finance-blue.svg)
![Python](https://img.shields.io/badge/Language-Python%203.8+-green.svg)

A professional-grade quantitative finance framework designed to compute analytical European option prices, evaluate risk sensitivities (Greeks), and solve for latent Implied Volatility (IV) using standard numeric root-finding techniques. 

This suite provides a dual validation workflow, bridging theoretical modeling using a synthetic **RELIANCE.NS** option chain with real-world empirical analysis of live **NSE NIFTY 50** market snapshots.

---

## 1. Quantitative Framework & Mathematical Foundations

### The Black-Scholes-Merton (BSM) Model
Assuming a non-dividend-paying underlying asset under geometric Brownian motion, the analytical fair values of European Call ($C$) and Put ($P$) options are modeled as:

$$C(S, t) = S_t N(d_1) - K e^{-r(T-t)} N(d_2)$$
$$P(S, t) = K e^{-r(T-t)} N(-d_2) - S_t N(-d_1)$$

Where:
* **$S_t$**: Spot price of the underlying asset
* **$K$**: Strike price
* **$T - t$**: Time to expiration (annualized)
* **$r$**: Risk-free interest rate
* **$\sigma$**: Volatility of the underlying asset
* **$N(\cdot)$**: Cumulative distribution function (CDF) of the standard normal distribution $\mathcal{N}(0, 1)$

The analytical vectors $d_1$ and $d_2$ are configured as:

$$d_1 = \frac{\ln(S_t / K) + \left(r + \frac{\sigma^2}{2}\right)(T-t)}{\sigma \sqrt{T-t}}$$
$$d_2 = d_1 - \sigma \sqrt{T-t}$$

---

### Risk Sensitivities (The Greeks)
To manage structural portfolio risk and formulate delta-neutral trading strategies, we compute the partial derivatives of the option pricing function:

* **Delta ($\Delta$)**: First-order directional exposure relative to underlying asset spot price fluctuations.
  $$\Delta_{\text{Call}} = N(d_1) \in [0, 1]$$
  $$\Delta_{\text{Put}} = N(d_1) - 1 \in [-1, 0]$$

* **Gamma ($\Gamma$)**: Second-order sensitivity of the option price with respect to the spot price (rate of change of Delta).
  $$\Gamma = \frac{N'(d_1)}{S \sigma \sqrt{T-t}}$$

* **Vega ($\mathcal{V}$)**: Sensitivity of option price to changes in underlying volatility (scaled to represent a $1\%$ or $100 \text{ bps}$ shift in $\sigma$).
  $$\mathcal{V} = \frac{S \sqrt{T-t} N'(d_1)}{100}$$

* **Theta ($\Theta$)**: Rate of time decay under the passage of time (annual decay rate scaled down to daily decay).
  $$\Theta_{\text{Call}} = \frac{-\frac{S N'(d_1) \sigma}{2\sqrt{T-t}} - r K e^{-r(T-t)} N(d_2)}{365}$$
  $$\Theta_{\text{Put}} = \frac{-\frac{S N'(d_1) \sigma}{2\sqrt{T-t}} + r K e^{-r(T-t)} N(-d_2)}{365}$$

*(Note: $N'(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}$ corresponds to the standard normal probability density function (PDF).)*

---

### Implied Volatility (IV) Numerical Solver
Because market prices of options are actively quoted while volatility is latent, we solve the inverse problem for $\sigma$:

$$f(\sigma) = f_{\text{BSM}}(\sigma) - C_{\text{Market}} = 0$$

Applying the **Newton-Raphson iteration**, our consecutive approximations converge rapidly using local derivative gradient information (Vega):

$$\sigma_{n+1} = \sigma_n - \frac{f(\sigma_n)}{f'(\sigma_n)} = \sigma_n - \frac{f_{\text{BSM}}(\sigma_n) - C_{\text{Market}}}{\text{Vega}_n}$$

---

## 2. Project Architecture & Workflows

### Part 1: Simulated Option Chain Analysis
- **Objective**: Structural validation of the pricing engine.
- **Process**: Fetches active spot data for `RELIANCE.NS`, defines mathematically consistent synthetic strikes around the spot price, computes clean theoretical option prices, and reconstructs the smooth analytical curves for $\Delta$ and $\Gamma$.

### Part 2: Real-Time Option Chain Analysis
- **Objective**: Empirical assessment of live exchange-traded options.
- **Process**: Cleans raw NSE NIFTY CSV data, pulls live spot index quotes (`^NSEI`), matches expiry tables, computes risk exposures, and displays multi-panel risk dashboards visualizing structural curves across Delta, Gamma, Vega, and Theta.

---

## 3. Technology Stack
* **Python 3.8+**
* **NumPy & SciPy**: Numerical matrix computations and cumulative normal distributions.
* **Pandas**: Data transformation, parsing, and cleaning of irregular raw market structures.
* **Matplotlib**: Vectorized, publication-quality visualizations.
* **yFinance**: Real-time Yahoo Finance API integration for underlying asset spot retrieval.

---

## 4. How To Run

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/option-greeks-suite.git
   cd option-greeks-suite
Install required packages:
pip install -r requirements.txt
Execute the notebook or run your script:
jupyter notebook option_pricing_greeks.ipynb
