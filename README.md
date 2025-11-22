# Regression Evaluation Metrics Notebook

## Overview
This Jupyter Notebook demonstrates the implementation and evaluation of various regression models on the California Housing dataset. It covers data loading, preprocessing, exploratory data analysis (EDA), model training, and performance evaluation using multiple regression metrics.

## Dataset
- **Source**: California Housing dataset from `sklearn.datasets.fetch_california_housing`
- **Samples**: 20,640
- **Features**: 8 numeric predictive attributes
- **Target**: Median house value for California districts (in hundreds of thousands of dollars)

## Features
- **MedInc**: Median income in block group
- **HouseAge**: Median house age in block group
- **AveRooms**: Average number of rooms per household
- **AveBedrms**: Average number of bedrooms per household
- **Population**: Block group population
- **AveOccup**: Average number of household members
- **Latitude**: Block group latitude
- **Longitude**: Block group longitude

## Models Implemented
- **Linear Regression**
- **Decision Tree Regressor**
- **Random Forest Regressor**

## Evaluation Metrics
The notebook evaluates model performance using:
- **Mean Absolute Error (MAE)**
- **Mean Squared Error (MSE)**
- **R-squared Score (R²)**

## Final Conclusion

### Best Performing Model: Random Forest
- **Highest and most stable R² scores**
- **Superior predictive performance**
- **Robust and reliable results**

### Model Performance Summary

**Linear Regression**
- Works reasonably well
- Limited by non-linear relationships in the data
- Cannot capture complex patterns in housing data

**Decision Tree Regressor**
- Good initial performance
- Prone to overfitting
- Performance improves significantly with hyperparameter tuning

**Random Forest Regressor**
- **Best overall performance**
- Handles non-linear relationships effectively
- Reduces overfitting through ensemble methods
- Most stable and reliable predictions

### Key Insights
1. **GridSearchCV** proved essential for optimizing model parameters
2. Hyperparameter tuning significantly improved Decision Tree performance
3. Ensemble methods (Random Forest) outperformed single models
4. The California Housing dataset contains complex, non-linear relationships that benefit from more sophisticated algorithms
