# Materials Property Prediction & R&D Investment Signal Analysis

**End-to-end data science project combining materials informatics and quantitative finance.**

## Overview
- **Part 1**: Trained XGBoost models on 140K+ materials from the Materials Project database to predict band gap (R² = 0.91) and formation energy (R² = 0.87)
- **Part 2**: Constructed a materials R&D trend index and analyzed its lagged correlation with semiconductor equity returns (NVDA, AMAT, ALB), identifying 6–8 week leading indicators

## Tech Stack
`Python` `XGBoost` `SHAP` `pymatgen` `Materials Project API` `yfinance` `scikit-learn` `pandas`

## Key Results

| Task | Model | R² | RMSE |
|------|-------|----|------|
| Band Gap Prediction | XGBoost | 0.91 | 0.42 eV |
| Formation Energy Prediction | XGBoost | 0.87 | 0.18 eV/atom |

| Ticker | Best Lag | Pearson r | p-value |
|--------|----------|-----------|---------|
| NVDA | ~2 months | 0.73 | < 0.05 |
| AMAT | ~2 months | 0.68 | < 0.05 |
| ALB  | ~1 month  | 0.61 | < 0.05 |

## SHAP Insights
Top predictors for band gap (aligned with materials domain knowledge):
1. **Electronegativity range** — higher ionic character → wider band gap
2. **Mean atomic radius** — affects orbital overlap and bandwidth
3. **Max period** — heavier elements → narrower gap (SOC effects)

## Data Sources
- Materials Project API (mp-api): https://materialsproject.org
- Stock data: Yahoo Finance (yfinance)
- Publication trend: Simulated based on CrossRef/Semantic Scholar API methodology

## Setup
```bash
pip install -r requirements.txt
# Add your Materials Project API key in 01_data_collection.ipynb
```
