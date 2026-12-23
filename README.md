# My Apple Health Step Data Analysis (2019–2026)

## About This Project

For this project, I analyzed my own iPhone step count data exported from Apple Health, covering **June 2019 to November 2026** (2,717 calendar days in total, with 2,708 days having recorded steps). I have been tracking my steps using my iPhone, without an Apple Watch. I cleaned and aggregated the exported records to obtain one daily step count for each date.

I wanted to see how major changes in my daily routine—like high school, COVID-19 online schooling, starting university, summer breaks, and traveling abroad—actually affected how much I walk.

---

## Main Questions I Tested

1. Did my daily steps change significantly between high school, online school, and university?
2. How big was the drop during COVID-19 online schooling?
3. Are my summer breaks more active than regular school semesters in university?
4. How much do international trips stand out compared to normal days?
5. Can a change-point detection algorithm (PELT) find these life events on its own without knowing the dates?

---

## What I Found

### 1. Summary by Life Stage

Since step counts are right-skewed (not normally distributed), I used non-parametric tests. A Kruskal-Wallis test showed a clear difference across all periods ($H = 385.70, p = 3.31 \times 10^{-80}$).

Some periods in the table cover dates that are also part of broader life stages. However, for the analysis, summer periods were separated from regular school periods, so each day was assigned to only one category.

| Period | Dates | Days | Mean | Median | Std. Dev. |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Before High School | Jun 2019 – Aug 2019 | 69 | 5,945 | 4,987 | 4,755 |
| High School (Pre-COVID) | Sep 2019 – Mar 2020 | 196 | 6,951 | 7,484 | 3,247 |
| COVID-19 & Online School | Mar 2020 – Aug 2021 | 530 | 5,374 | 5,383 | 3,492 |
| High School (In-Person) | Sep 2021 – May 2023 | 542 | 9,026 | 9,073 | 3,094 |
| High School Summer | Jun 2022 – Aug 2022 | 92 | 9,524 | 9,568 | 3,662 |
| Transition Summer | Jun 2023 – Sep 2023 | 122 | 9,427 | 9,323 | 3,421 |
| University Term | Oct 2023 – Nov 2026 | 791 | 6,736 | 6,357 | 3,531 |
| University Summer | Jun – Sep (2024–2026) | 366 | 7,925 | 7,422 | 4,421 |

### 2. Hypothesis Tests (Mann-Whitney U)

- **In-person High School vs. University (Routine Days):** $U = 303,505.0, p = 4.46 \times 10^{-44}$  
  I was much more active during in-person high school (median: **9,072** steps) than during university terms (median: **6,295** steps).

- **COVID Online School vs. In-person High School:** $U = 60,512.0, p = 1.91 \times 10^{-60}$  
  My median daily steps dropped by about **40.7%** during remote schooling (**5,382** vs. **9,072**).

- **University Term vs. University Summer (Routine Days):** $U = 112,815.5, p = 6.69 \times 10^{-3}$  
  Even without counting international trips, my routine summer days in university (median: **6,871**) were higher than term days (**6,295**).

- **International Trips vs. Routine Days:** $U = 129,719.5, p = 3.87 \times 10^{-18}$  
  Across 59 travel days (Rome, Liverpool, London, Bansko, Amsterdam, and Greece), my median increased to **12,241** steps compared to **7,061** on normal days. All top-5 highest step days in my 7-year history happened during trips (peaking at **30,482** steps in Amsterdam).

---

## Charts

### 1. Step Distributions Across Life Stages (with Travel Days)

![Life Stages and Travel Outliers](fig1_periods_and_trips.png)

### 2. International Trips vs. Normal Days

![International Trips Comparison](fig2_international_trips.png)

### 3. Weekdays vs. Weekends

![Weekday vs Weekend](fig3_weekday_vs_weekend.png)

### 4. Automatic Change Point Detection (PELT)

I ran the PELT algorithm (`ruptures` library) on the 30-day rolling average without giving it any date labels. It detected several dates that are close to important changes in my actual timeline:

- **`2020-03-20`:** Around the time schools closed due to COVID-19.
- **`2021-09-06`:** Around the time I returned to in-person high school.
- **`2023-06-13` & `2023-11-15`:** Around my high school graduation and the beginning of university.
- **`2025-07-27` & `2026-07-02`:** During the summer periods when I also had international trips.

These dates do not necessarily mean that a specific event caused the change in my step count. They simply show points where the pattern in the data changed.

![Change Point Detection](fig4_change_points.png)

---

## Limitations

- This project uses my own step count data, so the results cannot be generalized to everyone.
- Since I use my iPhone to track steps, some steps may not be recorded when I am not carrying my phone.
- There are 9 days with missing step records. These days were kept as missing values (`NaN`) instead of being treated as zero.
- The analysis shows differences and relationships between periods, but it cannot prove that a specific life event caused a change in my activity.
- Some trips have relatively few observations, so their results should be interpreted carefully.
- The PELT algorithm detects statistical changes in the data. It cannot identify the real-life reason behind those changes by itself.
- Daily step counts may be related to the previous day's activity, so the statistical test results should also be interpreted with this in mind.

---

## Files in This Repo

- `apple-health-step-analysis.csv`: Cleaned daily step totals (2019–2026) with 9 missing days kept as `NaN`.
- `step-analysis.ipynb`: Python notebook with all statistical tests, change-point detection, and plots.
- `period_summary_statistics.csv` & `travel_summary_statistics.csv`: Exported summary tables.
- `fig1_*.png` – `fig4_*.png`: All charts shown above.
