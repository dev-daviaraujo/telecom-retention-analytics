# Telecom Retention Analytics

**Advanced Analytics | Data Science | Machine Learning | Customer Retention Optimization**

## Project Overview

This project develops a data-driven customer retention strategy for a telecommunications company.

The main objective is to predict customer churn, estimate the incremental impact of retention campaigns, and optimize intervention decisions under a limited operational budget.

Rather than simply identifying customers with the highest probability of churn, the solution combines predictive modeling, uplift modeling, and economic optimization to identify customers who are both likely to churn and likely to respond positively to a retention action.

## Business Problem

The company cannot afford to contact its entire customer base.

The challenge is to determine:

- Which customers are most likely to churn?
- Which customers are persuadable through retention campaigns?
- Which retention action offers the highest expected economic return?
- How can the company maximize retention results while contacting no more than 10% of its customer base?

## Dataset

The project uses a fictional monthly customer-level telecommunications dataset.

The analysis considers customer behavior over a 12-month period.

The observation strategy is:

- **Months 1–5:** Pre-campaign customer information.
- **Month 6:** Intervention boundary and decision point.
- **Months 7–12:** Post-campaign outcome period.

Data preparation includes:

- Handling missing values and duplicates.
- Standardizing categorical variables.
- Converting numeric fields and date formats.
- Identifying suspicious values.
- Preventing data leakage by using only information available before the intervention.

## Analytical Methodology

The project follows a structured analytical workflow:

1. Data cleaning and exploratory data analysis.
2. Customer-level dataset construction.
3. Feature engineering.
4. Churn target definition.
5. Train, validation, and test splitting.
6. Predictive model development and evaluation.
7. Uplift modeling.
8. Customer Lifetime Value (LTV) estimation.
9. Retention action optimization.
10. Generation of customer-level recommendations.

## Churn Prediction Models

Three machine learning approaches are considered:

- Logistic Regression — interpretable baseline.
- Random Forest — nonlinear ensemble model.
- XGBoost — gradient boosting model.

Model selection considers the business context and the limited intervention capacity.

Evaluation focuses on metrics such as:

- ROC-AUC
- PR-AUC (Average Precision)
- Precision
- Recall
- F1-score
- Precision@10%

## Uplift Modeling

A T-Learner approach is used to estimate the incremental effect of retention actions.

The objective is to estimate the difference between the probability of churn without intervention and the probability of churn after an intervention.

This helps distinguish customers who are simply at risk from customers whose behavior may actually change because of a retention action.

Individual uplift estimates are treated as decision signals and require further validation through controlled experiments.

## Customer Lifetime Value (LTV)

The project estimates customer lifetime value using:

`LTV = Monthly Revenue × Gross Margin × Expected Customer Lifetime`

The illustrative assumptions include:

- Gross margin: 70%.
- Constant monthly churn hazard.
- No discount rate in the simplified calculation.
- Maximum modeled lifetime: 60 months.

These assumptions are explicit and should be recalibrated with real company financial data before production use.

## Retention Strategy Optimization

The decision engine evaluates the expected profit of each available action:

`Expected Profit = Uplift × LTV − Action Cost`

Illustrative intervention costs:

| Retention Action | Cost |
|---|---:|
| Agent Contact | R$15 |
| Upgrade | R$50 |
| Discount | R$120 |
| No Action | R$0 |

Customers are ranked according to expected economic value, subject to a maximum contact budget of 10% of the customer base.

## Key Business Insight

The customer with the highest churn probability is not necessarily the best customer to contact.

A successful retention strategy should prioritize customers who:

- Have a meaningful risk of churn.
- Are likely to respond to an intervention.
- Have a positive expected economic return after intervention costs.

The objective is to maximize retention profitability, not simply prediction accuracy.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Project Structure

```text
telecom-retention-project/
│
├── data/
│   └── raw/
│       └── telecom_retention.csv
│
├── notebooks/
│   ├── 01_telecom_retention_analysis.ipynb
│   └── analise_retencao.ipynb
│
├── outputs/
│   ├── customer_churn_predictions.csv
│   └── retention_action_recommendations.csv
│
├── reports/
│   └── telecom_retention_assessment.zip
│
├── requirements.txt
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/dev-daviaraujo/telecom-retention-analytics.git
cd telecom-retention-analytics
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the main analysis notebook inside the `notebooks/` directory.

## Limitations and Future Improvements

Potential improvements include:

- Validating uplift estimates through randomized controlled experiments.
- Incorporating customer satisfaction and service-quality data.
- Improving LTV with discounted cash flow assumptions.
- Deploying the scoring process as an automated monthly pipeline.
- Monitoring model performance and data drift.
- Integrating recommendations into CRM systems.

---

**Author:** Davi Araújo  
**GitHub:** [dev-daviaraujo](https://github.com/dev-daviaraujo)