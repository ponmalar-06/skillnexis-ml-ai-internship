# Week 2: Supervised Learning (Regression and Classification)

## Topics covered
- Linear Regression and Logistic Regression
- Decision Tree, KNN and Random Forest
- Metrics: R², MSE, accuracy and confusion matrix

## Files
- `classification.ipynb`: Titanic classification (Logistic Regression, confusion matrix, Decision Tree vs KNN, max_depth tuning)
- `house_price_prediction.ipynb`: Mini Project 2, house price prediction with Linear Regression
- `titanic_cleaned.csv`: cleaned Titanic data from Week 1
- `kaggle_house_train.csv`: Kaggle House Prices dataset
- `confusion_matrix.png`: confusion matrix plot
- `predicted_vs_actual.png`: predicted vs actual house prices

## Results
- Logistic Regression accuracy: 0.81, KNN: 0.80, Random Forest: 0.80, Decision Tree: 0.79
- Decision Tree: test accuracy stops improving after max_depth 3, while train accuracy keeps rising (overfitting)
- House price model: R² 0.79 with 4 features, and 0.82 with all numeric columns

## What I learned
- Logistic Regression is used for classification, and the confusion matrix shows where the model is right and wrong.
- A deeper Decision Tree fits the training data better but does not generalise better, which is overfitting.
- Linear Regression predicts house prices well, and using more features improved R² from 0.79 to 0.82.

## How to run
Install the libraries from `requirements.txt` in the main folder, then open the notebooks in Jupyter and run all cells.
