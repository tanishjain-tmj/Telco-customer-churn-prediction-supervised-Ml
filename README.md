# Telco-customer-churn-prediction-supervised-Ml
# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer churn occurs when customers stop using a company's services or switch to another service provider. For telecom companies like Jio and Airtel, customer churn can lead to revenue loss and increased customer acquisition costs.

The objective of this project is to build a machine learning model that predicts whether a telecom customer is likely to churn. This helps businesses identify customers at risk and take preventive actions to improve customer retention.

## Project Demonstration Video

A video presentation explaining the project, including the problem statement, data analysis, preprocessing, model implementation, evaluation, and conclusions.

**[Watch Project Presentation Video](https://drive.google.com/file/d/1qSMPkRn_JvTDdvlHpy0s2DUqjG_rtRk4/view?usp=sharing)**

## Dataset

- **Dataset:** IBM Telco Customer Churn Dataset
- **Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Target Variable:** `Churn`
- **Description:** Contains customer demographics, subscribed services, contract information, tenure, monthly charges, total charges, and churn status.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Google Colab / Jupyter Notebook

## Project Workflow

1. **Data Loading:** Imported the dataset and examined its structure.
2. **Exploratory Data Analysis (EDA):** Analysed customer distribution, churn patterns, numerical features, and relationships between features and churn.
3. **Data Preprocessing:**
   - Removed unnecessary columns.
   - Handled missing values in `TotalCharges`.
   - Encoded categorical variables.
   - Applied feature engineering.
   - Standardised numerical features.
4. **Class Imbalance Handling:** Used SMOTE on the training dataset to balance the minority churn class.
5. **Model Training:** Implemented four machine learning algorithms:
   - K-Nearest Neighbours (KNN)
   - Gaussian Naive Bayes
   - Support Vector Machine (SVM)
   - Decision Tree
6. **Model Evaluation:** Compared models using accuracy, precision, recall, F1-score, and AUC-ROC.
7. **Error Analysis:** Examined false positives and false negatives to understand model mistakes and their business impact.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 72.82% | 49.22% | **84.45%** | 62.19% | 84.14% |
| Naive Bayes | 73.67% | 50.16% | 84.18% | **62.86%** | **84.27%** |
| KNN (k=15) | **74.88%** | **51.68%** | 78.28% | 62.26% | 82.57% |
| SVM (C=100) | 73.88% | 50.44% | 77.48% | 61.10% | 81.35% |

### Final Model Recommendation

The **Decision Tree** model is recommended because it achieved the highest recall of **84.45%**, meaning it identified the largest proportion of actual churn customers among the tested models.

Recall is particularly important in customer churn prediction because failing to identify a customer who is about to leave can result in lost future revenue.

Naive Bayes also performed competitively, achieving the highest AUC-ROC of 84.27%.

## Key Business Insights

The following customer attributes are useful to investigate when identifying churn risk:

- **Contract Type:** Month-to-month customers may need targeted long-term contract offers.
- **Tenure:** New customers may benefit from onboarding support and loyalty programmes.
- **Monthly Charges:** Customers facing higher charges may respond to competitive plans and personalised discounts.

These insights can help telecom companies design better customer retention strategies.

## Future Improvements

- Experiment with Random Forest, XGBoost, and other advanced algorithms.
- Improve model performance through hyperparameter tuning.
- Collect additional customer behaviour and usage data.
- Develop a real-time churn prediction API.
- Build
