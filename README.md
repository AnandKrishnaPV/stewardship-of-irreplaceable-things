# On the Underwriting of Irreplaceable Things
### *Extreme Value, Crisis Clustering & the Cost of Stewardship in the City of London*

A quantitative underwriting and Solvency II capital study for a **£185M Lloyd's of London Specie & Heritage book** across five desks:
- Mayfair Horology Vaults (£45M)
- Bonded Bordeaux & Whisky Casks (£35M)
- Coachbuilt Classic Motorcars (£50M)
- Belgravia & Estate Fine Art (£38M)
- Bespoke Jewellery & Purdey Arms (£17M)

## Methodology & Research Foundations
- **Pickands (1975)** (*The Annals of Statistics*) — Mean-Excess threshold diagnostics and Maximum Likelihood GPD tail estimation.
- **Scollnik (2007)** (*Scandinavian Actuarial Journal*) — Spliced Lognormal–GPD severity modelling.
- **Embrechts, McNeil & Straumann (2002)** (*Risk Management: Value at Risk and Beyond*) — 50,000-year Monte Carlo comparing Gaussian, Student-*t*, and Survival Clayton copulas calibrated to identical Kendall's $\tau$ ($0.234$).
- **Wang (2000)** (*Journal of Risk and Insurance*) — Wang distortion transform pricing for a 3-layer Excess-of-Loss (XoL) reinsurance tower, paired with Euler Co-TVaR tail capital allocation.

## Key Findings
- **Tail Dependence Gap:** At identical ~£4.80M expected annual loss, 1-in-200 VaR rises from **£41.27M** (Gaussian) to **£49.87M** (Student-*t*) and **£53.20M** (Survival Clayton).
- **XoL Capital Relief:** A 3-layer XoL tower above £5M reduces Solvency II SCR by **94.1%–95.4%** (Net SCR **£2.13M–£2.24M**).
- **Euler Co-TVaR Concentration:** Coachbuilt Classic Motorcars (**29.4%**), Mayfair Horology (**28.9%**), and Belgravia Fine Art (**21.3%**) drive **~80%** of 99.5% tail capital.

## Report, Research Brief & Notebook
- **Executive Research Brief (PDF):** [`stewardship_research_brief.pdf`](stewardship_research_brief.pdf)
- **Full Project Report:** [`REPORT.md`](REPORT.md) (with methodology, tables, and conclusions)
- **Interactive Notebook:** [`lloyds_specie_underwriting_engine.ipynb`](lloyds_specie_underwriting_engine.ipynb)
- **Landscape Plates (300 DPI):** [`figures/plate_1_evt_calibration.png`](figures/plate_1_evt_calibration.png) · [`figures/plate_2_underwriting_dashboard.png`](figures/plate_2_underwriting_dashboard.png)

![Plate II — Capital & Tail-Risk Study](figures/plate_2_underwriting_dashboard.png)
