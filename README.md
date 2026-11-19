# A Diagnostic Framework for Cryptocurrency Market Anomalies

**Unsupervised clustering of microstructure behaviors and behavioral typologies in Philippine digital platforms**

Undergraduate capstone — *Bachelor of Science in Data Science*, University of Asia and the Pacific
Author: **Alfonso L. Enriquez** · May 2026

---

## Overview

Filipino retail investors using digital wallets like **GCash** and **Maya** face high cryptocurrency volatility without structured tools to interpret it. Most existing work prioritizes opaque price-prediction models over behavioral regime characterization. This study builds a **diagnostic framework** — not a predictor — that detects, categorizes, and explains structural anomalies across four cryptocurrencies spanning two market tiers:

| Tier | Assets | Hypothesized Driver |
|------|--------|---------------------|
| **Institutional** | Bitcoin (BTC), Ethereum (ETH) | Macroeconomic shocks (FOMC, CPI, ETF flows) |
| **Retail** | Dogecoin (DOGE), Shiba Inu (SHIB) | Sentiment, social media, speculative pumps |

The pipeline follows the **CRISP-DM** lifecycle over 1,492 daily observations per asset (2022–2026).

## Headline Findings

- **59–84 validated anomalies** per asset using Robust Z-score detection
- **12 distinct market regimes** (four per asset group) from clustering all trading days: K-Means, Ward hierarchical, and GMM were compared on Silhouette, Calinski-Harabasz, and Davies-Bouldin, selecting **K-Means for BTC and ETH** and **Ward for DOGE + SHIB**
- **Statistically significant inverse Weekend Effect** for BTC (*p* = 0.0001) and ETH (*p* = 0.0069) — institutional anomalies cluster on weekdays
- **Payday** and **Holiday** flags showed **no** significant impact (preregistered hypothesis falsified)
- **36.4%** of anomalies aligned with documented macroeconomic or crypto-specific calendar events
- Diagnostic logistic-regression classifiers achieved **87–92%** test accuracy in recovering the unsupervised regime labels
- Central contribution: empirical evidence for a **two-tier generative process** separating institutional from retail crypto markets

## Repository Structure

```
crypto-regime-anomaly-detection/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/                               CRISP-DM pipeline, in order
│   ├── 01_Data_Pipeline_and_Cleaning.ipynb
│   ├── 02_OHLC_Visualization.ipynb
│   ├── 03_Asset_Analysis_DOGE_SHIB.ipynb
│   ├── 04_Modeling_Clustering.ipynb
│   ├── 04b_Supplementary_EDA.ipynb
│   ├── 05_Diagnostic_Classification.ipynb
│   ├── 06_Post_Modeling_EDA.ipynb
│   ├── 07_Calendar_Mapping.ipynb
│   └── 09_Investor_Insights.ipynb
├── data/
│   ├── raw/                                 Yearly CoinMarketCap pulls (2022–2026)
│   └── processed/                           Cleaned, engineered, and final-regime tables
└── figures/                                 All paper-ready PNGs
```

## Methodology — Notebook Map

| # | Notebook | CRISP-DM Phase | Purpose |
|---|----------|----------------|---------|
| 01 | Data Pipeline & Cleaning | Data Preparation | Consolidate five years of per-asset CoinMarketCap CSVs into unified panels |
| 02 | OHLC Visualization | Data Understanding | Feature engineering, Robust Z-score anomaly flags (\|Z\| > 3 and p < 0.05), four-panel price time series |
| 03 | Asset Analysis (DOGE / SHIB) | Data Understanding | Retail-tier asset characterization; chi-squared / Fisher exact tests of Weekend, Payday, and Holiday flags against anomaly occurrence, per asset |
| 04 | Modeling & Clustering | Modeling | RobustScaler + PCA (Kaiser criterion, 8 features to 3 components); K-Means vs Ward vs GMM compared at K=2 to 6; final K=4 regimes and anomaly-filtered driver matrix |
| 04b | Supplementary EDA | Data Understanding | Panel-requested additions: descriptive stats, correlation matrix, return distributions |
| 05 | Diagnostic Classification | Modeling | Post-hoc logistic regression to explain unsupervised regime labels |
| 06 | Post-Modeling EDA | Evaluation | Anomaly direction, magnitude, contagion, and temporal clustering |
| 07 | Calendar Mapping | Evaluation | Map anomalies to FOMC / CPI / crypto events within a ±3 day window; permutation test of the match rate |
| 09 | Investor Insights | Deployment | Regime vocabulary and tail-risk context for retail investors |

## Reproducibility

### Environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Tested with Python 3.11+.

### Running the notebooks

The notebooks were authored with **flat-directory paths** (e.g. `pd.read_csv("Bitcoin_Combined_Cleaned.csv")`). To re-execute them as-is, either:

1. **Run from the data folder** — launch Jupyter from `data/processed/` and open notebooks via the file browser, or
2. **Copy data alongside notebooks** — `cp data/processed/*.csv notebooks/` (one-time), or
3. **Adjust the working directory** in each notebook's first cell:
   ```python
   import os; os.chdir("../data/processed")
   ```

Run the notebooks in numerical order (01 → 02 → 03 → 04 → 04b → 05 → 06 → 07 → 09); each downstream notebook consumes outputs written by an upstream one.

### Data provenance

Raw daily OHLCV data was downloaded from **CoinMarketCap** historical exports, one CSV per asset per calendar year, for **Jan 2022 – Jan 2026**. All raw files are included under `data/raw/` for full reproducibility.
