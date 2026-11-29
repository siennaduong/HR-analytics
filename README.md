# HR Analytics: Employee Attrition

The project aims to identify which factors are most strongly associated with employee attrition and to highlight the employee groups at highest risk of leaving using the IBM HR Analytics Employee Attrition dataset.

## Research question

Which employee characteristics are associated with attrition and are the differences statistically significant?

## Dataset

[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset):
1470 employees, 35 columns with no missing values. `Attrition` (Yes/No) tells whether the employee left. The dataset is fictional.

## Project structure
```
HR-analytics/
├── app.py                   # Streamlit app
├── data/                    # raw CSV file
├── hr_attrition/            # Python package with all the logic
│   ├── data_loader.py       # reading the data, saving tables and figures
│   ├── cleaning.py          # cleaning and new columns
│   ├── analysis.py          # attrition rates by group (pandas)
│   ├── stats_tests.py       # descriptive statistics and tests (NumPy, SciPy)
│   └── visualization.py     # charts (matplotlib, seaborn)
├── notebooks/
│   └── attrition_report.ipynb   # full report with results
├── outputs/                 # generated tables and figures (not tracked)
└── requirements.txt
```

## Installation

Requires Python 3.14.
```bash
git clone https://github.com/siennaduong/HR-analytics.git
cd HR-analytics
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

**Report notebook:** open `notebooks/attrition_report.ipynb` in VS Code
or Jupyter, select the `.venv` kernel and run all cells. Tables and
figures are saved in `outputs/`.

**Interactive app:**

```bash
streamlit run app.py
```

The app opens at `http://localhost:8501`. Choose a factor in the
sidebar to see its attrition rate and chi-square test.

## Methods

1. **Cleaning:** drop the three columns with a single value, encode
   `Attrition` as a 0/1 flag, and group ages into four bands.
2. **Analysis:** attrition rate by group with `groupby`, and two
   factors combined with `pivot_table`.
3. **Statistics:** chi-square test of independence for categorical
   factors and Welch t-test for monthly income, with a significance
   level of 0.05.
4. **Visualization:** bar charts, a heatmap and box plots.

## Key findings

- Overall attrition is **16.1%** (237 of 1,470 employees).
- Employees who work overtime leave about three times as often
  (30.5% vs 10.4%, p < 0.001).
- Young employees who work overtime are the highest-risk group (53.2%).
- Attrition is also higher in Sales, among single employees and among
  lower-paid employees (median monthly income 3,202 vs 5,204).
- Gender shows no significant association (p = 0.29).

## Limitations

- The results show associations, not causes.
- The dataset is fictional, so the results may not apply to a real
  company.
- Each factor is tested on its own; a multivariate model such as
  logistic regression would be a natural next step.

## Author

Ngoc Thuy Duong