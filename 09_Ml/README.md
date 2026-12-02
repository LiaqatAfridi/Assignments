# Housing Price Prediction (Linear Regression)

Predicts house `price` from the numeric columns (area, bedrooms, bathrooms, stories, parking) using scikit-learn's LinearRegression.

## Files
- `Housing_Price_Prediction.ipynb` - full notebook with code, comments, evaluation and predictions
- `Housing.csv` - dataset
- `prediction_results.csv` - actual vs predicted prices on the test set

## Results (20% test split, random_state=42)
| Metric | Value |
|---|---|
| MAE | 1,127,483 |
| MSE | 2.29e12 |
| RMSE | 1,514,174 |
| R2 | 0.5464 |

## Run
```
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Housing_Price_Prediction.ipynb
```
