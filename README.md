# Strategic Financial Analysis & Capital Budgeting: Pakistan Tobacco Company (PTC)

An academic and professional strategic corporate finance evaluation of **Pakistan Tobacco Company Limited (PTC.PSX)** across the Q1-2025 through Q1-2026 interim reporting cycles. 

This repository contains a modular Python data pipeline (`.ipynb`), quantitative financial models, generated output CSV summaries, and an executive-level evaluation report assessing a **PKR 4.5 Billion** next-generation manufacturing upgrade and solar infrastructure project.

---

## Executive Summary

* **Target Entity:** Pakistan Tobacco Company Limited (PTC)
* **Capital Outlay:** PKR 4,500,000,000 (PKR 4.5 Billion)
* **Strategic Objective:** Transition manufacturing facilities to localized solar grids to shield operating margins against severe utility inflation, while upgrading automated Track & Trace System (TTS) compliance lines[cite: 2].
* **Investment Verdict:** **ACCEPT PROJECT**[cite: 2]
  * **Net Present Value (NPV):** +PKR 1,462,468,456[cite: 2]
  * **Internal Rate of Return (IRR):** 28.09% (Beating corporate WACC hurdle of 16.29%)[cite: 2]
  * **Payback Period:** 2.79 Years[cite: 2]
  * **Profitability Index (PI):** 1.325[cite: 2]

---

## Corporate Cost of Capital & Valuation Framework

### 1. Weighted Average Cost of Capital (WACC)
* **Cost of Equity ($K_e$):** `17.60%` via CAPM ($R_f = 12.50\%$, $\beta = 0.85$, $ERP = 6.00\%$)[cite: 2]
* **After-Tax Cost of Debt ($K_d$):** `8.85%` (Pre-tax rate of $14.50\%$ with a combined $39.0\%$ corporate + super tax shield)[cite: 2]
* **Target Capital Structure:** 85% Equity / 15% Debt[cite: 2]
* **Blended Corporate Hurdle Rate:** `16.29%`[cite: 2]

### 2. Strategic Financing Blueprint
* **85% Retained Earnings:** PKR 3,825,000,000 (Internal non-dilutive equity)[cite: 2]
* **15% Commercial Debt:** PKR 675,000,000 (Tax-optimized commercial credit)[cite: 2]

### 3. Shareholder Wealth & Equity Valuation
* **Immediate Shareholder Wealth Expansion:** +PKR 5.72 per share[cite: 2]
* **Year 1 EPS Projection:** Grows from PKR 116.32 to PKR 121.60 (+4.54%)[cite: 2]
* **Gordon Growth DDM Valuation:** Intrinsic value reaches **PKR 1,370.69** under high-growth modernization scenarios ($g = 6.0\%$)[cite: 2].

---

## Repository Structure

```text
├── Project code file .ipynb             # Primary Jupyter Notebook containing data pipeline & models
├── Project report.pdf                   # Full academic term report with executive mandates
├── csv data.pdf                         # Consolidated tabular financial dataset summary
├── ptc_financial_data.csv               # Baseline time-series financial repository
├── ptc_calculated_metrics.csv           # Financial ratios and margins (OPM, NPM, EPS, ROE)
├── ptc_wacc_summary.csv                 # Capital component weights & WACC metrics
├── ptc_project_investment_evaluation.csv# Pro Forma cash flows & NPV/IRR schedules
├── ptc_project_sensitivity_matrix.csv   # WACC interest rate stress test matrix
├── ptc_shareholder_wealth_impact.csv    # EPS and intrinsic firm value transmission metrics
├── ptc_stock_valuation_matrix.csv       # Dividend Discount Model (DDM) scenario outputs
└── ptc_financing_strategy_matrix.csv   # Capital allocation blueprint table
