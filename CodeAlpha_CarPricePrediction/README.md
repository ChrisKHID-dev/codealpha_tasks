# Used Car Price Prediction

CodeAlpha Data Science Internship, Task 3

Predicts the selling price of a used car from its showroom price, age, mileage, fuel type, transmission, seller type and brand.

**Notebook:** [car_price_prediction.ipynb](car_price_prediction.ipynb)

## Data

[car_data.csv](car_data.csv) has 301 vehicle listings ([source on Kaggle](https://www.kaggle.com/datasets/vijayaadithyanvg/car-price-predictionused-cars)). I removed 2 duplicate rows and 101 motorbikes and scooters, leaving 198 cars. The file doesn't state its currency, so prices are assumed to be in lakhs of rupees (1 lakh = 100,000).

## Method

1. Separate cars from two-wheelers, calculate each car's age and work out its brand from the model name.
2. Set aside 50 cars for testing.
3. Compare linear regression (with and without log prices), random forest and gradient boosting using repeated cross-validation on the other 148.
4. Test the chosen model on the 50 unseen cars.

## Results

| Measure | Test result |
|---|---|
| Chosen model | Linear regression (ridge) on log prices |
| R² | 0.91 |
| Average error | 0.91 lakhs, or about 15% |

Comparing otherwise similar cars:
- Each extra year of age is linked to a price about 9.5% lower.
- Each extra 10,000 km is linked to a price about 2.5% lower.
- Diesel cars sell for about 23% more than petrol cars.
- Brand adds little, partly because the showroom price already reflects it.

## Limitations

The data covers four brands and ends in 2018. Predictions for luxury cars are unreliable: the largest error was a Land Cruiser, predicted at 25.9 lakhs against an actual 35.0. Horsepower, condition and service history aren't in the data.

## Running it

Follow the [setup steps in the main README](../README.md#running-the-notebooks), then open the notebook and choose **Run All**.
