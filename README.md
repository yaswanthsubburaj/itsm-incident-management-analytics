# ITSM Incident Management Analytics – ABC Tech

A data analysis and machine learning project exploring how historical IT service desk incident data can support incident prioritisation, incident-volume forecasting, and automatic ticket classification.

## Project Overview

ABC Tech is a mid-sized organisation operating in the IT-enabled business segment. The organisation receives approximately 22,000–25,000 IT incidents/tickets on average. Despite established ITIL-based processes, customer survey feedback identified incident management as an area requiring improvement.

This project analyses historical incident records to investigate opportunities for better prioritisation, resource planning, and ticket handling.

## Project Objectives

The project investigates four objectives:

1. **High-priority ticket prediction** – identify incidents belonging to Priority 1 and Priority 2.
2. **Incident-volume forecasting** – analyse incident trends and forecast future monthly incident volumes to support resource and technology planning.
3. **Automatic ticket tagging** – predict incident Priority and Configuration Item Category (`CI_Cat`) to explore reducing manual categorisation and reassignment.
4. **RFC and asset failure investigation** – assess whether the available data supports predicting Request for Change (RFC) occurrences and possible ITSM asset failures or misconfigurations.

> **Objective 4 status:** This objective was investigated but not implemented as a predictive model. Approximately 98.8% of RFC-related values were missing, and the dataset did not contain an explicit asset-failure or misconfiguration target.

## Dataset

The notebook reads a local file named `dataset_list.csv`.

The incident dataset includes fields relating to:

- Configuration items and categories
- Incident identifiers and status
- Impact, urgency, and priority
- Incident category and knowledge-base references
- Reassignments and related interactions
- Open, reopen, resolve, and close timestamps
- Handling time and closure information
- Related incidents and changes

The analysis reports **46,606 incident records**.

### Data availability and handling notes

- The source file is expected to be available locally as `dataset_list.csv` in the project working directory.
- The dataset is not included in this repository. Add it locally if you have permission to use and share it; do not publish confidential or organisation-owned incident data.
- The notebook investigates missing values, duplicates, unusual values, and the meaning of selected fields before modelling.
- Missing RFC-related values were not automatically interpreted as proof that no RFC existed.

## Methods and Tools

The project uses Python for data preparation, exploratory analysis, visualisation, machine learning, and time-series forecasting.

| Area | Methods / libraries |
|---|---|
| Data manipulation | Pandas, NumPy |
| Exploratory data analysis | Pandas, Matplotlib, Seaborn |
| Preprocessing | Scikit-learn pipelines, imputation, scaling, One-Hot Encoding |
| Classification | Logistic Regression, Random Forest, Decision Tree, Gaussian Naive Bayes, XGBoost |
| Model evaluation | Accuracy, precision, recall, F1-score, macro F1, confusion matrices, ROC/precision-recall analysis |
| Forecasting | Naive baseline and ARIMA using Statsmodels |
| Model optimisation | Threshold tuning and RandomizedSearchCV |

## Project Workflow

1. Load and understand the incident dataset.
2. Investigate data quality, missing values, duplicates, and variable meanings.
3. Perform exploratory data analysis to understand incident patterns.
4. Prepare features and targets for each objective.
5. Train, compare, tune, and evaluate the relevant models.
6. Review the RFC and asset-related fields to assess whether Objective 4 is feasible.
7. Document findings, modelling decisions, and limitations.

## Results Summary

The following results are taken from the project notebook.

### Objective 1 – High-Priority Ticket Prediction

A binary classification approach was used to identify Priority 1 and Priority 2 incidents. XGBoost was selected for further optimisation, and a prediction threshold of 0.70 was selected to prioritise recall.

| Metric | Final result |
|---|---:|
| Accuracy | 97.39% |
| Precision | 33.89% |
| Recall | 72.14% |
| F1-score | 46.12% |

The model shows potential for supporting the identification of high-priority incidents. However, its precision indicates that a substantial proportion of predicted high-priority tickets may not be actual high-priority cases. Predictions should therefore be reviewed rather than treated as automatic decisions.

### Objective 2 – Incident-Volume Forecasting

Monthly forecasting was selected because the dataset contained only 26 monthly observations. A Naive forecasting baseline and multiple ARIMA approaches were evaluated.

**Selected model:** ARIMA(1,1,1)

| Metric | Result |
|---|---:|
| MAE | 683.73 |
| RMSE | 762.36 |
| MAPE | 10.79% |

The notebook's forecast for April–June 2014 was approximately:

| Month | Forecast incidents |
|---|---:|
| April 2014 | 5,160 |
| May 2014 | 5,293 |
| June 2014 | 5,204 |

These forecasts provide an estimate of near-term incident volume. The short historical series and changes in incident volume limit confidence in longer-term predictions. Separate quarterly and annual forecasting models were not developed.

### Objective 3 – Automatic Ticket Classification

A multi-output classification approach was developed to predict `Priority` and `CI_Cat` simultaneously. Logistic Regression, Decision Tree, Gaussian Naive Bayes, and Random Forest were compared. Random Forest was selected for hyperparameter optimisation.

The model used these six input features:

- `Category`
- `Open_Weekday`
- `Open_Hour`
- `Open_Year`
- `Open_Month`
- `Open_Day`

**Final test performance:**

| Target | Accuracy | Macro F1-score |
|---|---:|---:|
| Priority | 52% | 0.31 |
| CI_Cat | 21% | 0.07 |

The model performed better for Priority than for `CI_Cat`. Severe class imbalance, rare categories, and limited predictive features affected classification performance, especially for minority classes.

### Objective 4 – RFC and Possible Asset Failure / Misconfiguration

This objective was not implemented as a predictive model. Approximately 98.8% of the RFC-related values were missing, and there was no explicit target variable identifying asset failure or misconfiguration. Treating missing RFC information as a confirmed negative label would introduce an unsupported assumption.

## Key Limitations

- Only 26 monthly observations were available for forecasting, including a three-month test period.
- Incident volume showed a notable increase around September–October 2013, making forecasting more challenging.
- Priority and `CI_Cat` classes were highly imbalanced, with some categories represented by very few records.
- The six selected features may not contain enough information to distinguish all priority levels and configuration item categories.
- RFC-related information was approximately 98.8% missing, and explicit asset failure or misconfiguration labels were unavailable.
- The reported model metrics describe this dataset and evaluation setup; they do not establish production readiness or guarantee performance on future incidents.

## Repository Structure

A suggested repository layout is:

```text
itsm-incident-management-analytics/
├── ABC_Tech(2).ipynb
├── dataset_list.csv          # local data file; not included in the repository
├── requirements.txt
└── README.md
```

If you rename the notebook before publishing, update the filename in this section accordingly.

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd itsm-incident-management-analytics
```

### 2. Create and activate a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The project uses Python 3.12.10 as the development environment version.

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Add the dataset

Place `dataset_list.csv` in the project directory, alongside the notebook. Make sure you have permission to access and use the dataset.

### 5. Run the notebook

```bash
jupyter lab
```

Open `ABC_Tech(2).ipynb` and run the notebook cells in order.

## Future Improvements

- Collect a longer history of incident records to improve forecasting evaluation and support more robust long-term forecasts.
- Review and improve the features used for priority and configuration item classification.
- Improve the representation and handling of rare target classes, and evaluate class-level performance carefully.
- Capture complete and consistent RFC relationships in the incident-management data.
- Record explicit asset failure and misconfiguration outcomes if asset-risk prediction is a future requirement.
- Re-evaluate models on later, unseen incident records before considering operational use.

## Disclaimer

This repository documents an analytical and machine learning project. The models are experimental and are not presented as production-ready incident-management systems. Model outputs should be interpreted alongside the limitations described above.

## Author

**Yaswanth S.**
