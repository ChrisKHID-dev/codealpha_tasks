# Sales Prediction from Advertising Spend

CodeAlpha Data Science Internship, Task 4

Predicts product sales from TV, radio and newspaper advertising budgets, and looks at how changes in spending relate to sales.

**Notebook:** [sales_prediction.ipynb](sales_prediction.ipynb)

## Data

[Advertising.csv](Advertising.csv) has advertising spend and sales for 200 markets ([source on Kaggle](https://www.kaggle.com/datasets/bumba5341/advertisingcsv)). The file doesn't state its units, so I assume the usual description: spend in thousands of dollars and sales in thousands of units.

## Method

1. Fit a simple linear regression and check its errors, which show a clear curve.
2. Add two features: the square root of TV spend (diminishing returns), and that value multiplied by radio spend (the two channels boosting each other).
3. Compare models using repeated cross-validation on 150 markets.
4. Test the chosen model on the 50 unseen markets.

## Results

| Model | Cross-validated error (RMSE, thousands of units) |
|---|---|
| **Linear regression with the two added features** | **0.48** |
| Random forest | 0.87 |
| Linear regression: TV and radio | 1.70 |
| Baseline (always the average) | 5.19 |

On the test set, the chosen model reaches an R² of 0.994, with an average error of about 340 units.

- TV has diminishing returns, and works better alongside radio.
- At average spending, an extra $10,000 on radio is linked to about 2,100 more units, against about 380 for TV.
- Newspaper spend shows no clear link with sales once TV and radio are included.

## Limitations

A fit this close is unusual for real sales, so the dataset may be simulated or simplified. The results show links, not proof of cause, so budget changes should be tested first. With no dates in the data, the model predicts sales for a given budget and can't forecast over time.

## Running it

Follow the [setup steps in the main README](../README.md#running-the-notebooks), then open the notebook and choose **Run All**.
