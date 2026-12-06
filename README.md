# NYC Taxi & Weather Analysis

### CSS 330 — Data Wrangling and Visualization Final Project

## Project Overview

This project investigates the relationship between weather conditions and yellow taxi demand in New York City during January and February 2024.

The objective is to understand how weather, time of day, and day of the week are associated with taxi trip frequency, duration, and fares. The project also evaluates whether weather information improves taxi demand predictions.

**Target audience:** Taxi drivers, fleet managers, and urban transportation planners.

## Research Questions

- How does taxi demand vary across weather conditions?
- What are the busiest hours and days of the week?
- Which weather variables have the strongest correlation with taxi demand?
- How does the relationship between weather and demand change after accounting for temporal patterns?
- Can weather features improve machine learning predictions?

## Data Sources

### 1. NYC Yellow Taxi Trip Records

- Source: [NYC Taxi and Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- Period: January–February 2024
- Original records: 5,972,150
- Format: Parquet
- Usage terms: [NYC Terms of Use](https://www.nyc.gov/home/terms-of-use.page)

### 2. Historical Weather Data

- Source: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- Variables: Temperature, rainfall, snowfall, and wind speed
- Frequency: Hourly
- License: [CC BY 4.0](https://open-meteo.com/en/license)

Weather data provided by Open-Meteo.com and transformed for this research.

## Data Wrangling

The following preprocessing steps were performed:

1. Loaded and concatenated monthly taxi datasets.
2. Identified missing values and abnormal observations.
3. Calculated trip duration in minutes.
4. Removed records outside the study period and trips with non-positive duration.
5. Excluded non-positive fares from fare calculations.
6. Aggregated taxi records into hourly observations.
7. Aligned hourly precipitation measurements.
8. Merged taxi and weather datasets using hourly timestamps.
9. Created temporal features and weather categories.

| Metric | Value |
|---|---:|
| Original taxi records | 5,972,150 |
| Records after cleaning | 5,970,458 |
| Removed records | 1,692 |
| Hourly observations | 1,440 |
| Timestamp matching rate | 100% |

## Exploratory Data Analysis

The analysis includes:

- Descriptive statistics
- Group-by analysis
- Pivot tables
- Correlation matrix
- Weather-based comparisons
- Hourly demand analysis
- Day-of-week heatmap
- Weather comparisons adjusted for time of day and weekday/weekend

### Average Taxi Trips per Hour

| Weather Condition | Average Trips |
|---|---:|
| Dry | 4,176.41 |
| Rain | 4,159.95 |
| Rain and Snow | 4,654.37 |
| Snow | 3,363.74 |

### Adjusted Weather Comparison

After comparing observations with dry-weather averages for similar hours and day types:

| Weather Condition | Average Relative Difference |
|---|---:|
| Rain | +4.48% |
| Rain and Snow | -5.25% |
| Snow | -10.63% |

The results demonstrate the importance of accounting for temporal patterns when studying the relationship between weather and taxi demand.

## Machine Learning

Two Random Forest Regression models were developed and evaluated.

**Baseline Model:**

- Hour of day
- Day of week

**Weather-Enhanced Model:**

- Hour of day
- Day of week
- Temperature
- Rainfall
- Snowfall
- Wind speed

The dataset was divided chronologically into 75% training data and 25% testing data.

### Model Performance

| Model | MAE | R² |
|---|---:|---:|
| Baseline | 461.416 | 0.906 |
| With Weather | 516.342 | 0.895 |

Adding weather features increased the mean absolute error by 11.90%. Therefore, the baseline model performed better during the selected testing period.

## Interactive Tableau Dashboard

The dashboard includes:

- Total taxi trips
- Hours analyzed
- Average trips per hour
- Taxi trips by weather condition
- Hourly demand patterns
- Day and hour heatmap
- Adjusted weather comparison
- Machine learning performance
- Interactive weather, weekday, and date filters

## Key Findings

- Taxi trip frequency peaks around 6 PM.
- Temperature has a positive correlation of approximately 0.35 with hourly trip counts.
- Rain is associated with 4.48% more trips after temporal adjustment.
- Snow is associated with 10.63% fewer trips after temporal adjustment.
- Adding historical weather features did not improve Random Forest prediction performance on the selected test period.

## Recommendations

- Prioritize historical hourly and weekly demand patterns when planning taxi availability.
- Consider weather conditions as supplementary information rather than the primary forecasting factor.
- Collect data across additional seasons before generalizing the findings.
- Evaluate weather-enhanced models using longer observation periods.

## Limitations

- The study covers only two winter months.
- Weather measurements from a single location approximate conditions across New York City.
- Completed taxi trips are used as a proxy for demand.
- The analysis does not establish causal relationships.
- Mixed rain and snow observations are limited to 19 hours.
- Historical observed weather was used instead of real-time weather forecasts.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Open-Meteo API
- Google Colab
- Tableau Public

## Repository Files

| File | Description |
|---|---|
| NYC_Taxi_Weather_Analysis.ipynb | Data processing, analysis, and machine learning |
| NYC_Taxi_Weather_Dashboard.csv | Processed hourly dataset |
| ML_Model_Results.csv | Machine learning evaluation results |
| NYC_Taxi_Weather_Analytics.twbx | Interactive Tableau dashboard |
| README.md | Project documentation |

## How to Run

1. Download the Jupyter notebook from this repository.
2. Open the notebook in Google Colab.
3. Run all cells sequentially from a fresh runtime.
4. The notebook downloads the original datasets and generates the analysis.
5. Open the packaged Tableau workbook to explore the interactive dashboard.

An internet connection is required to retrieve the original data sources.

## Conclusion

This project demonstrates how raw transportation and weather data can be transformed into meaningful insights through data cleaning, integration, visualization, and machine learning.

The results suggest that temporal patterns are highly informative for predicting NYC yellow taxi trip counts, while the additional value of weather information depends on the data and modeling approach.

---

**Academic Project — CSS 330: Data Wrangling and Visualization**
