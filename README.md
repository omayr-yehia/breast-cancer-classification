# Breast Cancer Classification

Classifying breast tumors as malignant or benign with Logistic Regression and Random Forest.

## Overview

This supervised binary classification project predicts whether a tumor is malignant or benign from measurements of cell nuclei in digitized images of breast mass samples.

## Dataset

Breast Cancer Wisconsin (Diagnostic), loaded with `sklearn.datasets.load_breast_cancer`.

-   **Size:** 569 samples, 30 numeric features, no missing values
-   **Target:** `0` = malignant, `1` = benign
-   **Class balance:** 212 malignant, 357 benign

## Workflow

1.  **Data exploration:** checked data types and summary statistics.
2.  **Data splitting:** 70% training and 30% testing (`random_state=42`).
3.  **Scaling:** standardized features with `StandardScaler`, fitted on the training data only.
4.  **Modeling:** trained Logistic Regression and Random Forest (100 trees).
5.  **Evaluation:** compared accuracy, ROC AUC and confusion matrices on the 171 test samples.

## Results

|Model|Accuracy|ROC AUC|Malignant recall|Missed malignant|False alarms|
|---|---|---|---|---|---|
|**Logistic Regression**|**98.25%**|**0.998**|**98.4%**|**1 of 63**|**2 of 108**|
|Random Forest|96.49%|0.995|93.7%|4 of 63|2 of 108|

Logistic Regression performed best, especially at detecting malignant tumors. The Random Forest has no fixed random seed, so its results may vary slightly between runs.

## Limitations

-   The dataset is small, and results come from a single train/test split.
-   This is a learning project and is not intended for medical diagnosis.

## Future Improvements

-   Add cross-validation.
-   Tune hyperparameters and the decision threshold to reduce missed malignant cases.

## Tech Stack

Python, pandas, scikit-learn, Jupyter Notebook

## Getting Started

```bash
git clone https://github.com/omayr-yehia/breast-cancer-classification.git
cd breast-cancer-classification
pip install -r requirements.txt
jupyter notebook Model.ipynb
```

## Author

**Omayr Yehia Ahmad** · [GitHub](https://github.com/omayr-yehia)