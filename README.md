# 📊 Telco Customer Churn — Cleaned Dataset
This repository contains a cleaned version of the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) from Kaggle.
## 📁 File
| File | Description |
|------|-------------|
| `Telco_Customer_Churn_Cleaned.xlsx` | Cleaned and formatted dataset ready for analysis |

---

## 📋 Dataset Overview

The dataset contains information about a telecommunications company's customers, including demographics, account details, services subscribed, and whether or not the customer churned.

- **Rows:** 7,043 customers
- **Columns:** 21 features
- **Source:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## 🧹 Data Cleaning Steps

The following cleaning steps were applied to the raw dataset:

### 1. Duplicate Removal
- Checked for duplicate rows — none were found.

### 2. Missing Value Handling
- `TotalCharges` contained 11 blank/whitespace entries (hidden as empty strings).
- These corresponded to new customers with `tenure = 0`.
- Missing values were filled with the customer's `MonthlyCharges` value.

### 3. Data Type Fixes
- `TotalCharges`: Converted from `string` → `float` (was stored as text in the raw file).
- `SeniorCitizen`: Converted from `0/1` integers → `"No"/"Yes"` strings for consistency with other categorical columns.

---

## 📌 Column Descriptions

| Column | Type | Description |
|--------|------|-------------|
| customerID | string | Unique customer identifier |
| gender | string | Male / Female |
| SeniorCitizen | string | Whether the customer is a senior citizen (Yes/No) |
| Partner | string | Whether the customer has a partner (Yes/No) |
| Dependents | string | Whether the customer has dependents (Yes/No) |
| tenure | int | Number of months with the company |
| PhoneService | string | Whether the customer has phone service |
| MultipleLines | string | Whether the customer has multiple lines |
| InternetService | string | DSL / Fiber optic / No |
| OnlineSecurity | string | Whether the customer has online security add-on |
| OnlineBackup | string | Whether the customer has online backup add-on |
| DeviceProtection | string | Whether the customer has device protection add-on |
| TechSupport | string | Whether the customer has tech support add-on |
| StreamingTV | string | Whether the customer streams TV |
| StreamingMovies | string | Whether the customer streams movies |
| Contract | string | Month-to-month / One year / Two year |
| PaperlessBilling | string | Whether the customer uses paperless billing |
| PaymentMethod | string | Payment method used |
| MonthlyCharges | float | Monthly charges in USD |
| TotalCharges | float | Total charges to date in USD |
| Churn | string | Whether the customer churned (Yes/No) — **target variable** |

---

## 🛠️ Tools Used

- **Python** (pandas, openpyxl) — data cleaning and export
- **Excel** — formatted output file

---

## 📜 License

The original dataset is publicly available on Kaggle. This repository is for educational and analytical purposes.
