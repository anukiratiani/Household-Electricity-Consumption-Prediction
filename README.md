# Household Electricity Consumption Prediction

Machine Learning project that predicts a household's 30-day electricity consumption (kWh) from its characteristics, occupancy, appliances and outdoor temperature.

## What it covers
- Data inspection and cleaning of invalid and missing values (no rows removed)
- Comparison of Polynomial Regression, KNN and Decision Tree models
- Final model: degree-3 Polynomial Regression, R² of about 0.86 on unseen test data
- Feature importance by retraining the model with one feature removed at a time

## Files
- `solucao.ipynb` – full notebook with explanations and charts
- `consumos_estimados.csv` – predictions for 30,000 households

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter

The training data comes from a university course and is not included in this repository.
