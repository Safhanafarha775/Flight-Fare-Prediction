# Flight Fare Prediction

## Problem
Predict flight ticket prices from flight details.

## Dataset
[Source name and link]
10,683 rows and 11 columns. After removing 220 duplicates and 1 row with missing values, 10,462 rows remained.

## Approach
- Extracted journey day and month, departure and arrival times, and duration
- Converted stops to numbers and one-hot encoded airline, source and destination
- Removed the Route and Additional_Info columns
- Examined feature importance with Extra Trees, and checked VIF
- Used 29 features with an 80/20 train/test split (random_state=42)
- Trained a Random Forest Regressor

## Results
| Measure | Training | Test |
|---|---|---|
| R² | 0.95 | 0.81 |
| MAE | - | 1,167.72 |
| RMSE | - | 1,966.50 |

## Tools
Python, pandas, NumPy, Matplotlib, scikit-learn, statsmodels, Jupyter Notebook

## How to Run
1. Install: pip install pandas numpy matplotlib scikit-learn statsmodels openpyxl notebook
2. Place Data_Flight_Fare.xlsx in the notebook's folder.
3. Open the notebook and run all cells.

## Limitations and Next Steps
- Reduce overfitting through tuning with cross-validation
- Compare with a simple baseline and other models
- Test on later dates; the current split is random
- The model has not been deployed
 
