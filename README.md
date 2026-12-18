# TechCrush AI/ML Bootcamp – 2nd Assignment

## Project Overview

This project demonstrates the application of supervised machine learning techniques to regression and classification problems using Python and Scikit-learn.

The assignment was completed as part of the TechCrush AI/ML Bootcamp.

## Project Objectives

- Build and evaluate a Linear Regression model.
- Understand regression evaluation metrics, including Mean Squared Error (MSE) and R-squared (R²).
- Build an email spam classification model using Random Forest.
- Compare baseline and tuned Random Forest models.
- Explore Logistic Regression and predicted class probabilities.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

## Datasets

Two datasets were used:

1. **Housing Dataset:** Contains property features such as square footage, bedrooms, property age and distance to the expressway. The target is property sale price in millions of Nigerian Naira.
2. **Email Dataset:** Contains spam word count, number of links, uppercase ratio and sender domain age. The target is whether an email is spam.

## Models Implemented

### 1. Linear Regression

The model was trained to predict property sale prices.

**Results:**
- Mean Squared Error (MSE): 5.4651
- R-squared (R²): 0.9981
- Predicted price for the new property: ₦98.26 million

### 2. Random Forest Classification

The baseline model was used to classify emails as legitimate or spam.

**Baseline results:**
- Accuracy: 77.5%
- False Positives: 5
- Spam Precision: 0.76
- Spam Recall: 0.80

### 3. Tuned Random Forest

The model was adjusted using `max_depth=5`.

**Tuned results:**
- Accuracy: 75%
- False Positives: 5
- Spam Precision: 0.75
- Spam Recall: 0.75

The tuned model did not reduce false positives and performed slightly worse than the baseline on the test set.

### 4. Logistic Regression

Logistic Regression was trained to estimate the probabilities of emails belonging to either the legitimate or spam class. The first five probability predictions were examined using the default 0.50 decision threshold.

## Key Learning Outcomes

- Understanding supervised learning for regression and classification.
- Splitting data into training and testing sets.
- Training machine learning models.
- Evaluating models using appropriate metrics.
- Interpreting confusion matrices and classification reports.
- Comparing baseline and tuned models.
- Understanding probability predictions in classification.

## Project File

- `2nd_Assignment.ipynb` – Complete Google Colab notebook containing the code, model training, predictions and evaluation results.

## How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Download or open `2nd_Assignment.ipynb` from this repository.
3. Run all notebook cells from top to bottom.

## Conclusion

This assignment provided practical experience in applying and evaluating supervised machine learning algorithms. It also demonstrated why model performance should be assessed using multiple evaluation metrics rather than accuracy alone.

**Author:** TechCrush AI/ML Bootcamp Participant
