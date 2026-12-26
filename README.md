# Student Smoking Habits & Academic Performance — Statistical Analysis

A statistical analysis project investigating the relationship between student smoking habits, monthly allowance, smoking expenses, weekly study hours, and academic performance (CGPA).

## Overview

This project analyzes a dataset of **110 students** (`student_smoking_dataset.csv`) using Python to explore how smoking status and related lifestyle factors correlate with and impact academic performance. The repository also includes an IEEE-format project report (`STA_Project_IEEE.pdf`).

## Dataset

The dataset (`student_smoking_dataset.csv`) contains **110 records** with the following features:

| Column | Description |
| :--- | :--- |
| `Student_ID` | Unique identifier for each student |
| `Gender` | Student gender (`Male`, `Female`) |
| `Smoking_Status` | Smoking category (`Non-Smoker`, `Occasional`, `Regular`) |
| `Monthly_Allowance_BDT` | Monthly allowance in BDT |
| `Smoking_Expense_BDT` | Monthly expenditure on smoking in BDT |
| `Weekly_Study_Hours` | Average study hours per week |
| `CGPA` | Cumulative Grade Point Average |

## Methodology & Analyses

The analysis in `sta_project.py` covers:

1. **Data Cleaning & Descriptive Statistics**: Checks for missing values, removes duplicates, and computes summary statistics (`mean`, `std`, `min`, `50%`, `max`).
2. **Exploratory Data Visualization**: Generates four key plots to inspect distributions and relationships.
3. **One-Way ANOVA**: Tests whether there is a statistically significant difference in `CGPA` across the three `Smoking_Status` groups (`Non-Smoker`, `Occasional`, `Regular`).
4. **Pearson Correlation Matrix**: Evaluates linear correlations among `Monthly_Allowance_BDT`, `Smoking_Expense_BDT`, `Weekly_Study_Hours`, and `CGPA`.
5. **Multiple Linear Regression (OLS)**: Models `CGPA` as a function of `Smoking_Expense_BDT` and `Weekly_Study_Hours` (`CGPA ~ Smoking_Expense_BDT + Weekly_Study_Hours`).

## Visualizations

| Distribution of Student Smoking Status | Monthly Allowance vs. Smoking Expense |
| :---: | :---: |
| ![Distribution of Student Smoking Status](Distribution_of_Student_Smoking_Status.png) | ![Monthly Allowance vs. Smoking Expense](Monthly_Allowance_vs._Smoking_Expense.png) |

| Impact of Smoking Status on CGPA | Smoking Expense vs. Weekly Study Hours |
| :---: | :---: |
| ![Impact of Smoking Status on CGPA](Impact_of_Smoking_Status_on_CGPA.png) | ![Smoking Expense vs. Weekly Study Hours](Smoking_Expense_vs._Weekly_Study_Hours.png) |

## Project Structure

```text
STA_Project/
├── sta_project.py                              # Main Python analysis script
├── student_smoking_dataset.csv                 # Dataset (110 student records)
├── STA_Project_IEEE.pdf                        # IEEE-format project report
├── Distribution_of_Student_Smoking_Status.png  # Countplot of smoking status
├── Monthly_Allowance_vs._Smoking_Expense.png   # Scatterplot by smoking status
├── Impact_of_Smoking_Status_on_CGPA.png        # Boxplot of CGPA by smoking status
├── Smoking_Expense_vs._Weekly_Study_Hours.png  # Regression plot
└── README.md
```

## Tech Stack

- **Python 3**
- `pandas` & `numpy` — Data manipulation and numerical operations
- `matplotlib` & `seaborn` — Data visualization
- `scipy` — One-Way ANOVA (`scipy.stats.f_oneway`)
- `statsmodels` — Ordinary Least Squares (OLS) multiple linear regression

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd STA_Project
   ```

2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels
   ```

3. Run the analysis script:
   ```bash
   python sta_project.py
   ```
