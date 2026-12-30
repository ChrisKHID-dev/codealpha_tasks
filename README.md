# CodeAlpha Data Science Internship

Four data science projects in Python, completed for the CodeAlpha internship. Each one is a Jupyter notebook that goes from raw data to conclusions, including the limitations of the results.

| Project | Question | Main result |
|---|---|---|
| [Iris flower classification](CodeAlpha_IrisFlowersClassification/iris_flowers_classification.ipynb) | Can we identify an iris species from its measurements? | 91.1% accuracy on 45 unseen flowers (logistic regression) |
| [Unemployment analysis](CodeAlpha_UnemploymentAnalysis/unemployment_in_india.ipynb) | How did Covid-19 affect unemployment in India? | The rate rose from an average of 7.6% before Covid to 23.8% in April and May 2020 |
| [Car price prediction](CodeAlpha_CarPricePrediction/car_price_prediction.ipynb) | What is a used car worth? | R² of 0.91 on 50 unseen cars, with an average error of about 15% |
| [Sales prediction](CodeAlpha_SalesPrediction/sales_prediction.ipynb) | How does advertising spend relate to sales? | R² of 0.994 on 50 unseen markets, on an unusually tidy teaching dataset |

## Key findings

**Iris flower classification**
- Setosa was always identified correctly. All four errors were between versicolor and virginica, whose measurements overlap.
- Petal measurements alone work about as well as all four measurements.

**Unemployment analysis**
- Employment fell by about 31% between February and April 2020 in areas with complete data. Many people also left the labour force, so the unemployment rate understates the shock.
- The impact varied widely by state. Rates are weighted by labour force, so large states count for more than small ones.

**Car price prediction**
- The dataset also contains 101 motorbikes and scooters, which were removed to leave 198 cars.
- Each extra year of age is linked to a price about 9.5% lower. A linear model on log prices beat random forest and gradient boosting.

**Sales prediction**
- TV advertising shows diminishing returns, and works better alongside radio. Newspaper spend shows no clear link with sales.
- Such a close fit is unlikely with real company data, so the dataset may be simulated or simplified.

## Running the notebooks

Tested with Python 3.13. From the folder containing this README:

```bash
python3 -m venv vm
source vm/bin/activate        # Windows: vm\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Then open a notebook and choose **Run All**. The datasets are included, and each notebook reads the CSV file in its own folder.

## Datasets

- [Iris](https://www.kaggle.com/datasets/saurabh00007/iriscsv)
- [Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)
- [Used car prices](https://www.kaggle.com/datasets/vijayaadithyanvg/car-price-predictionused-cars)
- [Advertising](https://www.kaggle.com/datasets/bumba5341/advertisingcsv)

## Tools

pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn, statsmodels and Jupyter.
