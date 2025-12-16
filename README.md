# Bank Marketing Funnel & Conversion Prediction

End-to-end data science project analyzing bank marketing campaigns to understand customer behavior and predict conversion likelihood using funnel analysis and explainable machine learning.

This project focuses on business-oriented analytics, interpretable modeling, and realistic evaluation for customer targeting and campaign optimization.

---

## Overview

The project analyzes direct marketing campaigns conducted by a banking institution, where clients are contacted via phone to promote term deposit subscriptions.  
The goal is to understand where conversions are lost in the funnel and to build an interpretable machine learning model that helps prioritize high-probability customers.

---

## Features

- Exploratory data analysis and distribution analysis  
- Funnel modeling of the customer journey (contacted → engaged → converted)  
- Conversion and drop-off analysis  
- Customer segmentation by contact channel, campaign frequency, and previous outcomes  
- Explainable logistic regression model for conversion ranking  
- Feature importance analysis to support business decisions  

---

## Machine Learning

- Binary classification for conversion prediction  
- Pre-call feature selection to avoid data leakage  
- Automatic preprocessing using ColumnTransformer  
- Standardization for numerical features  
- One-hot encoding for categorical variables  
- Logistic Regression with class imbalance handling  

---

## Evaluation

- ROC-AUC score  
- Precision, recall, and F1-score  
- Confusion matrix  
- ROC curve and precision–recall curve  

---

## Key Insights

- Previous successful interactions are the strongest predictor of conversion  
- Cellular contacts significantly outperform unknown contact channels  
- Repeated contact attempts lead to diminishing returns  
- The model is best suited for ranking and prioritization rather than binary automation  

---

## Tools & Libraries

- Python  
- pandas, numpy  
- scikit-learn  
- matplotlib, seaborn  
- Google Colab  

---


---

## Author

Celal Ibrahimli  
Data Science and Machine Learning  
Baku, Azerbaijan


