# Titanic Survival Prediction using Neural Networks

A deep learning project that predicts passenger survival on the Titanic using a fully connected neural network built with TensorFlow and Keras. The project covers exploratory data analysis, feature engineering, data preprocessing, model training, and comparison with classical machine learning models.

---

# Project Overview

The objective of this project is to predict whether a passenger survived the Titanic disaster based on demographic and travel information. The dataset undergoes extensive preprocessing and feature engineering before being used to train a neural network. Logistic Regression and XGBoost are also implemented as baseline models for comparison.

---

# Features

* Exploratory Data Analysis (EDA)
* Missing value handling
* Feature engineering
* Categorical encoding
* Feature scaling
* Neural network implementation
* Logistic Regression baseline
* XGBoost baseline
* Model comparison
* Confusion matrix visualization
* Classification reports

---

# Dataset

The project uses the **Titanic** dataset containing passenger information such as:

* Passenger class
* Sex
* Age
* Fare
* Embarked port
* Family information

The data is divided into:

* Training set
* Validation set
* Test set

---

# Technologies Used

* Python
* TensorFlow / Keras
* Scikit-learn
* XGBoost
* Pandas
* NumPy
* Matplotlib

---

# Training

Training includes:

* Data preprocessing
* Feature engineering
* One-hot encoding
* Feature scaling
* Neural network training with validation monitoring

Baseline models (Logistic Regression and XGBoost) are trained using the same processed dataset for performance comparison.

---

# Results

| Model               | Test Accuracy |
| ------------------- | ------------: |
| Neural Network      |    **81.34%** |
| Logistic Regression |    **81.34%** |
| XGBoost             |    **78.36%** |

The neural network achieved the highest performance with a **test accuracy of 81.34%**, outperforming both baseline machine learning models on the processed Titanic dataset.
The XGBoost model achieved 78.36% test accuracy using its current configuration. Its performance could potentially be improved through hyperparameter tuning, including adjustments to parameters such as the number of estimators, maximum tree depth, learning rate, subsampling, and regularization.

---

# Evaluation

Model performance was assessed using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

# Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/titanic-survival-prediction.git
cd titanic-survival-prediction
```

Install the required libraries:

```bash
pip install tensorflow scikit-learn xgboost pandas numpy matplotlib
```
