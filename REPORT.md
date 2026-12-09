# On the Underwriting of Irreplaceable Things
### *Project Report: Extreme Value, Crisis Clustering & the Cost of Stewardship in the City of London*

---

## 1. Executive Summary
In the City of London, **Lloyd’s of London** syndicates underwrite physical assets that cannot be replaced with cash alone: Mayfair horology vaults, bonded Bordeaux and rare Scotch whisky casks, coachbuilt classic British motorcars, Belgravia fine art, and bespoke sporting arms.

Standard Gaussian risk models systematically underprice these books because they ignore **heavy-tailed single losses** and **crisis clustering** across underwriting desks. This study constructs a complete, end-to-end **£185.0M Specie & Heritage underwriting model** grounded in four landmark actuarial and financial-economics papers, demonstrating how threshold calibration, tail-dependent copulas, Wang distortion pricing, and Euler capital allocation reshape underwriting decisions.

![Plate II — Capital & Tail-Risk Study](figures/plate_2_underwriting_dashboard.png)

---

## 2. Portfolio Specification (£185.0M Total Sum Insured)

| Underwriting Desk | Total Sum Insured (£M) | Poisson Freq. ($\lambda$) | EVT Threshold $u$ (£M) | GPD Shape ($\xi$) | Tail Prob. ($p_{\text{tail}}$) | Market GWP (£M) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Mayfair Horology Vaults | 45.0 | 2.4 | 1.2 | 0.42 | 0.09 | 1.15 |
| Bonded Bordeaux & Whisky Casks | 35.0 | 1.8 | 0.8 | 0.35 | 0.07 | 0.72 |
| Coachbuilt Classic Motorcars | 50.0 | 3.1 | 1.5 | 0.38 | 0.08 | 1.45 |
| Belgravia & Estate Fine Art | 38.0 | 1.5 | 1.0 | 0.46 | 0.10 | 0.98 |
| Bespoke Jewellery & Purdey | 17.0 | 2.0 | 0.6 | 0.32 | 0.08 | 0.52 |
| **Total Syndicate Book** | **185.0** | — | — | — | — | **4.82** |

---

## 3. Methodology & Research Foundations

1. **Threshold Calibration & Spliced Severity (*Pickands 1975; Scollnik 2007*):**  
   Routine attritional claims follow a truncated Lognormal body up to threshold $u$, whilst extreme losses above $u$ follow a Generalised Pareto Distribution (GPD) capped at desk TSI. Using a 25-year synthetic bordereau for *Mayfair Horology* (600 claims), Pickands’ Mean-Excess diagnostic confirms the £1.2M threshold, and Maximum Likelihood Estimation recovers $\hat{\xi} = 0.485$, $\hat{\beta} = 1.261$.

   ![Plate I — EVT Calibration & Tail Survival](figures/plate_1_evt_calibration.png)

2. **Crisis Clustering via Calibrated Copulas (*Embrechts, McNeil & Straumann 2002*):**  
   To isolate pure upper-tail clustering across 50,000 simulated years, all three copulas (**Gaussian**, **Student-$t$ ($\text{df}=3$)**, and **Survival Clayton**) are calibrated to the same average Kendall’s $\tau = 0.234$ ($\theta = 0.612$, upper-tail dependence $\lambda_U = 0.322$).

3. **Excess-of-Loss (XoL) Reinsurance & Wang Distortion Pricing (*Wang 2000*):**  
   A three-layer Aggregate XoL tower (`10 xs 5`, `20 xs 15`, `45 xs 35`) is priced via both 12% Cost-of-Capital on TVaR and the **Wang Transform** ($a = 0.45$):
   $$P_{\text{Wang}} = \int_0^{\text{Limit}} \Phi\Big(\Phi^{-1}(S_{\text{layer}}(x)) + a\Big)\,dx$$

4. **Euler / Co-TVaR Capital Allocation:**  
   The syndicate’s 99.5% Tail Value-at-Risk is decomposed additively across the five desks via $\text{Co-TVaR}_j = \mathbb{E}[L_j \mid L_{\text{total}} \ge \text{VaR}_{99.5\%}]$.

---

## 4. Quantitative Results

### Gross Portfolio Risk Across Copula Regimes (50,000 Years)
| Copula Regime | Expected Loss (£M) | Std Dev (£M) | 95% VaR (£M) | 99.5% VaR [1-in-200] (£M) | 99.5% TVaR (£M) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Gaussian Copula | 4.79 | 6.52 | 16.04 | 41.27 | 54.35 |
| Student-$t$ Copula ($\text{df}=3$) | 4.82 | 7.75 | 16.13 | 49.87 | 74.48 |
| Survival Clayton ($\theta=0.61$) | 4.78 | 8.42 | 16.66 | 53.20 | 82.54 |

### Reinsurance Tower & Solvency II Capital Relief (Student-$t$)
| Layer | Pure EL (£M) | CoC Price (£M) | Wang Price (£M) | Wang RoL (%) | Attach Prob. (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Layer 1 (`10 xs 5`) | 1.255 | 2.304 | 2.374 | 23.74% | 26.57% |
| Layer 2 (`20 xs 15`) | 0.502 | 2.841 | 1.289 | 6.44% | 5.69% |
| Layer 3 (`45 xs 35`) | 0.191 | 3.938 | 0.642 | 1.43% | 1.05% |

- **Capital Relief:** Ceding losses above £5.0M reduces Solvency II SCR by **94.1%–95.4%** (Net SCR falls from **£36.49M–£48.42M** to **£2.13M–£2.24M**).
- **Euler Co-TVaR Concentration:** **Coachbuilt Classic Motorcars (29.41%)**, **Mayfair Horology Vaults (28.92%)**, and **Belgravia & Estate Fine Art (21.28%)** drive **~79.6%** of the syndicate’s 99.5% tail capital.

---

## 5. Conclusions & Underwriting Takeaways
1. **Gaussian models understate 1-in-200-year risk by £8M–£12M** on a £185M specie book, even when expected annual loss (~£4.80M) and rank correlation ($\tau = 0.234$) are held constant.
2. **A 3-layer XoL tower cuts Net SCR by ~95%**, protecting the syndicate’s solvency against clustered vault heists, warehouse fires, or flooding.
3. **Commercial pricing reality check:** At **£4.82M** GWP, paying **£4.30M** (Student-$t$ Wang price) for full XoL cover plus **28%** Lloyd’s brokerage and expenses produces an expected net loss (**-£3.70M**). To achieve positive risk-adjusted return, the syndicate must either **re-rate the three tail-heavy desks upward** or **raise the XoL retention above £5M**.

---

## References
- **Pickands, J. (1975).** *Statistical Inference Using Extreme Order Statistics*. The Annals of Statistics, 3(1), 119–131.
- **Scollnik, D. P. M. (2007).** *On composite lognormal-Pareto models*. Scandinavian Actuarial Journal, 2007(1), 20–33.
- **Embrechts, P., McNeil, A. J., & Straumann, D. (2002).** *Correlation and Dependence in Risk Management: Properties and Pitfalls*. In *Risk Management: Value at Risk and Beyond*, Cambridge University Press.
- **Wang, S. S. (2000).** *A Class of Distortion Operators for Pricing Financial and Insurance Risks*. Journal of Risk and Insurance, 67(1), 15–36.
