Diabetes Prediction Mini Project
Project Overview

This mini end-to-end Machine Learning project predicts whether a person is likely to have diabetes using the Pima Indians Diabetes Dataset. The project demonstrates skills in data preprocessing, exploratory analysis, feature engineering, modeling, and evaluation, and serves as a hands-on example of applying ML techniques to healthcare data.

Tools Used

Python

Pandas & NumPy

Matplotlib & Seaborn

scikit-learn

Google Colab

Steps Performed
1. Data Cleaning

Replaced zero values in critical medical features (Glucose, BloodPressure, SkinThickness, Insulin, BMI) with median values to ensure data accuracy.

2. Exploratory Data Analysis (EDA)

Visualized feature distributions with histograms

Created boxplots comparing BMI & Glucose against the outcome

Checked class balance

Generated pairplots to understand feature relationships

3. Feature Engineering

Created AgeOver40 (1 if age > 40, else 0)

Created BMIxGlucose combining two key health indicators

4. Model Building

Logistic Regression model

Train-test split: 80/20

5. Evaluation

Evaluated model accuracy on the test set

6. Prediction

Built an example to predict diabetes for new individuals

Key Outcomes

Cleaned and preprocessed dataset for reliable analysis

Identified critical features affecting diabetes prediction

Built a predictive model with measurable accuracy

Translated complex data into actionable insights for healthcare awareness
