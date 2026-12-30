# Iris Flower Classification

CodeAlpha Data Science Internship, Task 1

Predicts the species of an iris flower (setosa, versicolor or virginica) from the length and width of its sepals and petals.

**Notebook:** [iris_flowers_classification.ipynb](iris_flowers_classification.ipynb)

## Data

[Iris.csv](Iris.csv) has 150 flowers, 50 of each species ([source on Kaggle](https://www.kaggle.com/datasets/saurabh00007/iriscsv)). I removed the `Id` column, which gives away the species because the file is sorted, and 3 repeated rows. That leaves 147 flowers.

## Method

1. Explore how well petal and sepal sizes separate the species.
2. Set aside 45 flowers for testing, balanced by species.
3. Compare logistic regression, k-nearest neighbours, a decision tree and a support vector machine using repeated cross-validation on the other 102.
4. Test the chosen model once on the 45 unseen flowers.

## Results

| Measure | Result |
|---|---|
| Chosen model | Logistic regression |
| Cross-validated accuracy | 97.9% |
| Test accuracy | 91.1% (41 of 45), 95% confidence interval 79% to 96% |
| Baseline (always one species) | 34.3% in cross-validation |

- Every setosa was classified correctly. All four errors were between versicolor and virginica, whose measurements overlap.
- Petal measurements alone do about as well as all four (97.8% in cross-validation). Sepals alone reach 82.5%.

## Limitations

The dataset is small, so the exact accuracy is uncertain. The model knows only these three species and will assign one of them to any flower.

## Running it

Follow the [setup steps in the main README](../README.md#running-the-notebooks), then open the notebook and choose **Run All**.
