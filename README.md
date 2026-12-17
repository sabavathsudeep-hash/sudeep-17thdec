# Random Forest and XGBoost for Diabetes Screening

This repository contains the code for the 7PAM2002 Machine Learning and Neural Networks individual assignment, which trains, tunes and compares Random Forest and XGBoost classifiers on a 776-record diabetes screening dataset in two notebooks, one built with ChatGPT and one with Claude.

## What's in the repo

| File | Description |
|------|-------------|
| `25033981_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25033981_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file `MLNN_assignment_data_2026A.xlsx` and renames the eight feature columns and the outcome.
2. **Cleans** the data by parsing unit tags (mg/dL, mmHg, kg/m2), comma decimals and quoted numbers, treating sentinel codes (-999, "zero", "?"), impossible zeros and impossible ages as missing, mapping ten outcome-label variants to a binary target and filling gaps with a Random Forest imputer, so all 776 rows are retained.
3. **Explores** the data with three plots: class balance, feature distributions and the correlation matrix.
4. **Trains** Random Forest and XGBoost at 70/30 and 60/40 stratified splits. The Claude notebook fits the imputer inside a sklearn Pipeline on training folds only, while the ChatGPT notebook imputes before splitting and measures the effect of that leakage.
5. **Tunes** both models with nested cross-validation (5 outer and 3 inner stratified folds) scored by Cohen's kappa, using GridSearchCV in the ChatGPT notebook and RandomizedSearchCV in the Claude notebook.
6. **Evaluates** both models with confusion matrices, XGBoost loss and kappa per boosting round with early stopping, learning curves, ROC and precision-recall curves, split sensitivity over ten seeds, feature importance and an error analysis by predicted label.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session, then choose Runtime > Run all. Takes 3 to 6 minutes end to end.

### Local

```
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run every cell from top to bottom.

## Reproducibility

Random seeds are fixed at 73 in both notebooks and every split is stratified on the outcome label. Running either notebook from top to bottom reproduces the results reported in the accompanying write up. Different library versions can move the third decimal place of some scores; the saved outputs come from Google Colab (Python 3.13).
