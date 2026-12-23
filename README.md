# apple-health-step-analysis
Statistical and algorithmic analysis of 7 years of personal daily step count data (2019–2026): lifestyle shifts, pandemic impact, and travel anomalies.
# Longitudinal Analysis of Personal Apple Health Step Data (2019–2026)

## Project Overview
This project analyzes 7 years of personal daily step count records (`2019-06-24` to `2026-11-30`, $N = 2,717$ calendar days; $2,708$ active tracking days) exported from Apple Health. Using non-parametric statistical testing, outlier decomposition, and unsupervised time-series change point detection, this study quantifies how academic transitions, the COVID-19 lockdown, seasonal breaks, and international travel shape daily physical mobility.

---

## Key Findings & Hypothesis Testing Results

### 1. Summary Statistics by Life Stage
A Kruskal-Wallis H-test across all major life stages confirms highly significant differences in daily step distributions ($H = 385.70, p = 3.31 \times 10^{-80}$):

| Life Stage | Date Range | Days ($n$) | Mean Steps | Median Steps | Std. Dev. |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Before High School** | Jun 2019 – Aug 2019 | 69 | 5,945 | 4,987 | 4,755 |
| **High School (Pre-COVID)** | Sep 2019 – Mar 2020 | 196 | 6,951 | 7,484 | 3,247 |
| **COVID-19 & Online School** | Mar 2020 – Aug 2021 | 530 | 5,374 | 5,383 | 3,492 |
| **High School (In-Person)** | Sep 2021 – May 2023 | 542 | 9,026 | 9,073 | 3,094 |
| **High School Summer** | Jun 2022 – Aug 2022 | 92 | 9,524 | 9,568 | 3,662 |
| **Transition Summer** | Jun 2023 – Sep 2023 | 122 | 9,427 | 9,323 | 3,421 |
| **University Term** | Oct 2023 – Nov 2026 | 791 | 6,736 | 6,357 | 3,531 |
| **University Summer** | Jun – Sep (2024–2026) | 366 | 7,925 | 7,422 | 4,421 |

### 2. Pairwise Hypothesis Testing (Mann-Whitney U)
Because daily step distributions are right-skewed, two-sided Mann-Whitney U tests were performed:

- **H1 — Life Stage Transition (In-Person High School vs. University Routine):**  
  Supported ($U = 303,505.0, p = 4.46 \times 10^{-44}$). In-person high school routine days (median: **9,072**) were significantly more active than university term routine days (median: **6,295**).
- **H2 — Pandemic Shock (COVID Online Education vs. In-Person High School):**  
  Supported ($U = 60,512.0, p = 1.91 \times 10^{-60}$). Median daily steps dropped by **40.7%** during remote schooling (**5,382** vs. **9,072**).
- **H3 — Seasonal Break Effect (University Term vs. University Summer Routine):**  
  Supported ($U = 112,815.5, p = 6.69 \times 10^{-3}$). Even after excluding international trips, routine summer days in university (median: **6,871**) exceeded term-time routine days (median: **6,295**).
- **H4 — International Travel Outliers (Travel Days vs. Routine Days):**  
  Supported ($U = 129,719.5, p = 3.87 \times 10^{-18}$). Across 59 international travel days (Rome, Liverpool, London, Bansko, Amsterdam, Greece), median daily steps surged to **12,241** (mean: **13,024**) compared to **7,061** (mean: **7,172**) on routine days—accounting for **32.4%** of all upper IQR outliers ($>16,925$ steps) and all top-5 highest step days in the 7-year record (peaking at **30,482** steps in Amsterdam).

---

## Visual Analysis

### 1. Daily Step Distributions & Travel Outliers Across Life Stages
![Life Stages and Travel Outliers](figures/fig1_periods_and_trips.png)

### 2. International Travel Destinations vs. Routine Baseline
![International Trips Comparison](figures/fig2_international_trips.png)

### 3. Weekday vs. Weekend Activity Profiles
![Weekday vs Weekend](figures/fig3_weekday_vs_weekend.png)

### 4. Unsupervised Change Point Detection (PELT Algorithm)
Applying the PELT algorithm (`ruptures`, RBF kernel) on the 30-day rolling mean without providing any calendar labels automatically detected key structural regime shifts matching real-world events:
- **`2020-03-20`:** Immediate drop at the onset of COVID-19 school closures.
- **`2021-09-06`:** Rebound upon returning to in-person high school classes.
- **`2023-06-13` & `2023-11-15`:** Transition from high school graduation into university life.
- **`2025-07-27` & `2026-07-02`:** Summer regime shifts driven by extended international travel (Liverpool, Amsterdam, Greece).

![Change Point Detection](figures/fig4_change_points.png)

---

## Methodology & Repository Structure
- `apple-health-step-analysis.csv`: Preprocessed daily step dataset (`2019–2026`) verified for single-device (iPhone) tracking without source overlapping, retaining 9 missing-record days as `NaN`.
- `step_analysis.ipynb`: Full Python pipeline for data aggregation, non-parametric hypothesis testing (`scipy.stats`), outlier detection, and PELT change point modeling (`ruptures`).
- `figures/`: High-resolution visualizations rendered directly in this report.
