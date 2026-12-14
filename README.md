# Transaction Fraud Detection and Behavioral Analysis

## Project Overview

This project investigates transaction records (`fraudTrain.csv`) to uncover behavioral, temporal, and geospatial indicators of fraudulent activity. Through Python-based data preprocessing, visual exploration, and domain-specific feature engineering, raw payment records are cleaned and transformed into a structured dataset ready for fraud classification.

## Objectives

- Examine the structure, schema, and statistical properties of the `fraudTrain.csv` dataset (1,048,575 records across 23 initial columns).
- Evaluate data integrity by auditing missing entries, duplicate records, data types, and extreme monetary values.
- Conduct Exploratory Data Analysis (EDA) across merchant categories, transaction timestamps, customer demographics, and spatial coordinates.
- Uncover behavioral patterns and multi-variable anomalies that distinguish fraudulent transactions from legitimate activity.
- Engineer temporal, spatial, and historical spending features to build a clean, leakage-free processed dataset.

## Dataset

The `fraudTrain.csv` dataset contains 1,048,575 transaction logs detailing purchase amounts, merchant categories, timestamps, customer demographic attributes, geospatial coordinates, and binary fraud labels.

### Important Attributes

- `trans_date_trans_time` – Timestamp indicating the exact date and time of the transaction.
- `unix_time` – Epoch timestamp used for chronological sorting and velocity calculations.
- `category` – Merchant category in which the purchase occurred (e.g., `shopping_net`, `grocery_pos`, `misc_net`).
- `amt` – Monetary value of the transaction.
- `gender` – Gender of the customer.
- `dob` – Customer date of birth, used to derive customer age at the time of purchase.
- `city_pop` – Population size of the customer's residential city.
- `lat` / `long` – Geographic latitude and longitude of the customer's residence.
- `merch_lat` / `merch_long` – Geographic latitude and longitude of the merchant terminal.
- `is_fraud` – Binary target variable (`0` for legitimate transactions, `1` for fraudulent transactions).

## Methodology

### Task 1: Dataset Selection and Understanding

- Imported `fraudTrain.csv` into Jupyter Notebook using Pandas and verified its dimensions (`(1048575, 23)`).
- Inspected sample rows, column schemas, data types, and target class proportions.
- Categorized attributes into identifiers, transactional metrics, customer demographics, and spatial coordinates.

### Task 2: Data Quality Assessment and Cleaning

- Audited all 23 columns for null values and verified complete record coverage across the dataset.
- Checked for duplicate rows and confirmed uniqueness across transaction identifiers (`trans_num`).
- Converted `trans_date_trans_time` and `dob` from string objects into `datetime64` format.
- Retained high-value outliers in `amt` to preserve authentic fraud anomalies and dropped the redundant `Unnamed: 0` index column.

### Task 3: Exploratory Data Analysis (EDA)

- Evaluated class imbalance in `is_fraud`, confirming fraudulent records account for under 1% of total volume.
- Analyzed fraud distribution across merchant categories, transaction hours, and customer population densities.
- Generated histograms, count plots, box plots, geospatial scatter distributions, and correlation heatmaps.
- Identified diurnal spikes, bimodal transaction amounts, and distance-based anomalies associated with fraud.

### Task 4: Feature Engineering

Derived new predictive attributes tailored to the dataset—including transaction hour, weekend and nocturnal flags, customer age, Haversine distance to merchant, logarithmic transaction amount (`log_amount`), inter-transaction time deltas, and ratios comparing purchase amounts against historical customer and category baselines—while encoding categorical variables and removing high-cardinality personal identifiers.

### Task 5: Final Analysis and Documentation

- Consolidated key EDA insights and documented the logic and validation checks for all engineered features.
- Verified net structural changes from original dimensions `(1048575, 23)` to final processed dimensions `(1048575, 25)`.
- Outlined dataset assumptions, class imbalance challenges, and computational considerations.
- Exported the finalized dataset for downstream modeling.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## Key Findings

The exploration demonstrates that fraudulent transactions exhibit distinct behavioral signatures rather than simple linear correlations. Fraudulent activity concentrates heavily in specific categories such as `shopping_net`, `misc_net`, and `grocery_pos`, spikes during late-night hours (22:00–04:00), follows a bimodal distribution of small test charges and high-value purchases, and frequently involves greater geographic separation between customer and merchant locations.

## Project Files

- `EDA_feature_engineering.ipynb` – Jupyter Notebook containing data cleaning, EDA visualizations, and feature engineering workflows.
- `fraudTrain.csv` – Raw input dataset containing 1,048,575 transaction records.
- `README.md` – Documentation summarizing project scope, methodology, and findings.

## How to Run

1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/iprekshashetty/YOUR_REPOSITORY_NAME.git](https://github.com/iprekshashetty/4SF25CI118_3A_Milestone2.git)
   ```
2. Navigate to the project folder.

3. Install the required libraries:

```bash

pip install pandas numpy matplotlib seaborn jupyter

```

4. Open the Jupyter Notebook:

```bash

jupyter notebook

```

5. Open `EDA_feature_engineering.ipynb` and run the cells sequentially.

## Conclusion

This project delivers an end-to-end exploratory and feature engineering pipeline for fraudTrain.csv. By resolving data types, preserving critical monetary anomalies, and constructing leakage-free temporal, spatial, and behavioral features, the workflow establishes a validated dataset for building fraud detection models.

## Author

Indivisual Academic Assignment
