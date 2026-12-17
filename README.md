# India's Real GDP and State-Level GSDP: Trends, Regional Comparison, and Forecasting

A comprehensive macroeconomic and statistical analysis of India's real Gross Domestic Product (GDP) and state-wise Gross State Domestic Product (GSDP) from **2011-12 to 2024-25** (at constant 2011-12 base-year prices). This project integrates national quarterly time-series forecasting, non-parametric regional comparisons, state-level exponential smoothing, and an interactive Power BI dashboard.

---

## Key Objectives
1. **National GDP Forecasting:** Analyze trend and quarterly seasonality in India's real GDP and forecast quarterly output through **2032-33**.
2. **Regional GSDP Comparison:** Compare average state-level GSDP across six geographical regions of India using non-parametric hypothesis testing.
3. **State-Level GSDP Forecasting:** Model individual GSDP trajectories for 30 states and Union Territories and generate 5-year forecasts (**2025-26 to 2029-30**).
4. **Interactive Visualization:** Build an executive Power BI dashboard to explore national trends, state rankings, regional shares, and long-term forecasts.

---

## Repository Structure

```text
india-gdp-gsdp-analysis/
|-- dashboard/
|   |-- dashboardindia_gdp_dashboard.pbix      # Interactive Power BI dashboard
|-- data/
|   |-- india_QE.csv                           # Quarterly national real GDP (RBI)
|   |-- State_wise_SDP Final 15-04-2026-Dashboard (Base Year 2011-12) state split.xlsx
|-- notebook/
|   |-- 01_national_gdp_sarimax.ipynb          # National GDP trend & SARIMA forecasting
|   |-- 02_regional_kruskal_wallis.ipynb       # Regional GSDP comparison (Kruskal-Wallis & Dunn's test)
|   |-- 03_state_gsdp_holt_forecast.ipynb      # State-wise Holt's damped trend forecasting
|-- report/
    |-- INDIA_GDP_PREDICTION_REPORT.docx       # Full academic & statistical report
```


Data Sources
National Quarterly Real GDP: Reserve Bank of India (RBI) - Database on Indian Economy (56 quarterly observations, 2011-12 Q1 to 2024-25 Q4, in Rs. crore at 2011-12 constant prices).
State-Wise Real GSDP: Ministry of Statistics and Programme Implementation (MoSPI), Government of India (30 states and Union Territories, 2011-12 to 2024-25, in Rs. crore at 2011-12 constant prices).

Methodology & Key Findings
1. National Quarterly GDP Forecasting (01_national_gdp_sarimax.ipynb)
Method: Applied a log transformation and a chronological 48/8 quarter train-test split. Augmented Dickey-Fuller (ADF) tests confirmed non-stationarity (p = 0.8264); regular (d = 1) and seasonal (D = 1, s = 4) differencing achieved stationarity.
Model: Selected SARIMA(0,1,1)(0,1,0)[4] based on AIC (-113.27) and BIC (-109.75), with no residual autocorrelation (Ljung-Box Q = 0.77, p = 0.38).
Validation Accuracy: Achieved MAPE = 2.18% (MAE = Rs. 98,926 crore; RMSE = Rs. 1,00,647 crore) on the 8-quarter hold-out set.
Projection: Quarterly real GDP is projected to maintain its upward trend and Q4 seasonal peak, reaching Rs. 84.48 lakh crore by 2032-33 Q4.

2. Regional GSDP Comparison (02_regional_kruskal_wallis.ipynb)
Method: Aggregated 14-year GSDP to a single mean value per state/UT (n = 30) across six regions (North, South, East, West, Central, North East) to satisfy the independence assumption and avoid pseudo-replication.
Findings: The Kruskal-Wallis H test showed a statistically significant difference across regions (H = 13.14, p = 0.0221) with a substantial effect size (eta-squared = 0.453, epsilon-squared = 0.339).
Post-Hoc Analysis: Dunn's test with Bonferroni correction identified a statistically significant difference between the South and North East regions (adjusted p = 0.0247).

3. State-Level GSDP Forecasting (03_state_gsdp_holt_forecast.ipynb)
Method: Fitted Holt's Damped Trend Exponential Smoothing independently to all 30 state/UT annual series to prevent unbounded linear extrapolation over the 5-year horizon (2025-26 to 2029-30).
Findings: Maharashtra, Gujarat, Tamil Nadu, Karnataka, and Uttar Pradesh remain the largest projected state economies through 2029-30.
Diagnostics: 16 of the 30 series passed both Shapiro-Wilk normality and Ljung-Box independence checks (lag 3); the remaining 14 are flagged for cautious prediction-interval interpretation.

4. Interactive Power BI Dashboard (dashboardindia_gdp_dashboard.pbix)
The dashboard consolidates the analysis into an interactive executive view featuring:
India's GDP Heatmap: Choropleth map displaying spatial economic distribution.
Top 10 States Ranking: Horizontal bar chart of the largest state economies.
Current vs. Constant Prices: Combo chart contrasting nominal and real GDP trajectories.
Share of Total GDP: Dynamic donut chart updating by selected state.
Real GDP Forecast: Time-series projection with model-based uncertainty bands.
Dynamic Filters & KPI Cards: Year and State/UT slicers driving live KPI cards for Real GDP, Real YoY Growth, and State Rank.

Tech Stack
Python: pandas, numpy, matplotlib, scipy, statsmodels, scikit-learn
Business Intelligence: Microsoft Power BI Desktop
Documentation: Microsoft Word, Jupyter Notebook
