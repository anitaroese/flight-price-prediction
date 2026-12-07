# ✈️ Buy Now or Wait? Predicting Flight Prices and Price Drops

**Status:** ✅ Completed (December 2026), final project for DTSC 3070 Intro to Machine Learning

## Overview
Airfare changes constantly, which makes it hard to know the best time to buy a ticket. This project uses linear models to predict U.S. domestic flight prices and to tell a traveler whether to **buy now** or **wait** for a price drop.

📄 [Final report (PDF)](docs/final_report.pdf) · [Project proposal](docs/project_proposal.pdf)

## Key Results
- **Fare prediction:** Ridge regression on the log of the fare predicts the test-set fare with a mean absolute error of **70.81 USD**, compared with 104.29 USD for a baseline that always predicts the median fare.
- **Price-drop prediction:** logistic regression finds a real but modest signal (test **ROC-AUC 0.67**, F1 0.43 for "wait").
- **Money saved:** following the classifier's advice saves an average of **5.95 USD per search**. That is **2.4×** as much as waiting on random searches (2.52 USD), and about **42%** of what perfect foresight would save (14.08 USD). These savings are an upper bound: they assume that a traveler who waits buys on the cheapest day of the following week.
- **Why a modest classifier still saves money:** 83% of its false alarms cost nothing, because the price simply stays the same. A correct "wait" saves 56.38 USD on average, while a wrong one costs 42.14 USD when the price rises.

## Goals
1. **Predict ticket prices** with linear and Ridge regression.
2. **Recommend when to buy** with logistic regression. Each search is labeled **"wait"** (1) if the same flight is offered at a lower fare within the next 7 days, and **"buy now"** (0) otherwise.

## Dataset
**[Flight Prices](https://www.kaggle.com/datasets/dilwong/flightprices)** (Kaggle)
- One-way U.S. domestic fares listed on Expedia, searched between April 16 and October 5, 2022.
- **82,138,753 rows** and **27 columns** (~31 GB), covering **5,999,739 unique itineraries** from 16 major U.S. airports.
- **Modeling subset:** every search for **six routes**, **3,479,806 searches** of 213,972 flights. Each flight is observed on about 16 search dates.

| Route | Avg. distance (mi) | Searches |
|---|---:|---:|
| BOS → LGA | 409 | 483,784 |
| ORD → LGA | 764 | 546,060 |
| CLT → ORD | 973 | 448,594 |
| DFW → LAX | 1,494 | 612,390 |
| ATL → LAX | 2,145 | 709,809 |
| LAX → BOS | 2,711 | 679,169 |

> The dataset is too large to store on GitHub. Download `itineraries.csv` from Kaggle and place it in the project folder, then run the notebooks in order.

## Approach
- **Handling a 31 GB file:** DuckDB scans the full CSV without loading it into memory, and extracts the six routes and builds the "wait" label with a SQL window over each flight's next 7 days.
- **Features:**
  - days until departure and its square
  - travel time
  - route
  - flight and search day of week, and flight month
  - nonstop and basic economy flags
  - seat-availability flags
  - one indicator per airline

  The classifier also uses the current fare.
- **Pipeline (scikit-learn):** a `ColumnTransformer` imputes and scales the numeric features, one-hot encodes the categorical ones, and turns the airline names into tokens. It feeds a `Pipeline`, tuned with `GridSearchCV`.
- **Validation without leakage:**
  - The train/test split is by search date: training before Aug 25, 2022, and testing from Sep 1, 2022, with a 7-day gap.
  - Hyperparameters are tuned with 5-fold `TimeSeriesSplit` cross-validation, with a gap of at least 8 days between training and validation.
- **Models:**
  - DummyRegressor (median), LinearRegression and Ridge, each on the raw and on the log fare.
  - DummyClassifier ("always buy now") and LogisticRegression with balanced class weights.

## Results

### Fare prediction (test set, September 2022)

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| Dummy (median) | 104.29 | 128.83 | −0.03 |
| Linear regression (raw fare) | 84.27 | 110.14 | 0.25 |
| Linear regression (log fare) | 70.85 | 99.08 | 0.39 |
| **Ridge, α = 1000 (log fare)** | **70.81** | **98.99** | **0.39** |

- **The log target helps:** modeling the log of the fare improves every metric.
- **Regularization barely matters:** with about 45 features and 2.6 million training searches, Ridge performs almost the same as plain linear regression.
- **No overfitting:** the training MAE is 73.12 USD. The lower test R² comes from the seasonal shift, because September fares vary less.

### Price-drop prediction (test set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Always buy now | 0.715 | 0 | 0 | 0 | 0.500 |
| **Logistic regression (C = 1)** | 0.662 | 0.415 | 0.450 | **0.431** | **0.672** |

The baseline's higher accuracy only reflects that most searches are "buy now". The ROC-AUC is the same on training and test data (0.676 vs. 0.672), so the model does not overfit.

### Savings vs. always buying now (test set, upper bound)

| Strategy | Avg. savings per search | % of total fares |
|---|---:|---:|
| Always buy now | 0.00 USD | 0.00% |
| Random waiting (same rate as the model) | 2.52 USD | 1.02% |
| **Model** | **5.95 USD** | **2.40%** |
| Perfect foresight | 14.08 USD | 5.68% |

### What drives the predictions
- **Fare:** the **route** and the **airline** set the price level.
  - Routes: LAX→BOS +56% and BOS→LGA −42%, relative to the other routes.
  - Airlines: Frontier −32% and Spirit −22%, while Alaska is +20%.
  - Season: June flights are about 16% more expensive and September flights about 12% cheaper.
- **Price drop:** the chance of a drop follows an **inverted U** with days until departure. Drops are rare just before departure and most likely a few weeks ahead. Expensive tickets (odds ratio 1.55 per SD) and some airlines (Spirit 1.79) are more likely to get cheaper.

### Figures
- [Average fare and share of "wait" by days until departure](figures/days_vs_targets.pdf)
- [Actual vs. predicted fare](figures/reg_actual_vs_predicted.pdf)
- [Confusion matrix and ROC curve](figures/clf_confusion_roc.pdf)
- [Savings by strategy](figures/savings.pdf)
- [Fare model coefficients](figures/coef_regression.pdf) · [Price-drop model coefficients](figures/coef_classification.pdf)

![Average fare by days until departure](figures/fare_vs_days.png)

## Limitations
- **The savings are an upper bound:** they assume a traveler who waits buys on the cheapest day of the next week, and they ignore sold-out flights.
- **Narrow coverage:** six routes and one season (April–September 2022). The shift from summer to September already lowered F1.
- **Linear models only:** they can't capture interactions, such as a lead-time effect that differs by airline, unless those are added as features.

## Project Structure
```
flight-price-prediction/
├── 01_dataset_overview.ipynb   # dataset size, structure, and first exploration (1% sample)
├── 02_route_extraction.ipynb   # DuckDB extraction of the six routes and the "wait" label
├── 03_EDA.ipynb                # exploratory data analysis of the modeling data
├── 04_models.ipynb             # pipelines, CV, regression, classification, savings, coefficients
├── docs/                       # project proposal and final report (PDF)
├── figures/                    # saved plots used in the report
├── models/                     # saved final pipelines (joblib)
├── reports/                    # LaTeX source of the final report and bibliography
├── .gitignore
└── README.md
```

To reuse the saved models:
```python
import joblib
fare_model = joblib.load("models/fare_ridge_log_pipeline.joblib")   # predicts the fare in USD
wait_model = joblib.load("models/wait_logreg_pipeline.joblib")      # predicts 1 = wait, 0 = buy now
```
Both pipelines expect the engineered feature columns built in `04_models.ipynb` (section 2).

## Tools
Python 3.14 · pandas · NumPy · DuckDB · scikit-learn · Matplotlib · joblib · Jupyter (Anaconda)

## Author
**Anita Roese**, Computer Science, Xavier University of Louisiana
[LinkedIn](https://linkedin.com/in/anitaroese) · [GitHub](https://github.com/anitaroese)
