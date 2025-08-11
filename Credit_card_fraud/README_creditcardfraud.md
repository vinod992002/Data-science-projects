

**Project Title: Credit Card Fraud Detection**



**Overview:**

This project aims to identify fraud credit card transactions using various machine learning techniques including data preprocessing, EDA, model training and evaluation of a **highly imbalanced dataset**.



Dataset:

The dataset contains transactions made by credit cards in September 2013 by European cardholders. This dataset presents transactions that occurred in two days, where we have 492 frauds out of 284,807 transactions. The dataset is highly unbalanced, the positive class (frauds) account for 0.172% of all transactions.

It contains only numerical input variables which are the result of a PCA transformation. Due to confidentiality issues, we cannot have the original features and more background information about the data. Features V1, V2, … V28 are the principal components obtained with PCA, the only features which have not been transformed with PCA are 'Time' and 'Amount'. Feature 'Time' contains the seconds elapsed between each transaction and the first transaction in the dataset. The feature 'Amount' is the transaction Amount, this feature can be used for example-dependant cost-sensitive learning. Feature 'Class' is the response variable and it takes value 1 in case of fraud and 0 otherwise.



Source: https://www.kaggle.com/mlg-ulb/creditcardfraud?select=creditcard.csv





Goals achieved:
-- Built a fraud detection pipeline capable of identifying rare fraudulent transactions.

\* Demonstrated class imbalance handling techniques to improve recall.

\* Showcased model interpretability through performance metrics and visualizations.





Project Workflow



1\. Data Exploration

-- explored the size, shape and checked for data instability.



2\. Exploratory Data Analysis (EDA)

-- performed univariate and bivariate analysis.

-- analysed the distribution plots for all features.

-- Correlation heatmap



3\. Data Preprocessing

-- Handled the outliers in the data.   

-- Implemented dimensionality reduction techniques

-- Train-test split (stratified sampling)



4\. Imbalance Handling



-- Implemented Undersampling technique to make dataset balanced.



5\. Model Development

-- LogisticRegression

-- KNeighborsClassifier

-- Support Vector Classifier

-- DecisionTreeClassifier



6\. Model Evaluation

-- Cross\_val\_score

-- ROC AUC Score

-- ROC Curve

-- Confusion Matrix, Classification report

-- Average precision score, Area under precision recall curve



7\. Tested the performance of the model 

