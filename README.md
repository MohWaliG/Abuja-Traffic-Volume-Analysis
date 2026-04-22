# 🚦 Traffic Volume Survey & Violation Rate Analysis
### Abuja Urban Corridor Study — GSM Village, Jumuah Mosque & Keystone Bank Junctions

**Prepared by:** Mohammed Wali Galkaye  
Friday, ‎April ‎3, ‎2026, ‏‎12:40:03 PM
**Tools:** Microsoft Excel · Power Query · Pivot Tables · DAX

---

## 📌 Project Overview

This project transforms raw traffic count data into decision-ready intelligence for urban transport planning and road safety enforcement in Abuja, Nigeria. The analysis covers **447,652 vehicle movements** across three major junctions over seven consecutive survey days, examining traffic volume, vehicle type distribution, violation rates, peak periods, and directional flow.

The dataset was collected at 15-minute intervals from **5:46 AM to 7:15 PM**, capturing both volume counts and violation incidents across **nine vehicle types** at each junction.

---

## 🗺️ Study Area

| Junction | Total Volume | Violation Rate |
|---|---|---|
| GSM Village Junction | 186,645 | 50.26% ⚠️ |
| Keystone Bank Junction | 144,980 | 45.05% |
| Jumuah Mosque Junction | 116,027 | 32.31% ✅ |

---

## 📊 Key Findings

| Metric | Value |
|---|---|
| Total Traffic Count | 447,652 |
| Total Volume (excl. violations) | 311,864 |
| Total Violations | 135,788 |
| **Overall Violation Rate** | **43.54%** |
| Average Daily Volume | 44,552 |
| Dominant Vehicle Type | Okada (36.3%) |
| Morning Peak | 7–8 AM (45,115 vehicles) |
| Evening Peak | 5–6 PM (44,872 vehicles) |
| Commercial Vehicle Share | 83.4% |

> **Nearly 1 in 2 trips on these corridors involves a traffic infraction** — a systemic compliance crisis, not an isolated enforcement problem.

---

## 🚗 Vehicle Type Distribution

Okada and Keke combined account for **48.5% of all traffic** — a distress signal indicating a critical gap in formal public transport provision in the FCT.

---

## 🔍 Analytical Approach

- **Data Cleaning** in Excel and Power Query: validated structure, confirmed consistent formats across all three junctions, and cross-validated pivot totals against raw row sums
- **Aggregation**: 15-minute intervals aggregated into 90-minute session bands for peak period analysis
- **Violation Rate Modelling**: violations calculated as a rate relative to total vehicle movements, enabling meaningful cross-junction and cross-category comparisons
- **Dashboard**: KPI cards, bar charts, donut charts, and hourly trend line visuals built in Excel

---

## 💡 Key Recommendations

1. **Invest in formal public transport** — BRT or expanded mass transit to reduce Okada dependency
2. **Deploy enforcement at GSM Village first** — highest volume AND highest violation rate (50.26%)
3. **Investigate Jumuah Mosque conditions** — 18-point gap vs GSM Village is too large to be random; replicate what's working
4. **Time enforcement to 7–9 AM** — the morning peak carries the highest daily volume and violation concentration
5. **Target heavy vehicles** — Trailers are only 1.2% of traffic but carry extreme harm potential per incident
6. **Conduct follow-up survey** — use this study's 43.54% baseline to measure compliance improvement after interventions

---

## 📁 Repository Contents

---

## 🛠️ Tools Used

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=flat&logo=microsoft&logoColor=black)

- **Microsoft Excel** — data cleaning, aggregation, pivot tables, dashboard
- **Power Query** — ETL and session band aggregation
- **Pivot Tables & Calculated Fields** — KPI derivation and cross-tabulation
- **DAX** — calculated metrics for violation rate analysis

---

## 👤 About the Author

**Mohammed Wali Galkaye** is a Data Analyst and AI Automation Specialist with a background in Urban and Regional Planning (Ahmadu Bello University, Zaria). This project is part of a portfolio combining transport planning expertise with modern data analytics skills.

🔗 [LinkedIn](www.linkedin.com/in/wali-mohammed-544206370) | 🐦 [X/Twitter @MohdWaliGalkaye](https://x.com/mohdwaligalkaye?s=21)

