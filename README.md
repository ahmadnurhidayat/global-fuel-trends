# Global Fuel Price Trends (1970–2026)

Analysis and intelligence derived from 56 years of monthly crude oil price data, including a dedicated insights notebook covering market regimes, geopolitical shocks, and the 2026 US–Iran escalation.

## Project Structure

```
global-fuel-trends/
├── fuel_prices_1970_2026.csv      # Source dataset — 675 monthly records
├── global-fuel-trends.ipynb       # Main insights notebook
└── README.md
```

## Dataset

| Field | Detail |
|-------|--------|
| Source | [Kaggle — minahilfatima12328/global-fuel-price-trends-19702026](https://www.kaggle.com/datasets/minahilfatima12328/global-fuel-price-trends-19702026) |
| Range | January 1970 – March 2026 |
| Records | 675 monthly observations |
| Columns | `Date`, `Crude_Oil_Price` (USD per barrel) |
| Price range | $1.21 (1970) – $132.83 (2022) |

## Notebook Sections

| # | Section | Method |
|---|---------|--------|
| 1 | Setup & Data | pandas, feature engineering |
| 2 | STL Decomposition | Trend / Seasonal / Residual via LOESS |
| 3 | Bull & Bear Regime Detection | MA-12 / MA-36 crossover |
| 4 | Max Drawdown & Crash Recovery | Rolling peak-to-trough analysis |
| 5 | Geopolitical Shock Quantification | ±18-month indexed windows per event |
| 6 | Decade CAGR | Compounded annual growth rate per decade |
| 7 | Price Momentum | ROC-12 + RSI-14 |
| 8 | Volatility Clustering | Year × Month calendar heatmap |
| 9 | Price Acceleration | 1st and 2nd derivative analysis |
| 10 | Key Takeaways | Summary table |
| 11 | 2026 US–Iran Escalation | Spike zoom, historical comparison, severity ranking |

## Key Findings

- **Mar 2026 spike**: price jumped from $57.95 (Dec 2025) to $87.84 — a +51.6% rise in 3 months, faster than the 2022 Russia–Ukraine shock
- **Seasonality is weak**: oil prices are driven by macro events, not calendar cycles (STL seasonal strength < 0.1)
- **Regime pattern**: prolonged bear market through 1980s–90s; bull regimes in 2000s and 2021–22
- **RSI as leading indicator**: RSI-14 reached overbought (>70) before every major crash — 1980, 2008, 2022
- **Worst drawdown**: 2020 COVID produced the fastest collapse; 2014 supply glut had the slowest recovery
- **2nd derivative warning**: price acceleration turns negative 2–4 months before peak reversals

## Requirements

```bash
pip install pandas numpy matplotlib statsmodels
```

## Running Locally

```bash
git clone <repo-url>
cd global-fuel-trends
jupyter notebook global-fuel-trends.ipynb
```

## Running on Kaggle

1. Create a new Kaggle notebook
2. Add input dataset: `minahilfatima12328/global-fuel-price-trends-19702026`
3. Upload `global-fuel-trends.ipynb`
4. Update the CSV path:
   ```python
   df = pd.read_csv('/kaggle/input/global-fuel-price-trends-19702026/fuel_prices_1970_2026.csv')
   ```
5. Run All → Save & Run All → Make Public
