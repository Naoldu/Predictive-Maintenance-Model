# Predictive Maintenance Model
My MSc thesis project. It compares 12 machine learning models for predicting machine failures from sensor data.

## Dataset
[Predictive Maintenance Dataset](https://www.kaggle.com/datasets/hiimanshuagarwal/predictive-maintenance-dataset) by Himanshu Agarwal on Kaggle (MIT license). It has 124,494 daily sensor readings from a fleet of devices, with 106 failures. I balanced the classes by undersampling before training.

## Dependencies
Python 3, pandas, NumPy, scikit-learn, imbalanced-learn, Optuna, ydata-profiling, matplotlib and seaborn. The notebook installs ydata-profiling and Optuna itself.

## How to Run
The notebook was made for Google Colab.

1. Download the dataset from Kaggle and name the zip file `predictive_maintenance_dataset.csv.zip`.
2. [Open the notebook in Colab](https://colab.research.google.com/github/Naoldu/Predictive-Maintenance-Model/blob/main/Naol_Uso_predictive_maintenance.ipynb).
3. Run the cells in order, and upload the zip file when asked.

## Results
The best model, Gradient Boosting, reached 88% accuracy on a small test set of 43 cases.
