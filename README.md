# Predictive Maintenance Model
My MSc thesis project. It compares 12 machine learning models for predicting machine failures from sensor data.

## Dependencies
Python 3, pandas, NumPy, scikit-learn, imbalanced-learn, Optuna, ydata-profiling, matplotlib and seaborn. The notebook installs ydata-profiling and Optuna itself.

## How to Run
The notebook was made for Google Colab.

**Step 1.** [Open the notebook in Colab](https://colab.research.google.com/github/Naoldu/Predictive-Maintenance-Model/blob/main/Naol_Uso_predictive_maintenance.ipynb).

**Step 2.** Run the cells in order. When asked for a file, upload `predictive_maintenance_dataset.csv.zip`. The dataset is not included in this repository.

## Results
The best model, Gradient Boosting, reached 88% accuracy on a small test set of 43 cases (simulated sensor data).
