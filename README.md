# Consumer Lending Risk Insights Through Data-Driven Analytics

## Project Overview

This project uses exploratory data analysis (EDA) and statistical hypothesis testing to understand the factors associated with loan repayment difficulties. The goal is to turn applicant and previous-loan information into clear, evidence-based insights that can support better credit-risk decisions.

The analysis is designed around two business priorities:

- Reduce the risk of approving applicants who may experience payment difficulties.
- Avoid unnecessarily rejecting applicants who are likely to repay.

> **Target definition:** `TARGET = 1` indicates payment difficulties (default or significantly delayed instalments). `TARGET = 0` indicates repayment on time.

## Business Objectives

- Understand applicant demographics, financial characteristics, employment details and loan attributes.
- Compare applicants with and without payment difficulties.
- Explore the relationship between current applications and previous loan history.
- Identify variables associated with higher or lower default rates.
- Use statistical tests to assess whether selected patterns are statistically significant.
- Translate findings into practical credit-policy recommendations.

## Datasets

The project uses the following datasets supplied for the case study:

| Dataset | Description | Important fields |
|---|---|---|
| `credit_risk_applicants.csv` | Current loan applicant information | `SK_ID_CURR`, `TARGET`, income, credit amount, age, education, employment, external scores |
| `credit_risk_previous_loans.csv` | Previous loan applications made by applicants | `SK_ID_CURR`, contract status, previous credit amount, application amount, loan purpose |
| `credit_risk_metadata.csv` | Descriptions and context for dataset variables | Variable names, meanings and data types |

The two loan datasets are connected using `SK_ID_CURR`. An applicant can have multiple previous-loan records, so repeated `SK_ID_CURR` values in the previous-loans dataset are expected and should not automatically be treated as duplicate records.

**Data availability:** The raw datasets are not included in this repository by default. Add them locally in the `data/` folder if you have permission to share them. Do not upload confidential, licensed or otherwise restricted data.

## Project Workflow

1. **Data understanding** – inspect dataset dimensions, columns, data types, distributions and variable definitions.
2. **Data cleaning** – review missing values, duplicates, outliers and unusual values; document decisions before changing data.
3. **Feature preparation** – derive useful fields such as age and employment duration where appropriate, and connect previous-loan information to current applicants.
4. **Univariate EDA** – examine income, credit amount, age, annuity, education and employment.
5. **Bivariate EDA** – compare `TARGET` across financial, demographic, housing, occupation and external-score variables.
6. **Multivariate EDA** – examine combinations such as income × credit × default and age × occupation × default.
7. **Correlation analysis** – inspect relationships among numerical variables and interpret them as associations, not proof of causation.
8. **Hypothesis testing** – evaluate selected business questions using suitable statistical tests.
9. **Business recommendations** – translate the findings into credit assessment and verification recommendations.

## Key EDA Areas

The notebook is structured to explore:

- Applicant repayment outcome (`TARGET`) and class distribution.
- Income, requested credit, annuity and goods price.
- Age and employment duration.
- Education, occupation and housing characteristics.
- External risk-score variables (`EXT_SOURCE_1`, `EXT_SOURCE_2`, `EXT_SOURCE_3`).
- Previous loan outcomes, including rejected applications.
- Correlations among important numerical features.

## Hypothesis Testing

The case study asks the following questions:

1. Do applicants with payment difficulties have lower income than applicants who repay on time?
2. Is the default rate associated with gender?
3. Is education level associated with default?
4. Are previous loan rejections associated with a higher current default rate?
5. Is the company's default rate higher than an industry benchmark?

Depending on the question and data structure, the notebook uses or considers tests such as an independent-samples t-test, chi-square test and one-sample proportion test.

Each test should report its null and alternative hypotheses, reason for choosing the test, assumptions, test statistic, p-value and a plain-language business interpretation.

**Important limitation:** The industry benchmark question requires a reliable benchmark rate and a clearly stated source and time period. A benchmark should not be guessed. If no verified benchmark is available, mark that test as pending rather than reporting an unsupported conclusion.

## Preliminary Findings

The saved analysis outputs indicate:

- The applicant dataset contains **307,511 records**.
- The target distribution is approximately **91.93% `TARGET = 0`** and **8.07% `TARGET = 1`**.
- The external score fields show negative correlations with `TARGET` in the saved analysis. These are associations and should not be interpreted as causal effects.
- The previous-loan dataset contains multiple records per applicant; this is expected because applicants may have applied for more than one earlier loan.

These figures are preliminary outputs from the working analysis. Re-run the notebook from top to bottom before treating every result as final. In particular, verify the saved hypothesis-test outputs and complete any analysis cells that have not yet been executed.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy / statistical testing functions

The notebook uses Python-based data analysis and visualisation. Add or update the exact package versions in a `requirements.txt` file if you create one for reproducibility.

## Repository Structure

A suggested GitHub structure is:

```text
consumer-lending-risk-insights/
│
├── README.md
├── notebooks/
│   └── Consumer_Lending_Risk_EDA_Notebook.ipynb
│
├── data/
│   └── (place permitted input datasets here; do not commit restricted data)
│
├── reports/
│   ├── Consumer_Lending_Risk_Insights_Presentation.pptx
│   └── Consumer_Lending_Actionable_Credit_Policy_Strategy.docx
│
├── visualizations/
│   └── (exported charts used in the README or reports)
│
├── requirements.txt
└── .gitignore
```

Adjust the file names and folders to match the files actually committed to your repository.

## How to Run

1. Clone or download this repository.
2. Create and activate a Python virtual environment (recommended).
3. Install the required packages.
4. Place the permitted input CSV files in the expected `data/` directory.
5. Open the notebook in Jupyter Notebook, JupyterLab or Google Colab.
6. Update the notebook's file paths if your folder structure differs.
7. Run all cells from top to bottom and review the outputs.

Example setup:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install pandas numpy matplotlib scipy jupyter
jupyter notebook
```

## Business Recommendations

The analysis is intended to inform a balanced credit-review process:

- Assess repayment capacity using income, requested credit and instalment affordability together.
- Consider external risk scores as supporting indicators rather than as the only approval criterion.
- Review employment information and investigate unusual or inconsistent values.
- Use previous loan history as one input to a broader assessment; a past rejection alone should not automatically determine the current decision.
- Monitor approval and repayment outcomes over time and periodically review policy performance.
- Avoid making adverse lending decisions solely on sensitive or demographic characteristics such as gender.

These are analytical recommendations, not a validated automated credit-scoring model. Any production lending policy should undergo legal, compliance, fairness and model-risk review.

## Limitations and Responsible Use

- Statistical association does not establish causation.
- Large datasets can produce very small p-values for small differences; business effect size and practical significance should also be considered.
- Some categories may have very small sample sizes, so assumptions for statistical tests must be checked.
- The industry-benchmark test cannot be completed without a verified benchmark.
- This project is for educational analysis and should not be used by itself to approve or reject real loan applicants.

## Project Deliverables

- Jupyter Notebook containing data preparation, EDA and hypothesis testing.
- Presentation summarising key insights and recommendations.
- Actionable credit-policy strategy document.

## Author

**Uttkarsh Chavan**

Educational project – Consumer Lending Risk Analytics.
