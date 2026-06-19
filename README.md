# Housing Price Prediction

Linear Regression model for predicting house prices using the [Kaggle Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) (yasserh/housing-prices-dataset).

## Dataset

- **Source:** Kaggle — yasserh/housing-prices-dataset (CC0-1.0 license)
- **Records:** 545 rows, 13 columns
- **Target:** `price` (Indian Rupees)
- **Features:** area, bedrooms, bathrooms, stories, parking, mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus

## Model Pipeline

1. One-hot encode categorical features
2. Train/test split (80/20)
3. StandardScaler normalization
4. Linear Regression

## Results

| Metric | Value |
|--------|-------|
| MSE | 1,754,318,687,330.67 |
| RMSE | 1,324,506.96 |
| R² | 0.6529 (65.29%) |

## Usage

```bash
pip install -r requirements.txt
jupyter notebook Kaggle.ipynb
```
