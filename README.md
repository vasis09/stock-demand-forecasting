# 📈 India Retail Stock Demand Forecasting using Time Series Analysis

A time series forecasting project that predicts product-level stock/demand quantities for a pan-India retail (food distribution) business using **ARIMA**, **SARIMA/SARIMAX**, and **Holt-Winters Exponential Smoothing**, with a fully automated per-product-category forecasting pipeline.

---

## 📌 Overview

Retail and FMCG businesses lose revenue every year to **stockouts** (missed sales) and **overstocking** (tied-up capital, spoilage). This project builds a demand forecasting system for an India-based retail dataset covering **Canned Foods, Preserved Food, and Processed Meat** categories sold across 22 states and 4 regions of India.

The project is built in two stages:

1. **Exploratory / Baseline Forecasting** — the full dataset is aggregated into a single daily demand series, tested for stationarity (ADF test), and forecast using three classical time series models (ARIMA, SARIMA, Holt-Winters) to identify the best-performing approach.
2. **Automated Per-Group Forecasting Pipeline** — demand is aggregated monthly for every **(Product Type × Product Sub-Category)** combination (17 groups in total), and a **SARIMAX(1,1,1)x(1,1,1,12)** model (with automatic fallbacks to Exponential Smoothing / seasonal-mean / last-value heuristics for short or unstable series) is trained per group to generate test-set validation forecasts and 12-month-ahead future forecasts.

The result is a reusable, production-style forecasting pipeline that outputs clean CSVs of predicted demand — the kind of artifact that can directly feed into an inventory/replenishment planning system.

---

## 🎯 Objectives

- Analyze historical retail order data to understand demand trends and seasonality.
- Test the time series for stationarity using the Augmented Dickey-Fuller (ADF) test.
- Compare classical forecasting models (ARIMA vs SARIMA vs Holt-Winters) on a global daily demand series.
- Build an automated, group-wise forecasting pipeline that scales across multiple product categories without manual model tuning per group.
- Generate future (12-month-ahead) demand forecasts for every Product Type / Sub-Category combination.
- Evaluate every model using RMSE, MAE, and MAPE to quantify forecast accuracy and reliability.
- Produce forecast outputs and visualizations suitable for inventory planning and reorder decisions.

---

## 📂 Project Structure

```
stock-demand-forecasting/
│
├── stockdemandforecasting.ipynb          # Main Jupyter Notebook (EDA + modeling + pipeline)
├── INDIA_RETAIL_DATA.xlsx                # Raw source dataset
├── STOCK_DEMAND_FORECASTING_Time_series.pages   # Project report (Apple Pages)
│
├── forecasts_output/
│   ├── final_2014_onwards_forecasts.csv          # 12-month-ahead future demand forecasts (per group)
│   ├── per_group_forecasts__1_.csv               # Full history: actuals + test forecasts + future forecasts
│   ├── per_group_evaluation.csv                  # RMSE / MAE / MAPE per Product Type & Sub-Category
│   └── plots/                                    # Actual vs Forecast plots per product group (PNG)
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

**Source:** `INDIA_RETAIL_DATA.xlsx` — a retail order-level transactional dataset for a food distribution business operating across India.

**Size:** 2,534 order records, 18 columns, spanning **January 2010 – December 2013**.

**Key columns:**

| Column | Description |
|---|---|
| `Order Date` / `Ship Date` | Order and shipping timestamps |
| `Product Type` | Top-level category: Canned Foods, Preserved Food, Processed Meat |
| `Product Sub-Category` | 17 specific sub-categories (e.g., Quail Eggs, Pickle, Smoked Salmon, Tuna) |
| `QtyOrdered` | Units ordered — the primary target variable for forecasting |
| `Sales`, `Profit` | Revenue and profit per order |
| `Unit Price`, `Discount offered`, `Freight Expenses`, `Freight Mode` | Pricing and logistics attributes |
| `Segment` | Customer segment (Personal Usage, Hotels/Hospitals, Restaurant Chain, Stand Alone Restaurants) |
| `Product Container` | Packaging type (Small Box, Jumbo Drum, Wrap Bag, etc.) |
| `State`, `City`, `Region`, `Country` | Geographic attributes (22 Indian states, 4 regions) |
| `Order Priority` | Order urgency level |

**Preprocessing & assumptions:**
- Dates parsed with `pd.to_datetime`, and rows with unparsable/missing key fields (date, product type, sub-category) were dropped.
- **Global series:** orders aggregated to a **daily** frequency, reindexed to a continuous daily calendar (`asfreq('D')`), and gaps filled using linear interpolation followed by forward-fill.
- **Per-group series:** orders aggregated to a **monthly** frequency per Product Type × Sub-Category, reindexed to a continuous monthly calendar (`MS`), with missing months filled as zero-demand periods.
- Numeric fields (`QtyOrdered`, `Sales`, `Profit`) coerced to numeric and missing values filled with 0.
- An 80/20 chronological train-test split was used for the global model comparison; a `TEST_FRAC = 0.2` chronological split (minimum 1 period) was used per group in the automated pipeline — no random shuffling, preserving temporal order as required for time series validation.
- Groups with fewer than 12 months of history fall back to short-series-safe Exponential Smoothing rather than seasonal SARIMAX, since a 12-month seasonal cycle cannot be reliably estimated on short data.

---

## ⚙️ Technologies Used

- **Python 3**
- **Jupyter Notebook**
- **Pandas** — data loading, cleaning, resampling, aggregation
- **NumPy** — numerical operations
- **Matplotlib** & **Seaborn** — visualization (trend plots, forecast plots, error comparison charts)
- **Statsmodels** — `adfuller` (stationarity testing), `ARIMA`, `SARIMAX`, `ExponentialSmoothing` (Holt-Winters)
- **Scikit-learn** — `mean_absolute_error`, `mean_squared_error` for evaluation metrics
- **Time Series Forecasting** (ARIMA / SARIMA / SARIMAX / Holt-Winters Exponential Smoothing)

---

## 🚀 Methodology

**1. Data Loading**
Raw retail order data loaded from `INDIA_RETAIL_DATA.xlsx` using `pandas.read_excel`.

**2. Data Cleaning**
- Parsed and sorted by `Order Date`.
- Coerced quantity, sales, and profit columns to numeric, filling missing values.
- Dropped records missing critical identifiers (date, product type, sub-category).

**3. Exploratory Data Analysis**
- Plotted the daily demand trend across the full 2010–2013 period.
- Ran an **Augmented Dickey-Fuller (ADF) test** to check stationarity of the demand series before model selection.

**4. Feature Engineering**
- Aggregated raw transactions into a single **daily** demand series (for baseline model comparison).
- Aggregated raw transactions into **monthly** demand series per **(Product Type, Product Sub-Category)** pair (for the group-wise pipeline), reindexed to continuous monthly calendars to expose true seasonality.

**5. Model Building**
- **Baseline stage:** trained ARIMA(1,1,1), SARIMAX(1,1,1)x(1,1,1,12), and Holt-Winters Exponential Smoothing (additive trend + seasonality, period=12) on an 80/20 chronological split of the daily series.
- **Pipeline stage:** for each of the 17 product groups, trained a SARIMAX(1,1,1)x(1,1,1,12) model, with automatic fallback logic:
  - If SARIMAX fails to converge → fall back to additive Exponential Smoothing (ETS).
  - If the series has fewer than 12 months of history → use ETS with a reduced seasonal period.
  - If no model can be fit at all → fall back to a seasonal-mean or last-value heuristic forecast.

**6. Forecasting**
- Test-period forecasts generated for model validation.
- Final models refit on the **full** available history per group to generate forward-looking forecasts extending to **December 2014** (or 6 months ahead, whichever is longer).

**7. Evaluation**
- Computed **RMSE**, **MAE**, and **MAPE** for every model/group by comparing forecasts against held-out actuals.
- Compared ARIMA vs SARIMA vs Holt-Winters on the global series to select the best-performing baseline approach.

**8. Visualization**
- Daily demand trend line chart.
- Actual vs. Forecast overlay plots for ARIMA, SARIMA, and Holt-Winters on the global series.
- Grouped bar chart comparing RMSE / MAE / MAPE across the three baseline models.
- Per-group Actual vs. Test-Forecast vs. Future-Forecast plots, saved as PNGs for all 17 product groups.

---

## 📈 Models Used

| Model | Why It Was Chosen |
|---|---|
| **ARIMA(1,1,1)** | Simple autoregressive-integrated-moving-average baseline; captures trend and short-term autocorrelation without assuming seasonality — used as a reference point. |
| **SARIMA / SARIMAX(1,1,1)x(1,1,1,12)** | Extends ARIMA with a seasonal component (period = 12), essential for retail demand which typically shows monthly/annual seasonality (festive seasons, restocking cycles). Chosen as the **primary model** for the automated per-group pipeline due to its ability to jointly model trend, seasonality, and noise. |
| **Holt-Winters Exponential Smoothing** (additive trend + seasonality) | A robust, computationally lighter alternative to SARIMAX; used both as a baseline comparison model and as the **automatic fallback** when SARIMAX fails to converge or when a product group has too little history for a reliable seasonal ARIMA fit. |
| **Seasonal-Mean / Last-Value Heuristics** | Safety-net fallbacks for extremely short or unstable series, ensuring every product group always receives a usable forecast rather than a pipeline failure. |

---

## 📊 Results

- The **ADF test** on the daily demand series was used to confirm the presence (or absence) of stationarity, guiding the differencing order (`d=1`) used across all ARIMA-family models.
- On the global daily series, **RMSE, MAE, and MAPE** were computed for ARIMA, SARIMA, and Holt-Winters, and the model with the **lowest RMSE** was automatically identified as the best model for minimizing large forecast errors (see `metrics` output in the notebook).
- The automated pipeline successfully generated validated forecasts for **all 17 product sub-categories**, with per-group evaluation metrics saved to `per_group_evaluation.csv`.
- Across all 17 groups, the pipeline achieved:

  | Metric | Average (across 17 groups) |
  |---|---|
  | **RMSE** | ≈ 69.9 units |
  | **MAE** | ≈ 52.1 units |
  | **MAPE** | ≈ 192% (driven by a few low-volume, high-variance sub-categories) |

  Forecast accuracy varies meaningfully by category — high-volume, stable sub-categories such as **Bacon** and **Pacific Squid** show strong accuracy (MAPE ≈ 37–71%), while low-volume, sparse-order sub-categories such as **Tuna** and **Jelly Fish** show much higher relative error, which is expected and typical for intermittent-demand retail items.
- **12-month-ahead future forecasts** (204 monthly predictions covering all 17 product groups through December 2014) were generated and saved to `final_2014_onwards_forecasts.csv`, ready to support inventory and reorder-planning decisions.

---

## 📷 Sample Outputs

> Charts generated by the notebook are saved under `forecasts_output/plots/`. Add screenshots here once uploaded, e.g.:

- `Daily Demand Trend (India Retail)` — full-history daily demand line chart
- `ARIMA / SARIMA / Holt-Winters Forecast vs Actual` — baseline model comparison overlays
- `Error Comparison: ARIMA, SARIMA, Holt-Winters` — grouped bar chart of RMSE/MAE/MAPE
- `<Product Type> / <Sub-Category> Actual vs Forecast` — one plot per product group (17 total)

```
![Daily Demand Trend](forecasts_output/plots/daily_demand_trend.png)
![Model Error Comparison](forecasts_output/plots/error_comparison.png)
![Sample Group Forecast](forecasts_output/plots/Canned_Foods__Quail_Eggs.png)
```

---

## ▶️ How to Run

```bash
git clone <repository>
cd <repository>
pip install -r requirements.txt
jupyter notebook stockdemandforecasting.ipynb
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
statsmodels
scikit-learn
openpyxl
jupyter
```

Running the notebook end-to-end will regenerate:
- `forecasts_output/final_2014_onwards_forecasts.csv`
- `forecasts_output/per_group_forecasts__1_.csv` (full actual + test + future history)
- `forecasts_output/per_group_evaluation.csv`
- All per-group forecast plots in `forecasts_output/plots/`

---

## 🙋 Author

**Daksh Vashistha**
B.Tech Computer Science (Data Science), Bennett University
📫 Open to Data Analyst / Data Science / AI-ML internship opportunities
