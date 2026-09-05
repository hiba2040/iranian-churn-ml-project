# Iranian Telecom Customer Churn Prediction

## Project Overview

This project develops and evaluates a complete machine learning workflow
for predicting customer churn in an Iranian telecommunication company.

The project includes data understanding, data preprocessing, feature
scaling, Principal Component Analysis (PCA), model development,
5-fold cross-validation, performance evaluation, and model comparison.

## Dataset

The Iranian Churn Dataset was obtained from the UCI Machine Learning
Repository.

- Number of original records: 3,150
- Number of records after removing duplicates: 2,850
- Number of input features: 13
- Target variable: Churn
- Problem type: Binary Classification

Dataset link:
https://archive.ics.uci.edu/dataset/563/iranian%2Bchurn%2Bdataset

Dataset DOI:
https://doi.org/10.24432/C5JW3Z

## Project Files

- `Iranian_Churn_ML_Assignment.ipynb`: Jupyter Notebook containing the code and results.
- `Customer Churn.csv`: Dataset used in the project.
- `Technical_Report.pdf`: Technical report describing the project.
- `README.md`: Instructions for running the project.

## Required Libraries

The project uses the following Python libraries:

- pandas
- numpy
- matplotlib
- scikit-learn

These libraries are already available in Google Colab.

## How to Run the Project

1. Open `Iranian_Churn_ML_Assignment.ipynb` using Google Colab.
2. Select `Runtime` from the top menu.
3. Select `Run all`.
4. When the upload window appears, upload the `Customer Churn.csv` file.
5. Wait until all notebook cells finish running.
6. Review the generated tables, PCA plot, cross-validation results, and confusion matrices.

## Machine Learning Models

The following classification models were evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Support Vector Machine (SVM)

Each model was evaluated using the original standardized features and
the PCA-transformed features preserving at least 95% of the variance.

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- 5-Fold Cross-Validation

## Main Result

The Decision Tree using the original features achieved the best overall
performance, with a test Accuracy of 92.98% and an F1-score of 76.47%.

## Authors

- hiba abu alsoud 
- ala sawalha
