Classification using Logistic Regression

### Objective

Build a binary classification model using **Logistic Regression** to classify breast cancer tumors as **Benign (B)** or **Malignant (M)**.

---

## Dataset

- **Dataset Name:** `data.csv`
- **Dataset:** Breast Cancer Wisconsin Dataset

The dataset contains features computed from breast mass cell nuclei.

**Target Variable:**
- `M` → Malignant (1)
- `B` → Benign (0)

**Columns Removed:**
- `id`
- `Unnamed: 32`

---

## Tools & Libraries Used

- Google Colab
- Python
- Pandas
- Matplotlib
- Scikit-learn

---

## Project Workflow

1. Import required libraries.
2. Load the dataset (`data.csv`).
3. Remove unnecessary columns.
4. Convert the target variable into numeric values.
5. Split the dataset into training and testing sets.
6. Standardize the feature values.
7. Train the Logistic Regression model.
8. Predict the test data.
9. Evaluate the model using:
   - Accuracy
   - Precision
   - Recall
   - Confusion Matrix
   - ROC-AUC Score
10. Plot the ROC Curve.
11. Perform threshold tuning (0.3, 0.5, and 0.7).

---

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- Confusion Matrix
- ROC Curve
- ROC-AUC Score

---

## Project Files

```
Elevatelabs_task4/
│── task4.ipynb
│── data.csv
└── README.md
```

---

## How to Run

1. Open **Google Colab**.
2. Upload the following files:
   - `task4.ipynb`
   - `data.csv`
3. Run all notebook cells in order.
4. View the evaluation metrics and generated plots.

---

## Output

The notebook generates:

- Model Accuracy
- Precision
- Recall
- Confusion Matrix
- ROC Curve
- ROC-AUC Score
- Threshold Tuning Results

---

## Conclusion

The Logistic Regression model successfully classifies breast cancer tumors into **Benign** and **Malignant** categories. The project demonstrates the complete machine learning workflow, including preprocessing, training, evaluation, and threshold tuning.

---
