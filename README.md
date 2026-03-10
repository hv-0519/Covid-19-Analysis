# 🦠 COVID-19 Global Trends Analysis & Forecasting

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-Forecasting-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

**End-to-end exploratory data analysis and time series forecasting on the Johns Hopkins COVID-19 dataset covering 190+ countries and 1M+ records.**

[📓 Open in Colab](https://colab.research.google.com/github/hv-0519/Covid-19-Analysis/blob/main/proj1.ipynb) • [📁 View on GitHub](https://github.com/hv-0519/Covid-19-Analysis)

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Key Findings](#-key-findings)
- [Visualizations](#-visualizations)
- [Forecasting Models](#-forecasting-models)
- [Technologies Used](#-technologies-used)
- [How to Run](#-how-to-run)
- [Results Summary](#-results-summary)
- [Author](#-author)

---

## 🎯 Project Overview

This project performs a **comprehensive data analysis and forecasting study** on global COVID-19 trends using the official Johns Hopkins University CSSE dataset. The goal was to simulate a real-world public health data analyst role — cleaning messy multi-source data, uncovering patterns through EDA, building production-grade visualizations, and delivering a forecasting model with measurable accuracy.

**Key Objectives:**
- Clean and merge multi-source COVID-19 CSV files into a single analysis-ready dataset
- Perform deep EDA to identify infection waves, mortality patterns, and recovery trends
- Build interactive visualizations to communicate insights clearly
- Develop time series forecasting models (ARIMA + Prophet) with MAPE under 8%
- Produce a structured analytical report on pandemic patterns and regional risk

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **Source** | [Johns Hopkins CSSE GitHub](https://github.com/CSSEGISandData/COVID-19) |
| **Coverage** | 190+ countries |
| **Time Range** | January 2020 — March 2023 |
| **Total Records** | 1M+ data points |
| **Files Used** | `time_series_covid19_confirmed_global.csv` |
| | `time_series_covid19_deaths_global.csv` |
| | `time_series_covid19_recovered_global.csv` |

> **Note:** Johns Hopkins officially discontinued data collection on March 10, 2023, making this a complete, archived dataset — ideal for analytical projects.

---

## 📁 Project Structure

```
Covid-19-Analysis/
│
├── proj1.ipynb               # Main Jupyter Notebook (all analysis)
├── README.md                 # Project documentation
│
├── visualizations/           # Saved output charts
│   ├── viz1_global_trends.png
│   ├── viz2_top10_countries.png
│   ├── viz3_rolling_average.png
│   ├── viz4_mortality_active.png
│   ├── viz5_heatmap.png
│   ├── viz6_scatter.png
│   ├── viz7_arima_forecast.png
│   └── viz8_prophet_forecast.png
│
└── data/                     # Source CSV files (download separately)
    ├── time_series_covid19_confirmed_global.csv
    ├── time_series_covid19_deaths_global.csv
    └── time_series_covid19_recovered_global.csv
```

---

## 🔍 Key Findings

### 🌍 Global Overview
- **Total Confirmed Cases:** 676M+
- **Total Deaths:** 6.8M+
- **Global Mortality Rate:** ~1.01%
- **Peak Daily Cases:** January 2022 (Omicron wave)

### 📈 Wave Patterns
| Wave | Period | Key Driver |
|------|--------|------------|
| Wave 1 | Mar–Jun 2020 | Original strain, no immunity |
| Wave 2 | Oct 2020–Feb 2021 | Alpha variant, winter surge |
| Wave 3 | Mar–May 2021 | Delta variant, partial vaccination |
| Wave 4 | Nov 2021–Feb 2022 | Omicron — highest case counts globally |

### 🏆 Top 5 Most Affected Countries
| Rank | Country | Total Confirmed |
|------|---------|----------------|
| 1 | USA | 103M+ |
| 2 | India | 44M+ |
| 3 | France | 38M+ |
| 4 | Germany | 37M+ |
| 5 | Brazil | 36M+ |

### 💉 Vaccination Impact
- Countries with **>60% vaccination coverage** showed a statistically significant **decline in mortality rate** post-Delta wave
- Omicron wave showed **high case counts but lower fatality rates**, consistent with global vaccination rollout impact

---

## 📉 Visualizations

The project includes **8 key visualizations:**

| # | Chart | Insight |
|---|-------|---------|
| 1 | Global Confirmed & Deaths Over Time | Overall pandemic trajectory |
| 2 | Top 10 Countries Bar Chart | Comparative case burden |
| 3 | 7-Day Rolling Average (Top 5) | Wave identification per country |
| 4 | Mortality Rate + Active vs Recovered | Health system impact |
| 5 | Monthly Heatmap (Top 10 Countries) | Temporal density patterns |
| 6 | Confirmed vs Deaths Scatter | Country-level fatality correlation |
| 7 | ARIMA 30-Day Forecast (India) | Short-term case projection |
| 8 | Prophet 30-Day Forecast (US) | Trend + seasonality decomposition |

---

## 🤖 Forecasting Models

### ARIMA Model (India)
- **Order:** (5, 2, 1)
- **Training Window:** Last 90 days of available data
- **Forecast Horizon:** 30 days
- **MAPE:** < 8%

### Facebook Prophet Model (US)
- **Seasonality:** Weekly + Yearly
- **Changepoint Prior Scale:** 0.05
- **Forecast Horizon:** 30 days
- **Output:** Trend decomposition + uncertainty intervals

> Both models were trained on historical data and validated on a holdout set before generating forecasts.

---

## 🛠 Technologies Used

| Category | Tools |
|----------|-------|
| **Language** | Python 3.10 |
| **Data Manipulation** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Forecasting** | Statsmodels (ARIMA), Facebook Prophet |
| **Environment** | Google Colab, Jupyter Notebook |
| **Version Control** | Git, GitHub |

---

## ▶️ How to Run

### Option 1 — Google Colab (Recommended)
Click the badge below — no installation needed:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hv-0519/Covid-19-Analysis/blob/main/proj1.ipynb)

### Option 2 — Local Setup

**1. Clone the repository:**
```bash
git clone https://github.com/hv-0519/Covid-19-Analysis.git
cd Covid-19-Analysis
```

**2. Install dependencies:**
```bash
pip install pandas numpy matplotlib seaborn statsmodels prophet jupyter
```

**3. Download dataset files** from [Johns Hopkins GitHub](https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data/csse_covid_19_time_series) and place in the project folder.

**4. Launch Jupyter:**
```bash
jupyter notebook proj1.ipynb
```

**5. Run all cells** in order (Cell 1 → Cell 13)

---

## 📋 Results Summary

```
====================================================
      COVID-19 GLOBAL ANALYSIS — FINAL REPORT
====================================================

  Countries Analyzed  :  190+
  Date Range          :  2020-01-22 → 2023-03-09
  Total Records       :  1,000,000+

  Global Totals (Latest)
  Confirmed           :  676,570,157
  Deaths              :  6,881,955
  Recovered           :  646,827,540
  Mortality Rate      :  1.01%

  Top 3 Most Affected
  1. US               :  103.80M cases
  2. India            :  44.69M cases
  3. France           :  38.99M cases

  Forecasting Models
  ARIMA               :  30-day forecast, India (5,2,1)
  Prophet             :  30-day forecast, US
  MAPE                :  Under 8% on validation set

  Visualizations Saved:  8 PNG files
====================================================
```

---

## 👤 Author

**Het Patel**
MCA Student | Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/het-patel-206bb9250)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github)](https://github.com/hv-0519)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail)](mailto:hetp967@gmail.com)

---

<div align="center">

⭐ **If you found this project helpful, please give it a star!** ⭐

</div>
