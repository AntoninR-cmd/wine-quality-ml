# Wine Quality Classification

## Description

This project aims to predict the quality of Portuguese red wine ("Vinho Verde") using physicochemical features.

The dataset contains only objective chemical measurements (such as acidity, pH, alcohol, etc.) and a sensory quality score. No information about grape varieties, brands, or prices is available.

The goal is to compare several machine learning models and identify the most effective one for predicting wine quality.

---

## Dataset

* Source: UCI Machine Learning Repository / Kaggle
* Reference: Cortez et al., 2009

### Input features:

* Fixed acidity
* Volatile acidity
* Citric acid
* Residual sugar
* Chlorides
* Free sulfur dioxide
* Total sulfur dioxide
* Density
* pH
* Sulphates
* Alcohol

### Target variable:

* Quality (score between 0 and 10)

The dataset is imbalanced, with most wines having average quality.

---

## Methodology

### Data preparation

* Data loading using KaggleHub
* Conversion to numerical format
* Train/test split (60% / 40%) with stratification

### Exploratory data analysis

* Distribution of wine quality
* Boxplots of features
* Standardization for visualization

### Models used

* Linear Regression (adapted for classification)
* Logistic Regression
* K-Nearest Neighbors (optimized using cross-validation)
* Decision Tree
* Random Forest

### Model evaluation

* Accuracy
* Precision
* Recall
* F1-score
* Confusion matrix

---

## Results

Model performances are compared using both numerical metrics and visualizations:

* Metric comparison charts
* Confusion matrices
* Feature importance (Random Forest)

- The Random Forest model generally achieves the best performance.

---

## Feature Importance

Using the Random Forest model, the most influential features include:

* Alcohol
* Sulphates
* Volatile acidity

---

## How to run the project

### Install dependencies

```bash
pip install kagglehub scikit-learn numpy matplotlib
```

### Run the script

```bash
python projetIAfonctionnel.py
```

---

## Project structure

* `projetIAfonctionnel.py`: main script
* Dataset is automatically downloaded via KaggleHub

---

## Possible improvements

* Handle class imbalance (SMOTE, class weighting)
* Hyperparameter tuning (GridSearch, RandomSearch)
* Try advanced models (XGBoost, LightGBM)
* Reformulate as a regression problem

---

## Author

Project developed as part of a learning process in statistics and machine learning.
