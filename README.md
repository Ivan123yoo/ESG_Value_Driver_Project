
# ESG Value Driver Project

### Linking Sustainability Performance to Financial Valuation

**Author:** Ivan Sarandev
**Date:** November 2025

---

## Overview

This project explores whether strong ESG performance contributes to higher market valuation and profitability among FTSE-listed Energy, Utility, and Industrial companies.
The analysis uses a blend of financial metrics (sourced via Yahoo Finance) and publicly available ESG scores to examine how sustainability initiatives translate into tangible financial value.

---

## Methodology

* **Data Collection:**

  * Financial data (PE, ROE, Beta, Debt/Equity, EV/EBITDA) retrieved using the `yfinance` Python library.
  * ESG pillar scores (Environmental, Social, Governance) compiled from publicly available sources and normalized.
* **Analysis Tools:**

  * Python (Pandas, Matplotlib, Seaborn)
  * Google Colab for computation and plotting
  * Google Drive for data management
* **Scope:**
  Focused on a mix of Oil & Gas majors, Renewable Energy leaders, and Utility firms listed in the FTSE or major exchanges.

---

## Data Files

All datasets are located in the `data/` directory.

* `ftse_financials.csv` – raw financial metrics
* `ftse_esg.csv` – ESG pillar data
* `merged.csv` – combined dataset for analysis

---

## Results & Visualizations

### Correlation Matrix: ESG and Financial Metrics

**File:** `/figures/correlation_heatmap.png`
![Correlation Heatmap](figures/correlation_heatmap.png)

This matrix highlights how financial health indicators relate to ESG performance.
A strong positive relationship appears between ESG scores and both **Debt-to-Equity** and **Beta**, suggesting that firms with robust ESG practices maintain lower leverage and experience reduced market volatility.

---

### ESG Score vs EV/EBITDA – FTSE Energy & Utilities

**File:** `/figures/esg_vs_ebitda.png`
![ESG vs EV/EBITDA](figures/esg_vs_ebitda.png)

This scatterplot shows a moderate positive trend between ESG scores and **EV/EBITDA** ratios.
The finding implies that companies with higher sustainability ratings may be rewarded by investors with higher valuation multiples — a potential **“ESG premium”** that aligns with long-term capital market trends.

---

### Average ESG Score by Sector

**File:** `/figures/esg_by_sector.png`
![ESG by Sector](figures/esg_by_sector.png)

This bar chart visualizes how ESG performance varies by sector.
Utilities and Renewable firms clearly lead, while traditional Energy companies trail behind — a signal of the ongoing **energy transition gap**.
The contrast reinforces how sustainability efforts are increasingly reflected in reputation, investor perception, and potentially cost of capital.

---

## Key Takeaways

* ESG performance correlates positively with valuation (EV/EBITDA) and financial stability (lower Debt-to-Equity).
* Governance and Environmental pillars show the strongest association with profitability and risk control.
* Sector disparities indicate a persistent “transition premium” favoring renewables and utilities.

These insights collectively support the argument that **ESG is not just ethical — it’s economically strategic**.

---

## Implications

For investors, consultants, and analysts, this data suggests that ESG integration can serve as both a **risk mitigation** and **value creation** mechanism.
The findings provide a foundation for deeper studies into capital allocation strategies, portfolio diversification, and long-term sustainable finance models.

---

## Tools & Libraries

* Python 3.12
* Pandas, Seaborn, Matplotlib
* yFinance API
* Google Colab + Drive integration

---

## Future Development

* Extend dataset to 30+ FTSE companies for regression-level analysis
* Add time-series comparison to evaluate post-2020 ESG trends
* Integrate MSCI or Refinitiv ESG datasets for validation

---

**© 2025 Ivan Sarandev – Data Science & Environmental Sustainability Portfolio**
