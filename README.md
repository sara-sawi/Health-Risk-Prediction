# Cardiovascular Health Risk Analysis

An exploratory data analysis project examining health and lifestyle factors associated with cardiovascular disease. The project includes data cleaning, statistical analysis, a Python notebook, and an interactive Power BI dashboard.

> **Note:** This project explores associations in a dataset. It is not a medical diagnostic tool and does not establish that any factor causes cardiovascular disease.

## Project Overview

This project analyzes how cardiovascular disease prevalence varies across patient characteristics, including age, BMI, blood pressure, cholesterol, glucose, physical activity, smoking, and alcohol use.

The original dataset contains 70,000 records. After removing records flagged by the project's data quality rules and removing duplicates, the cleaned dataset contains **68,586 records**.

## Dashboard Preview

### Overview

<img width="1076" height="637" alt="Overview" src="https://github.com/user-attachments/assets/f2617f3a-282c-441c-a7ab-6bb1c943ec17" />


### Risk Factors

<img width="1151" height="630" alt="Risk Factors" src="https://github.com/user-attachments/assets/6e5797ca-ec9d-4b9a-9f7f-218b4cfb1f26" />

### Patient Segments

<img width="1069" height="631" alt="Patient Segments" src="https://github.com/user-attachments/assets/22650f0e-ef5e-4148-bd8d-85666a5259db" />


## Project Files

| File | Description |
|---|---|
| `cardio_train.csv` | Original cardiovascular disease dataset. |
| `cardio_cleaned.csv` | Cleaned dataset with derived age, BMI, BMI category, and cluster fields. |
| `Health_Risk_Prediction.ipynb` | Notebook containing data cleaning, exploratory analysis, statistical tests, and PCA. |
| `health_risk_prediction.py` | Python script version of the analysis. |
| `Health_Risk_Prediction.pbix` | Power BI report with Overview, Risk Factors, and Patient Segments pages. |
| `Health_Risk_Prediction_Documentation.pdf` | Project documentation in PDF format. |
| `Health_Risk_Prediction_Documentation.docx` | Editable project documentation. |
| `Overview.png` | Screenshot of the Overview dashboard page. |
| `Risk Factors.png` | Screenshot of the Risk Factors dashboard page. |
| `Patient Segments.png` | Screenshot of the Patient Segments dashboard page. |

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Power BI

## Data Preparation

The analysis applies project-specific data quality rules to flag records with implausible height, weight, or blood pressure values, including records where systolic blood pressure is not greater than diastolic blood pressure. Duplicate records are also removed.

The cleaned dataset includes these derived fields:

- `age_years` — Age converted from days to years.
- `bmi` — Body mass index calculated from height and weight.
- `bmi_category` — BMI group: Underweight, Normal, Overweight, or Obese.
- `cluster` — Cluster label generated during the analysis.

The cleaning thresholds were selected for this project and should not be treated as universal medical standards.

## Key Findings

- The cleaned dataset contains **68,586 records**.
- Cardiovascular disease prevalence in the cleaned data is approximately **49.5%**.
- Patients with cardiovascular disease had higher average age, BMI, systolic blood pressure, and diastolic blood pressure.
- Disease prevalence varied across BMI and cholesterol categories. In the dashboard, the highest prevalence appears in the Obese BMI category and among patients with well-above-normal cholesterol.
- The analysis found associations between cardiovascular disease and several health indicators. Gender was not statistically significant in the reported analysis.
- The first two PCA components explained **39.1%** of the variance. Six components explained approximately **83.8%**.

These findings describe patterns in this dataset. They do not show that the observed factors cause cardiovascular disease.

## Getting Started

### Requirements

Install the Python packages used in the analysis:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
