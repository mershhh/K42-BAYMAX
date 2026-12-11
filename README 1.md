# King County House Price Prediction

**Course:** Introduction to Data Science, SY 2026–2027
**Section / Group:** K42 - BayMax
**Members:** Berdan, Costanilla, Ligutom

## Overview

This project predicts house sale prices in King County, Washington, from property characteristics such as living area, lot size, bedrooms, bathrooms, condition, view, waterfront and location. The target is `log_price` (the natural log of the sale price), and results are converted back to US dollars for interpretation.

The project has two parts:

1. **Jupyter notebook (official analysis):** data checks, exploratory analysis, statistical tests, feature preparation, model training, 5-fold cross-validation, test-set comparison and error analysis.
2. **Website (demo):** a browser dashboard for filtering the housing records and getting an estimated price.

> **Note:** The website trains its own simplified ridge regression in the browser, using a slightly different set of features. It is an interactive demonstration only. **The official results reported in the manuscript come from the notebook.**

## Folder Structure

```
.
├── README.md
├── requirements.txt
├── KC_House_Price_Prediction.ipynb   # main analysis notebook
├── KC_housing_clean.csv              # cleaned dataset used by the notebook and website
├── data/
│   └── KC_housing_data_raw.csv       # original raw dataset
└── website/
    ├── index.html
    ├── app.js
    └── styles.css
```

## Dataset

- **Source:** House sales in King County, Washington (USA), May–July 2014. Public dataset from Kaggle: _add the dataset link here_.
- **Raw data:** `data/KC_housing_data_raw.csv`, 4,600 rows × 18 columns.
- **Cleaned data:** `KC_housing_clean.csv`, 4,541 rows × 22 columns. Rows with invalid values (for example, a sale price of 0) were removed.
- **Engineered columns:**

| Column | Description |
|---|---|
| `log_price` | Natural log of `price` (model target) |
| `log_sqft_lot` | Natural log of `sqft_lot` |
| `house_age` | 2014 − `yr_built` |
| `was_renovated` | 1 if the house was ever renovated, else 0 |
| `has_basement` | 1 if `sqft_basement` > 0, else 0 |
| `zipcode` | Extracted from `statezip` |
| `city_grouped` | City with rare cities merged (44 → 30 groups) |

The data is publicly available and contains no confidential records.

## Methods

- **Data preparation:** checks for missing values, duplicates and logical consistency, plus IQR outlier screening. Outliers were kept and handled with the log transform.
- **Exploratory analysis:** distributions, price against size, price by category and location, and a correlation heatmap.
- **Statistical analysis:** Pearson and Spearman correlations, Welch t-test and Mann-Whitney U, one-way ANOVA and Kruskal-Wallis, normality checks and VIF for multicollinearity.
- **Features:** 9 numeric (scaled), 3 binary and `city_grouped` (one-hot encoded). `sqft_above`, `house_age`, `yr_renovated`, `zipcode` and `date` were dropped to avoid collinearity and redundancy.
- **Split:** 80/20 train/test, stratified by price quartile, with `random_state = 42`.
- **Models:** Mean baseline (DummyRegressor), Linear Regression, Ridge, Lasso, Random Forest and Gradient Boosting, each in a scikit-learn `Pipeline`.
- **Evaluation:** 5-fold cross-validation on the training set, then one evaluation on the test set using RMSE, MAE, R² and MAPE, with errors in both log scale and USD.
- **Error analysis:** residual plots, plus errors broken down by price quartile and by city, and the 10 worst predictions.

## Results

| Model | Test R² (log) | MAE (USD) | MAPE (%) |
|---|---|---|---|
| _Best model_ | _fill in_ | _fill in_ | _fill in_ |

_Copy these values from the notebook output (Section 8) so that they match the manuscript._

## How to Run

### 1. Notebook

Requirements: Python 3.9 or later.

```bash
git clone https://github.com/USERNAME/REPO-NAME.git
cd REPO-NAME
pip install -r requirements.txt
jupyter notebook KC_House_Price_Prediction.ipynb
```

Then run all cells (**Kernel → Restart & Run All**). Keep `KC_housing_clean.csv` in the same folder as the notebook.

### 2. Website

The website reads the CSV, so it has to run through a web server. Opening `index.html` directly won't load the data.

**Option A: local server.** From the repository root, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/website/>.

**Option B: online.** The live site is on GitHub Pages: _add your GitHub Pages link here_.

## Limitations

- Only covers 2014 sales from about three months, so the model doesn't capture current market conditions.
- Location is limited to city level, with no latitude or longitude.
- Luxury and waterfront properties are rare, so errors are larger for the most expensive houses.
- Price estimates are educational and aren't professional appraisals.

## License / Academic Use

Submitted as a course requirement for Introduction to Data Science, College of Information Technology, University of Negros Occidental–Recoletos, Inc.
