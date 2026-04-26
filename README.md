# Chronic Kidney Disease Prediction

## Overview

This project focuses on predicting whether a patient is affected by Chronic Kidney Disease (CKD) using machine learning techniques. Early detection of CKD is critical for effective treatment and prevention, making this classification problem highly relevant in the healthcare domain.

---

## Objective

The objective of this project is to build and evaluate multiple machine learning models to accurately classify patients as CKD or non-CKD based on clinical and laboratory features.

---

## Dataset

* Source: Chronic Kidney Disease dataset (ARFF format)
* The dataset contains medical attributes such as:

  * Blood Pressure
  * Hemoglobin
  * Serum Creatinine
  * Packed Cell Volume
  * Albumin and Sugar levels

---

## Methodology

### Data Preprocessing

* Handled missing values
* Converted categorical variables into numerical format
* Cleaned and structured the dataset for analysis

### Exploratory Data Analysis

* Analyzed feature distributions
* Identified important attributes influencing CKD

### Model Development

The following machine learning models were implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)

### Model Evaluation

* Models were evaluated using accuracy as the primary metric
* Comparative analysis was performed to identify the best-performing model

## Results

* Best Model: Support Vector Machine (SVM)
* Best Accuracy: 98.75%

SVM outperformed other models by effectively identifying the optimal decision boundary between classes,leading to superior classification performance.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## Project Structure

* chronickidney.ipynb: Main notebook containing implementation
* Dataset files (.arff): Input data used for training and evaluation

---

## How to Run

1. Clone the repository
2. Open the notebook file in Jupyter Notebook or VS Code
3. Run all cells sequentially

---

## Future Improvements

* Hyperparameter tuning for improved performance
* Implementation of advanced models such as XGBoost
* Deployment using Streamlit or Flask for real-time predictions

---

## Author

Sneha Gupta
B.Tech Computer Science Student
Aspiring Data Analyst and Data Scientist
