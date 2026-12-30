# Unemployment Analysis in India

CodeAlpha Data Science Internship, Task 2

Explores monthly unemployment across Indian states from May 2019 to June 2020, with a focus on the impact of Covid-19.

**Notebook:** [unemployment_in_india.ipynb](unemployment_in_india.ipynb)

## Data

[unemployment_in_india.csv](unemployment_in_india.csv) has monthly estimates of unemployment, employment and labour participation for rural and urban areas in 28 regions ([source on Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)). After removing 28 blank rows, 740 remain.

## Method

1. Clean the column names, dates and blank rows.
2. Weight rates by labour force, so large states count for more than small ones.
3. Compare the months before Covid (May 2019 to February 2020) with the lockdown months (April and May 2020). March is kept separate because lockdown began on 25 March.
4. Compare states, and rural and urban areas, and check whether the rise was widespread using a Wilcoxon signed-rank test.

## Results

| Unemployment rate | Before Covid | April and May 2020 | June 2020 |
|---|---|---|---|
| All | 7.6% | 23.8% | 11.0% |
| Rural | 6.9% | 23.0% | 10.6% |
| Urban | 8.9% | 25.7% | 12.1% |

- Unemployment rose in 46 of 54 region-area pairs.
- In areas with complete data, employment fell by about 31% from February to April 2020. Many people also left the labour force, so the unemployment rate understates the shock.
- Puducherry, Jharkhand, Tamil Nadu and Bihar had the largest rises. Haryana and Tripura already had high rates before Covid.

**For policy,** this suggests targeting support by state, covering rural as well as urban workers, and tracking employment and participation alongside unemployment.

## Limitations

The data covers only 14 months, so it can't confirm seasonal patterns or show the full recovery. Some region-months are missing. This is a before-and-after comparison, so it doesn't prove what caused the rise.

## Running it

Follow the [setup steps in the main README](../README.md#running-the-notebooks), then open the notebook and choose **Run All**.
