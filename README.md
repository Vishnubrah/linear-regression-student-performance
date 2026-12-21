# Student Performance Prediction using Linear Regression

A machine learning assignment that predicts a student's **Performance Index** from study habits and lifestyle factors using multiple linear regression (scikit-learn).

## Project Overview

The notebook walks through a standard regression workflow:

1. **Data loading**: reads `Student_Performance.csv`
2. **Preprocessing**: encodes `Extracurricular Activities` (Yes → 1, No → 0)
3. **Exploratory data analysis**: histograms, scatter plots, pair plot, box plots, and correlation heatmaps
4. **Train/test split**: 70% train / 30% test (`random_state=32`)
5. **Model training**: `LinearRegression` from scikit-learn
6. **Evaluation**: R², adjusted R², MSE, RMSE, and MAE

## Dataset

`Student_Performance.csv` (place it in the `data/` folder).

| Feature | Description |
|---|---|
| Hours Studied | Total hours studied |
| Previous Scores | Scores in previous tests |
| Extracurricular Activities | Participates in extracurriculars (Yes/No) |
| Sleep Hours | Average daily sleep hours |
| Sample Question Papers Practiced | Number of practice papers solved |
| **Performance Index** (target) | Overall performance score |

## Results

| Metric | Value |
|---|---|
| R² score | ~0.9886 |
| Adjusted R² | ~0.9886 |

The model explains about 98.9% of the variance in the test set. MSE, RMSE, and MAE are printed in the final notebook cell.

## Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook / JupyterLab, or Google Colab

### Installation

```bash
git clone https://github.com/<your-username>/linear-regression-student-performance.git
cd linear-regression-student-performance
pip install -r requirements.txt
```

### Run

```bash
jupyter notebook linear_reg_ass.ipynb
```

> **Note:** The notebook was written in Google Colab and uses Google Drive paths
> (`/content/drive/MyDrive/linear_regression_assignment/...`).
> To run it locally, change the `pd.read_csv(...)` path to `data/Student_Performance.csv`
> and remove the `%cd` line at the top.

## Repository Structure

```
.
├── linear_reg_ass.ipynb    # Main notebook
├── data/
│   └── Student_Performance.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Tech Stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Author

<your name>
