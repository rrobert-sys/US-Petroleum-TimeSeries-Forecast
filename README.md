# ⛽ Forecasting U.S. Crude Oil & Gasoline Demand

> Time-series demand forecasting and scenario planning for U.S. petroleum and motor gasoline — built for energy supply chain decision-making.

**Supply Chain Analytics · University of San Diego · March 2026**  
*Remi Robert · Enzo de Tomi · Heath Salas · Nicholas Allen*

---

## 📌 Overview

How can historical U.S. petroleum and gasoline demand be modeled to produce a practical forecast for energy supply-chain planning?

This project applies multiple time-series and regression models to over 50 years of EIA data to forecast near-term U.S. petroleum demand — with baseline, upside, and downside scenarios designed for operational use in refining, storage, distribution, and inventory planning.

---

## 📊 Data Sources

| Source | Series |
|--------|--------|
| EIA Petroleum & Other Liquids | Total petroleum products supplied (T03.05) |
| EIA Retail Prices | Motor gasoline & diesel prices (T09.04) |
| FRED | Vehicle Miles Traveled (VMT), CPI, Unemployment Rate |

- **Training data:** 639 months (1973–2026)
- **Forecast horizon:** Near-term (Apr–Jun 2026 and beyond)

---

## 🔬 Methodology

| Step | Description |
|------|-------------|
| **Collect** | Monthly EIA demand series, prices, VMT, fuel economy |
| **Clean** | Seasonality adjustment, pandemic & financial crisis shock dummies, missing value handling |
| **Model** | Naive, WMA/SMA, SES/ETS, ARIMA, Clean MLR |
| **Validate** | Holdout MAE / MAPE and residual checks |
| **Decide** | Base / upside / downside demand scenarios |

---

## 🏆 Model Results

### Total Petroleum Demand

| Model | MAPE |
|-------|------|
| WMA-3 | 2.40% |
| SMA-3 | 1.61% |
| SES | 0.85% |
| **Clean MLR** | **0.70% ✅ Best** |

**Winner: Clean MLR** — Gas price (current + 2 lags), monthly seasonality dummies, time trend, COVID dummy, 2008 crisis dummy. VIF testing removed multicollinear variables (CPI, VMT) that had VIF up to 843.

### Motor Gasoline Demand

| Model | Holdout MAE |
|-------|-------------|
| Naive | 0.34 M b/d |
| ARIMA | 0.29 M b/d |
| **ETS** | **0.25 M b/d ✅ Best** |

**Winner: ETS** — Captures seasonality and level shifts without requiring exogenous variables.

---

## 📈 Forecast Scenarios (Motor Gasoline, 2027)

| Scenario | Demand | Driver |
|----------|--------|--------|
| ⬆️ Upside | ~9.0 M b/d | Stable VMT, limited price pressure |
| ➡️ Base | ~8.8 M b/d | Efficiency gains offset travel growth |
| ⬇️ Downside | ~8.5 M b/d | Price shock suppresses travel demand |

---

## 🔑 Key Findings

- **Multiple Linear Regression achieves 0.70% MAPE** on 53 years of petroleum data — structural break dummies for COVID and the 2008 financial crisis were essential (without COVID dummy: MAPE = 1.04%)
- **Motor gasoline demand remains ~4% below pre-pandemic levels** — post-COVID recovery stalled at 8,800–9,400 kbd, never fully returning to the 2019 peak of 9,834 kbd
- **Gasoline is price-inelastic in the short run** — small demand shifts still carry large supply-chain cost and inventory implications at national scale
- **ETS outperforms ARIMA and Naive** for gasoline forecasting by effectively capturing seasonal patterns and level shifts

---

## 📂 Repository Structure

```
Oil-Gasoline-Forecast/
├── Oil_Gasoline_Forecast.ipynb   # Full analysis: EDA, model testing, validation, scenarios
├── SMA_AVERAGE.xlsx              # Moving average calculations and supporting data
└── README.md
```

---

## 🛠️ Tech Stack

`Python` · `pandas` · `numpy` · `statsmodels` · `scikit-learn` · `matplotlib` · `Excel`

---

## ⚠️ Risk Factors

| Risk | Level | Impact |
|------|-------|--------|
| Crude supply disruption | High | Raises prices, inventory pressure |
| VMT / macro slowdown | Medium | Reduces gasoline demand |
| EV adoption / efficiency gains | Medium | Gradually lowers gallons per mile |

> **Control point:** Update forecast monthly; rerun scenarios immediately after major price, geopolitical, or policy changes.
