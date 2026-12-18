# danish-inflation-salience-pilot
Behavioral household finance pilot (2005–2026) using Statistics Denmark StatBank API (FORV1 &amp; PRIS111), Newey-West HAC, and Jordà Local Projections.
# Inflation Salience and Household Coping Intentions in Denmark (2005–2026)

Public-data empirical pilot supporting a **2027 PhD proposal** in Behavioral Household Finance in Denmark.

## Overview
Tests whether Danish households adjust **precautionary saving** and **major purchase intentions** more strongly to *salient* (food & energy) inflation than to *core* inflation, and tracks dynamic responses over 12 months using:
- **Data:** Statistics Denmark StatBank API (`FORV1` Consumer Expectations & `PRIS111` CPI)
- **Econometrics:** Newey-West HAC regressions (Eq. 1–2), Wald equality tests, and Jordà (2005) Local Projections (Eq. 3)

## Files
- `run_danish_inflation_project.py` — End-to-end API pull, estimation, and plotting script
- `danish_household_inflation_coping_pilot.pdf` — 2-page working note with equations, tables, and discussion
- `fig1_inflation_vs_coping.png` — Time series overview (2005–2026)
- `fig2_irf_coping.png` — 12-month Local Projections IRFs (95% HAC CI)
- `fig3_salience_comparison.png` — Salient vs. core inflation coefficient comparison

## Key Visuals
![Inflation vs Coping](fig1_inflation_vs_coping.png)
![Local Projections IRF](fig2_irf_coping.png)
![Salience Bias Comparison](fig3_salience_comparison.png)<img width="1385" height="590" alt="fig3_salience_comparison" src="https://github.com/user-attachments/assets/0a9e7170-7dd4-4507-a89b-9f6e8af86cc2" />
<img width="1781" height="637" alt="fig2_irf_coping" src="https://github.com/user-attachments/assets/cf4c7245-2c31-485e-8fb1-0652c3cdc55c" />
<img width="1786" height="948" alt="fig1_inflation_vs_coping" src="https://github.com/user-attachments/assets/e9f33b14-54aa-4d17-8e5c-c1b6c371d10f" />
