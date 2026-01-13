# Task 3: Customer Churn Prediction (Bank Customers)

## Objective
The objective of this task is to identify bank customers who are likely to leave (churn) based on their account and demographic information.

## Dataset
Churn Modelling Dataset (Kaggle)  
Source: https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling

## Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Steps Performed
1. Loaded the churn modelling dataset using pandas.
2. Removed unnecessary columns such as:
   - RowNumber
   - CustomerId
   - Surname
3. Handled categorical variables:
   - Geography
   - Gender
4. Encoded categorical features using one-hot encoding.
5. Performed Exploratory Data Analysis (EDA):
   - Churn distribution
   - Feature comparison with churn
6. Trained a classification model.
7. Evaluated the model performance.
8. Analyzed feature importance to understand key factors affecting churn.

## Model Used
- Decision Tree Classifier

## Evaluation Metrics
- Accuracy
- Confusion Matrix
- Feature Importance

## How to Run
1. Place `churn_modelling.csv` in the same folder as the notebook.
2. Open the notebook in Jupyter.
3. Run all cells sequentially.

## Outcome
The model identifies important factors influencing customer churn and successfully predicts customer exit behavior.
