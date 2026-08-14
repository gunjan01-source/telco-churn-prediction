# 📊 Telecom Customer Churn Prediction

A machine learning project that analyzes telecom customer behavior and predicts whether a customer is likely to **churn (leave the service)**.

The project combines **data cleaning, exploratory data analysis, feature engineering, machine learning, model evaluation, and business-oriented interpretation** to understand the factors associated with customer churn.

---

## 🎯 Project Objective

Customer churn is a major challenge for telecom companies because losing existing customers can be more expensive than retaining them.

The objective of this project is to:

* Analyze customer characteristics and service usage
* Identify patterns associated with churn
* Engineer meaningful features from the raw data
* Train and compare multiple classification models
* Evaluate models using metrics beyond accuracy
* Identify a suitable model for predicting potential churners

---

## 📁 Dataset

The project uses the **Telco Customer Churn** dataset containing **7,043 customer records**.

The dataset includes information about:

* Customer demographics
* Tenure
* Phone and internet services
* Online services
* Contract type
* Payment method
* Monthly charges
* Total charges
* Churn status

### Target Variable

`Churn`

* `0` → Customer stayed
* `1` → Customer churned

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

* Checked for missing values
* Converted `TotalCharges` from string to numeric
* Investigated duplicate records
* Removed `customerID` because it does not provide useful predictive information
* Converted binary categorical variables into numerical values
* Applied one-hot encoding to multi-category variables
* Standardized numerical features where required
* Split the dataset into training and testing sets

### Final Dataset

After preprocessing:

```text
X → 7043 rows × 41 features
y → 7043 target values
```

---

## 🧠 Feature Engineering

Additional features were created to provide more meaningful information to the models.

### ServiceCount

Counts the number of additional services used by a customer:

* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

The resulting value ranges from:

```text
0 → 6
```

Other engineered features explored during analysis include:

* `TenureChurn`
* `MonthlyChurn`
* `ServiceGroup`
* `only_service`

These features were investigated during exploratory analysis and feature engineering.

---

## 📊 Exploratory Data Analysis

Several relationships were analyzed, including:

### Contract vs Churn

Month-to-month customers showed a substantially higher churn rate compared with customers on one-year and two-year contracts.

### Tenure vs Churn

Newer customers showed considerably higher churn compared with long-term customers.

### Payment Method vs Churn

Customers using **Electronic Check** showed the highest number of churn cases.

### Internet Service vs Churn

Fiber optic customers showed a noticeably higher number of churn cases compared with DSL and customers without internet service.

### Services vs Churn

Service usage was also investigated using `ServiceCount` and individual services such as:

* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

---

## 🤖 Machine Learning Models

Several classification algorithms were trained and compared:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Decision Tree
5. Random Forest
6. XGBoost

---

## 📈 Model Comparison

| Model                   |   Accuracy |  Precision |     Recall |   F1 Score |
| ----------------------- | ---------: | ---------: | ---------: | ---------: |
| **Logistic Regression** | **80.70%** |     65.94% |     56.42% | **60.81%** |
| Random Forest           |     80.55% | **67.36%** |     51.87% |     58.61% |
| XGBoost                 |     80.06% |     65.55% |     52.41% |     58.25% |
| Naive Bayes             |     69.20% |     45.65% | **84.22%** |     59.21% |
| KNN                     |     74.73% |     52.54% |     49.73% |     51.10% |
| Decision Tree           |     72.82% |     48.84% |     50.80% |     49.80% |

---

## 🔍 Confusion Matrix Analysis

The confusion matrices provided additional insight into model performance.

### Logistic Regression

```text
                 Predicted
              No Churn   Churn
Actual No        926       109
Actual Churn     163       211
```

The model correctly identified **211 out of 374 actual churners**.

### KNN

```text
                 Predicted
              No Churn   Churn
Actual No        867       168
Actual Churn     188       186
```

### XGBoost

```text
                 Predicted
              No Churn   Churn
Actual No        932       103
Actual Churn     178       196
```

### Naive Bayes

```text
                 Predicted
              No Churn   Churn
Actual No        660       375
Actual Churn      59       315
```

Naive Bayes achieved the highest churn recall at **84.22%**, meaning it identified a much larger proportion of actual churners.

However, it also generated many false positives.

---

## 🏆 Final Model

**Logistic Regression** was selected as the primary final model because it provided the best overall balance between:

* Accuracy
* Precision
* Recall
* F1 Score

However, **Naive Bayes** is an interesting alternative when the primary business objective is maximizing the number of potential churners identified.

This highlights an important machine learning principle:

> The best model is not always the model with the highest accuracy. Model selection should depend on the business objective and the cost of different types of prediction errors.

---

## 💡 Key Business Insights

The analysis suggests several characteristics associated with higher churn:

* Month-to-month contracts are associated with higher churn.
* New customers are more likely to churn.
* Electronic check users show relatively high churn.
* Fiber optic customers show higher churn than DSL customers.
* Customers with fewer additional services tend to show different churn patterns.
* Long-term customers demonstrate substantially lower churn.

These insights can help telecom companies design targeted customer retention strategies.

---

## 🛠️ Technologies Used

### Programming

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* XGBoost

### Machine Learning

* Logistic Regression
* KNN
* Naive Bayes
* Decision Tree
* Random Forest
* XGBoost

### Development

* Jupyter Notebook
* Git
* GitHub

---

## 📂 Project Structure

```text
Telecom-Customer-Churn/
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   └── telecom_churn.ipynb
│
├── models/
│   ├── churn_model.pkl
│   └── scaler.pkl
│
├── README.md
└── requirements.txt
```

---

## 🚀 Future Improvements

Future development could include:

* Hyperparameter tuning
* ROC-AUC comparison
* Probability threshold optimization
* Feature importance analysis
* Handling class imbalance
* Building an interactive prediction interface
* Deploying the final model using Flask or Streamlit

---

## 👩‍💻 Author

**Gunjan**

---

## ⭐ Project Goal

The goal of this project is not only to predict churn, but also to understand **why customers may leave** and how machine learning can support better customer retention decisions.
