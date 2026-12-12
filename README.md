# ✈️ Flight Price Prediction

## Overview
This project focuses on predicting flight ticket prices using Machine Learning regression algorithms. It involves exploring flight-related data, identifying factors influencing ticket prices, preprocessing the dataset, and training multiple regression models to generate price predictions.

The project was developed as part of the **MLP May 2026 Kaggle Assignment – 1**.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 📊 Project Workflow

### 1. Data Loading
- Loaded training, testing, and sample submission datasets using Pandas.
- Separated input features and target variable (`price`).

### 2. Exploratory Data Analysis (EDA)
- Examined data types and descriptive statistics.
- Identified missing values and duplicate records.
- Analyzed numerical feature distributions using histograms and box plots.
- Visualized relationships between flight prices and:
  - Airlines
  - Number of stops
  - Days left before departure
  - Flight duration

### 3. Data Preprocessing
- **Missing Values:**
  - Numerical features (`duration`, `days_left`): Mean imputation.
  - Categorical features (`airline`, `departure`, `stops`): Constant imputation.
- **Duplicates:** Checked for duplicate records.
- **Outliers:** Used the Interquartile Range (IQR) method to identify outliers and applied capping to the `duration` feature.
- **Missing Stops:** Replaced unknown stop values with the mode.

### 4. Feature Engineering and Transformation
- Removed unnecessary `id` and `flight` columns.
- Applied `StandardScaler` to numerical features:
  - Duration
  - Days left
- Applied `OneHotEncoder` to nominal categorical features:
  - Airline
  - Source
  - Departure
  - Arrival
  - Destination
- Applied `OrdinalEncoder` to:
  - Stops (Zero, One, Two or More)
  - Class (Economy, Business)

### 5. Model Building

Implemented and evaluated the following regression algorithms:

1. Linear Regression
2. Stochastic Gradient Descent Regressor
3. Polynomial Regression (Degree 2)
4. Random Forest Regressor
5. Ridge Regression
6. Lasso Regression
7. Decision Tree Regressor

### 6. Hyperparameter Tuning

Experimented with different hyperparameter values to improve model performance:

| Model | Hyperparameter values |
|---|---|
| Ridge Regression | Alpha: 0.1, 1, 10 |
| Lasso Regression | Alpha: 0.001, 0.01, 0.1 |
| Decision Tree | Max depth: 5, 10, 15 |

### 7. Model Evaluation

Split the training data into training and validation sets using an 80:20 ratio.

Evaluated model performance using:

- **R² Score:** Measures how well the model explains the variance in ticket prices.
- **MAE:** Mean Absolute Error.
- **MSE:** Mean Squared Error.
- **RMSE:** Root Mean Squared Error.

Created a model comparison table and ranked the models based on their R² scores.

### 8. Final Prediction
- Trained a final Random Forest Regressor using the complete training dataset.
- Generated predictions for the test dataset.
- Created a `submission.csv` file containing the test IDs and predicted flight prices.

## 🎯 Key Learnings
- Performing exploratory data analysis.
- Handling missing values and outliers.
- Applying different categorical encoding techniques.
- Feature scaling and preprocessing using Scikit-learn.
- Implementing and comparing multiple regression algorithms.
- Performing hyperparameter tuning.
- Generating predictions for a Kaggle competition.

## 👩‍💻 Author
Amulya Harish
