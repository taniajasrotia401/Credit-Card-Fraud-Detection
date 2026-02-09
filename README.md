# Credit Card Fraud Detection

## Problem Statement
Credit card fraud detection is a critical challenge due to the highly imbalanced nature of transaction data and the continuously evolving fraud patterns. The objective of this project is to build a reliable machine learning–based system to accurately identify fraudulent credit card transactions while minimizing false negatives.

---

## Dataset Overview
- Highly imbalanced credit card transaction dataset
- Fraudulent transactions represent a very small percentage of total transactions
- Features include anonymized transaction attributes and transaction amount

---

## Project Objectives
- Perform data preprocessing and exploratory data analysis (EDA)
- Handle severe class imbalance effectively
- Train and evaluate multiple machine learning models
- Focus on business-relevant evaluation metrics instead of accuracy
- Identify a model suitable for real-world fraud detection scenarios

---

## Tech Stack
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **Visualization:** Matplotlib, Seaborn  
- **Models Used:** Logistic Regression, Decision Tree, Random Forest, SVM  
- **Evaluation Metrics:** Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix  

---

## Approach
1. **Data Preprocessing**
   - Checked missing values and data consistency
   - Analyzed class imbalance between fraudulent and legitimate transactions

2. **Exploratory Data Analysis (EDA)**
   - Studied transaction amount distributions
   - Compared behavior of fraudulent vs non-fraudulent transactions

3. **Model Building**
   - Trained multiple classification models
   - Compared baseline and advanced models

4. **Model Evaluation**
   - Avoided accuracy due to imbalance
   - Focused on Recall and ROC-AUC for fraud detection performance

---

## Results
- Achieved **ROC-AUC ≈ 0.97**
- Improved fraud detection capability while controlling false positives
- Demonstrated why recall and ROC-AUC are critical for imbalanced datasets

---

## Key Insights
- Accuracy is misleading for imbalanced classification problems
- Recall is crucial in fraud detection to minimize missed fraud cases
- Ensemble models perform better than simple baseline models
- Proper metric selection is as important as model selection

---

## Conclusion
This project demonstrates an end-to-end machine learning pipeline for credit card fraud detection, emphasizing real-world challenges such as data imbalance and metric selection. The solution highlights how data-driven evaluation leads to more reliable and business-impactful outcomes.

