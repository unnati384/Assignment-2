# Customer Churn Prediction using Logistic Regression

## Objective
The objective of this project is to build a Machine Learning model using Logistic Regression to predict whether a telecom customer is likely to churn based on customer demographics and service usage information.

## Dataset
**Telco Customer Churn Dataset**

Kaggle Link:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

> Note: The dataset is not included in this repository. Please download it from the Kaggle link above.

---

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Methodology

1. Import the required Python libraries.
2. Load the Telco Customer Churn dataset.
3. Perform data preprocessing:
   - Handle missing values
   - Convert data types
   - Encode categorical variables
4. Split the dataset into 80% training and 20% testing data.
5. Train a Logistic Regression model.
6. Predict customer churn on the test dataset.
7. Evaluate the model using:
   - Accuracy
   - Precision
   - Recall
   - F1-Score
   - Confusion Matrix

---

## Results

The Logistic Regression model successfully predicts customer churn with good classification performance.

Evaluation Metrics:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Conclusion

The Logistic Regression model effectively predicts customer churn using customer demographic and service-related features. Proper preprocessing, including handling missing values and encoding categorical variables, improves model performance. Although Logistic Regression provides good accuracy and is easy to interpret, it may not capture complex nonlinear relationships in the data. More advanced machine learning algorithms such as Random Forest or XGBoost may further improve prediction performance.

---

## Repository Structure

```
Customer-Churn-Prediction/
│
├── Assignment-2.ipynb
├── README.md
└── requirements.txt (Optional)
```

---

## Author

**Name:** Unnati Gupta

**Registration Number:** 23MIM10191

**Course:** AI-ML Assignment 2

**Topic:** Customer Churn Prediction using Logistic Regression
