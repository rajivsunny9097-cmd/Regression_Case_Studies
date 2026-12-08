# Residential Rental Price Prediction Using Multiple Linear Regression

A beginner-friendly regression case study that studies how property characteristics and locality relate to monthly residential rent. The project uses Python, Pandas, Scikit-learn's train-test split utility, and Statsmodels OLS regression.

> **Dataset requirement:** The uploaded notebook reads an Excel file named `Residential_Rental_Price_Regression.xlsx`. That dataset was not included with the uploaded notebook. Add the dataset to the repository's `data/` folder (if you are permitted to share it), or update the notebook's file path before running it. Do not upload private or restricted data.

## Project objectives

The notebook answers four questions:

1. Which predictors are statistically significant in explaining monthly rent, and how can their relative importance be ranked?
2. How well does the fitted regression model explain variation in monthly rent?
3. How much additional rent is associated with a property that has 50 additional square feet, keeping other predictors constant?
4. What is the estimated rent difference between the Outer and Central locality zones?

## Repository structure

```text
residential-rental-price-regression/
├── README.md
├── requirements.txt
├── data/
│   └── Residential_Rental_Price_Regression.xlsx
└── notebooks/
    └── General_Regression_CaseStudy.ipynb
```

The notebook currently refers to a Google Colab sample-data location:

```python
df = pd.read_excel('/content/sample_data/Residential_Rental_Price_Regression.xlsx')
```

If you store the Excel file in the suggested `data/` folder, change that line to:

```python
df = pd.read_excel('../data/Residential_Rental_Price_Regression.xlsx')
```

Run the notebook from its `notebooks/` directory for this relative path to work.

## Dataset fields used

The notebook expects the following columns:

| Column | Role |
|---|---|
| `Monthly_Rent_INR` | Target variable (monthly rent in INR) |
| `Carpet_Area_sqft` | Property carpet area in square feet |
| `Distance_to_CBD_km` | Distance to the central business district in kilometres |
| `Property_Age_years` | Property age in years |
| `Furnishing_Status` | Categorical furnishing information |
| `Locality_Zone` | Categorical locality zone |

The notebook also uses dummy/indicator variables for the categorical predictors. It uses `drop_first=True` to omit a reference category and avoid including a redundant dummy for every category.

## Workflow

1. Import the required Python libraries.
2. Load the residential rental dataset from Excel.
3. Separate the predictors (`X`) from the target (`y = Monthly_Rent_INR`).
4. Convert `Furnishing_Status` and `Locality_Zone` into dummy variables.
5. Combine the numeric predictors and dummy variables.
6. Split the observations into training and test subsets using `test_size=0.2` and `random_state=20`.
7. Add a constant and fit an Ordinary Least Squares (OLS) regression model using Statsmodels.
8. Interpret coefficients, t-statistics, p-values, confidence intervals, and R-squared.

## Model results recorded in the notebook

The notebook contains a saved Statsmodels OLS summary with these training-set results:

| Metric / predictor | Recorded result |
|---|---:|
| Observations used to fit OLS | 800 |
| R-squared | 0.832 |
| Adjusted R-squared | 0.831 |
| F-statistic | 654.6 |
| Prob (F-statistic) | 3.56e-303 |

The recorded model summary reports the following predictor coefficients and p-values:

| Predictor | Coefficient | t-statistic | p-value shown | Significant at 0.05? |
|---|---:|---:|---:|---|
| `Carpet_Area_sqft` | 30.2505 | 55.178 | <0.001 | Yes |
| `Distance_to_CBD_km` | -786.6497 | -15.521 | <0.001 | Yes |
| `Property_Age_years` | 12.6322 | 0.556 | 0.579 | No |
| `Furnishing_Status_Unfurnished` | 266.0159 | 0.874 | 0.383 | No |
| `Locality_Zone_Outer` | approximately -10,590 | -27.610 | <0.001 | Yes |
| `Locality_Zone_Suburban` | -6,786.4886 | -18.720 | <0.001 | Yes |

The notebook's ranking compares the **absolute t-statistics** of statistically significant terms:

1. `Carpet_Area_sqft`
2. `Locality_Zone_Outer`
3. `Locality_Zone_Suburban`
4. `Distance_to_CBD_km`

This is the ranking method used in the case study. Absolute t-statistics indicate strength of evidence relative to standard error; they are not a universal measure of practical feature importance.

### Business interpretations recorded in the notebook

- **Model fit:** R-squared of 0.832 means that 83.2% of the variation in monthly rent is explained by the predictors in the fitted training model.
- **50 sq. ft. additional carpet area:** The estimated coefficient is INR 30.2505 per additional square foot. The notebook calculates an estimated difference of `50 × 30.2505 = INR 1,512.525`, keeping other predictors constant.
- **Outer to Central locality:** `Locality_Zone_Outer` has an estimated coefficient of approximately -INR 10,590 relative to the Central reference category. The model therefore estimates that an otherwise comparable Outer-zone property has about INR 10,590 lower monthly rent than a Central-zone property.

These are associations estimated by the regression model, not proof that changing a property's area or location alone causes the rent change.

## Important interpretation and validation notes

- The notebook creates an 80/20 train-test split, but the saved OLS model is fitted on `x_train` and `y_train` only. The displayed R-squared is therefore the **training R-squared**, not a held-out test-set performance metric.
- To assess predictive performance on unseen data, calculate test-set metrics such as R-squared, MAE, and RMSE using `x_test` and `y_test`. The current notebook does not show those calculations.
- The saved OLS summary notes a large condition number (5.87e+03), which can indicate multicollinearity or numerical scaling issues. Investigate this before relying on coefficient estimates.
- The OLS summary also reports a Jarque-Bera p-value of 0.00863. This suggests residual normality may be questionable under that diagnostic. Review residual plots and model assumptions.
- The saved output reports 800 observations in the fitted model. Re-run the notebook against the dataset you intend to publish and confirm the output matches.
- The baseline/reference levels for categorical variables depend on the category ordering used by Pandas when `get_dummies(..., drop_first=True)` is applied. Verify the actual categories and reference levels in your dataset before interpreting dummy coefficients.
- The original notebook imports plotting libraries but does not contain completed visual analysis or residual diagnostic plots. Those can be added as an extension.

## How to run

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd residential-rental-price-regression
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the Excel dataset

Place `Residential_Rental_Price_Regression.xlsx` inside `data/`, if sharing is permitted, and update the notebook path as shown above.

### 5. Launch Jupyter

```bash
jupyter notebook
```

Open `notebooks/General_Regression_CaseStudy.ipynb` and run the cells from top to bottom.

## Technologies used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Suggested GitHub repository details

**Repository name:** `residential-rental-price-regression`

**Description:** `A Python multiple linear regression case study exploring residential rent drivers using OLS, categorical encoding, coefficient significance, and model interpretation.`

**Suggested topics:**

`python` `regression` `linear-regression` `multiple-linear-regression` `statistics` `data-analysis` `pandas` `statsmodels` `scikit-learn` `jupyter-notebook`

## Future improvements

- Add test-set R-squared, MAE, and RMSE.
- Add actual-vs-predicted and residual diagnostic plots.
- Check multicollinearity using a correlation matrix or Variance Inflation Factor (VIF).
- Compare conventional and robust standard errors if regression assumptions are violated.
- Document the dataset source, licence, and data dictionary.
- Add a short section explaining the reference categories used for dummy encoding.

---

**Project type:** Educational regression case study  
**Model:** Ordinary Least Squares (multiple linear regression)  
**Target:** `Monthly_Rent_INR`
