# House Price Prediction

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Project Overview

A machine learning model that predicts house prices based on various features using the Kaggle "House Prices - Advanced Regression Techniques" dataset.

- **Model Score**: 87.16% R-squared
- **Best Model**: GradientBoostingRegressor

## 🗂️ File Structure

```
House-Price-Prediction/
│
├── house_price_prediction.ipynb   # EDA, feature engineering, model training
├── submission.csv                 # Predicted house prices for test set
└── gbr.pkl                        # Saved trained model
```

## 🛠️ Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## 🔍 Workflow

### Data Loading & Analysis
- Training and test datasets loaded from CSV files
- EDA performed using histograms, box plots, and heatmaps
- Missing values and feature distributions identified

### Data Preprocessing
- Missing values handled via imputation or column removal
- Categorical variables encoded with one-hot encoding
- Numerical features standardized for uniform model input

### Model Selection & Training
Models evaluated with cross-validation (R-squared score):
- Linear Regression, SVR, SGDRegressor
- KNeighborsRegressor, DecisionTreeRegressor
- RandomForestRegressor, **GradientBoostingRegressor** ✅
- XGBRegressor, MLPRegressor

GradientBoostingRegressor selected for best performance.

### Prediction
- Final model trained on full training set
- Predictions saved to `submission.csv`
- Trained model serialized to `gbr.pkl`

## 🚀 Getting Started

```bash
git clone https://github.com/thesayambatra/House-Price-Prediction.git
cd House-Price-Prediction
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
jupyter notebook house_price_prediction.ipynb
```

## 👤 Author

**Sayam Batra**

- Portfolio: [sayambatra.in/portfolio](https://sayambatra.in/portfolio)
- GitHub: [@thesayambatra](https://github.com/thesayambatra)

## 📄 License

This project is licensed under the MIT License.
