# DS-BIU: predicting US flight delays

Coursework for the Tabular Data Science course (course 858954701), Bar-Ilan University. Three Jupyter notebooks, built in Google Colab, that analyse and model delays of US domestic flights.

Dataset: [Flight Delays (Kaggle)](https://www.kaggle.com/datasets/joelmott/flight-delays-dataset). It is over 25 MB, so it is not in the repo; the notebooks load it from Google Drive.

## Notebooks

### 1. Exploration and baseline: `BIU_DS.ipynb`

- Distribution of delays: most flights leave on time or with small delays.
- Delay against time of day, airline, distance and month
- Correlation heatmap: departure and arrival delay are strongly correlated.
- Baseline regression pipeline and its error analysis

### 2. Improving the model: `BIU_DS_2.ipynb`

- Error analysis of the baseline: over- and under-estimation, and MSE by delay range
- Feature correlations. Arrival and departure delay have r ≈ 0.96, fitting `y ≈ 6.19 + 0.92x`.
- Feature engineering, including US holidays, and a retrained model

### 3. Final project, pattern mining: `ex4/ex4.ipynb`

- Imputation of missing values and preparation of categorical features
- Association-rule mining with Apriori to find patterns linked to arrival delays, such as specific airlines, airports and times
- Linear regression and XGBoost, with and without the mined patterns, compared by feature importance
- Data: `ex4/adc_2.csv`, `ex4/adc_3.csv` and `ex4/adc_4.csv`

## Run

Open a notebook in Google Colab or Jupyter, then install the dependencies:

```bash
pip install -r requirements.txt
```

The final project has its own `ex4/requirements.txt`.
