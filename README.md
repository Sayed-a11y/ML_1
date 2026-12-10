# Breast Cancer Classification

## Project Overview
This project focuses on building Machine Learning classification models to predict whether a breast tumor is **Benign (B)** or **Malignant (M)** using the Breast Cancer Wisconsin (Diagnostic) Dataset.

The goal is to train and compare different classification algorithms and evaluate their performance using multiple evaluation metrics.

## Dataset
- **Name:** Breast Cancer Wisconsin (Diagnostic) Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- **Number of Samples:** 569
- **Features:** 30 numerical features
- **Target:** Diagnosis (B = Benign, M = Malignant)

## Machine Learning Models
The following classification algorithms were implemented and evaluated:

1. Decision Tree
2. K-Nearest Neighbors (KNN)
3. Logistic Regression
4. Random Forest
5. Gaussian Naive Bayes
6. Support Vector Machine (SVM)

## Data Preprocessing
- Data inspection and exploration.
- Checking missing values.
- Checking duplicate records.
- Removing the ID column.
- Separating features (X) and target (y).
- Splitting data into training and testing sets.
- Feature scaling for models that require it.

## Model Evaluation

The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score

### Model Comparison

| Model | Accuracy | Recall (Malignant) |
|---|---:|---:|
| Decision Tree | 93% | 90% |
| KNN | 92% | 79% |
| Logistic Regression | 96% | 93% |
| Random Forest | 96% | 90% |
| Gaussian Naive Bayes | 92% | 86% |
| SVM | **97%** | **93%** |

## Best Performing Model

**Support Vector Machine (SVM)** achieved the highest accuracy of 97% on the test set.

It also achieved:
- Precision (Malignant): 100%
- Recall (Malignant): 93%
- F1-Score (Malignant): 96%

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion
This project provided practical experience in data preprocessing, classification model implementation, and model evaluation.

SVM achieved the best overall results among the tested models on this particular train-test split.

**Note:** This is an educational Machine Learning project and is not intended for real-world medical diagnosis.
