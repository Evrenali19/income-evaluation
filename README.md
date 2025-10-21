# Income Evaluation with Random Forest Classifier

## Overview
This project focuses on predicting whether a person’s annual income exceeds **$50K** based on demographic and employment-related attributes. The analysis is conducted on the well-known **Adult Income (Census Income)** dataset, which includes features such as age, education level, occupation, and working hours per week.  
The primary goal of the project is to build a classification model capable of distinguishing individuals earning **“>50K”** from those earning **“<=50K.”**

## Dataset
The dataset contains both **numerical** and **categorical** variables describing individuals’ personal and work characteristics.  
Key features include:
- `age`, `education-num`, `hours-per-week`, `capital-gain`, `capital-loss` (numerical)
- `workclass`, `education`, `marital-status`, `occupation`, `relationship`, `race`, `sex`, `native-country` (categorical)

Missing values (represented as “?”) were handled appropriately during preprocessing.  
Categorical variables were encoded, and numerical features were scaled where necessary to ensure the data was ready for modeling.

## Exploratory Data Analysis & Feature Engineering
Exploratory Data Analysis (EDA) was performed to understand the data distribution, detect outliers, and analyze feature importance.  
Feature engineering steps included:
- Cleaning and encoding categorical variables  
- Handling missing values  
- Correlation analysis between numerical attributes  
- Splitting the data into **training** and **testing** sets for model evaluation  

## Model Development
To solve the classification problem, a **Random Forest Classifier** was trained.  
The model was chosen for its robustness, ability to handle mixed feature types, and interpretability through feature importance.

A **hyperparameter tuning** process was carried out using techniques such as **GridSearchCV** to identify the best combination of parameters (number of trees, depth, split criteria, etc.).  
This optimization helped reduce overfitting and improve generalization performance.

## Results
After training and fine-tuning, the optimized Random Forest model achieved:
- **Accuracy:** 86%  
- **Balanced performance** across both classes (>50K and <=50K)  
- High interpretability via feature importance scores, where features such as `education-num`, `capital-gain`, and `hours-per-week` were the most influential predictors.

## Conclusion
The project successfully demonstrates a machine learning workflow — from data preprocessing and feature engineering to model training and evaluation.  
By applying a tuned Random Forest Classifier, a reliable model was obtained with an **86% accuracy**, capable of effectively predicting income levels based on demographic and occupational data.

---