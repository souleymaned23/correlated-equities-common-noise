# Two Equities Correlated Through Common Noise

**How does a common market factor change correlation, joint probabilities and risk measures?**

This project simulates two equities inspired by Microsoft and NVIDIA, first as independent Black-Scholes assets, then linked by a shared Brownian motion.

🇬🇧 [English notebook](Correlated_Equities_english.ipynb) · 🇫🇷 [Notebook français](Actions_Bruit_Commun_français.ipynb)

*The notebooks focus on the method, the results and their interpretation. The calculation code is not included.*

> **Data:** returns are simulated and option prices are synthetic (Black-Scholes prices with noise). The project tests a method and does not describe the actual stocks.

## Key Results

| Result | Value |
|---|---|
| Theoretical / simulated correlation | 0.6015 / 0.6017 |
| Volatility calibrated by squared error (MSFT / NVDA) | 27.2% / 62.2% |
| Variance reduction with antithetic variates, at equal cost | 93.4% |

**Separating volatility and correlation effects** on $P(S^{MSFT}_1>3S^{NVDA}_1)$:

| Setting | Probability |
|---|---|
| Independent, original volatilities | 12.07% |
| Independent, effective volatilities | 1.32% |
| Common noise | 0.03% |

**Main takeaway:** most of the change comes from lower effective volatility, not from correlation alone.

![Correlation created by the common noise](images/05_correlation.png)

## Model

$$
\frac{dS^i_t}{S^i_t}=\mu_i\,dt+0.4\,\sigma_i\,dW^i_t+0.6\,\sigma_C\,dW^0_t
$$

$$
\rho=\frac{(0.6\,\sigma_C)^2}{\tilde\sigma_M\,\tilde\sigma_N},\qquad \tilde\sigma_i=\sqrt{(0.4\sigma_i)^2+(0.6\sigma_C)^2}
$$

## Methodology

1. Volatility calibration by squared-error minimisation and by Vega regression
2. Euler simulation with 50,000 scenarios, and exact analysis of its bias
3. Common noise model, with closed-form correlation
4. Separation of the volatility and correlation effects
5. Antithetic variates, VaR and CVaR

## Limitations

- The data are synthetic and contain no real volatility smile.
- Drift cannot be estimated reliably from one year of returns, which strongly affects VaR and CVaR.

## Skills Demonstrated

Equity derivatives · Black-Scholes · Volatility calibration · Correlation and factor models · Monte Carlo · Variance reduction · VaR and CVaR

## Technologies

Python · NumPy · Pandas · SciPy · Matplotlib · Seaborn

## Résumé en français

Simulation de deux actions reliées par un brownien commun, à partir de données synthétiques. La corrélation simulée (0,6017) confirme la formule théorique (0,6015). L'étude sépare l'effet de la volatilité de celui de la corrélation et montre que le premier explique l'essentiel de la baisse de la probabilité jointe.

## Author

**Souleymane Diabate**

MSc Probability and Finance (El Karoui)

Sorbonne Université
