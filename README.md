# Saudi Arabia Population Analysis (2010–2022)

Exploratory data analysis of official Saudi population estimates from the **General Authority for Statistics (GASTAT)**, looking at trends by **region, gender and nationality** over 13 years.

> Course project for **EMAI-610 Programming for AI**, Professional Master in Artificial Intelligence, King Abdulaziz University (Fall 2024).

![Total population trend](images/total_trend.png)

## Dataset

[Population of Saudi Arabia](https://www.kaggle.com/datasets/faisalalshahrani/population-of-saudi-arabia) (Kaggle, sourced from GASTAT), included in [`data/`](data/).

- 676 rows × 5 columns: `Region`, `Year`, `Gender`, `Nationality`, `Population estimates`
- 13 administrative regions × 13 years (2010–2022) × 2 genders × 2 nationality groups

## What was done

1. **Cleaning & preprocessing**: converted comma-formatted strings to numbers, cast categorical columns, checked for missing values and duplicates (none), detected outliers.
2. **Descriptive statistics**: mean, median and standard deviation per year and region.
3. **Grouped analysis**: aggregations by region, year, gender and nationality.
4. **Visualization**: trend lines, bar charts, pie charts, histograms and box plots with Matplotlib and Seaborn.

## Key findings

| Insight | Value |
|---|---|
| Population growth 2010 → 2022 | **24.0M → 32.2M (+34%)** |
| Top 3 regions (2022) | Riyadh 26.7%, Makkah 24.9%, Eastern Region 15.9% |
| Saudi / Non‑Saudi (2022) | 58.4% / 41.6% |
| Male / Female (2022) | 61.2% / 38.8% |

- **Steady growth with a plateau**: population rose consistently until 2017, dipped slightly in 2018–2019, then resumed growth.
- **Regional concentration**: Riyadh, Makkah and the Eastern Region together hold about two thirds of the population.
- **Skewed distribution**: a few large regions dominate, so the median is far below the mean.
- **Gender gap driven by nationality**: the male majority comes largely from the non‑Saudi (expatriate) workforce.

<p align="center">
  <img src="images/region_year.png" width="49%">
  <img src="images/nationality_gender.png" width="49%">
</p>
<p align="center">
  <img src="images/growth_by_region.png" width="49%">
  <img src="images/gender_over_years.png" width="49%">
</p>

## Project structure

```
saudi-population-analysis/
├── data/saudi_population_2010_2022.csv
├── notebooks/saudi_population_analysis.ipynb
├── images/
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/saudi_population_analysis.ipynb
```

## Team

- **Abdullah Alharthi**
- Salman Alshareef
- Raddah Alzahrani
- Shetwi Alqahtani

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter
