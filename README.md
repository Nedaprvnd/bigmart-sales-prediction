# BigMart Sales Prediction

Regression project that predicts `Item_Outlet_Sales` for the BigMart Sales dataset.

## Pipeline
- Missing values: item-based imputation for `Item_Weight` (KNN fallback), type-based mode for `Outlet_Size`
- Cleaning / features: unified fat-content labels (`Non-Edible` for NC items), zero visibility treated as missing, `Outlet_Year`, `Item_ID_Category`
- Models: Linear Regression, Ridge, Lasso, Random Forest, XGBoost
- Tuning: `RandomizedSearchCV` with 5-fold CV (RMSE)
- Output: `submission.csv` for Kaggle

## Run
1. Put `train.csv` and `test.csv` in a `data/` folder (not included, see the dataset page on Kaggle).
2. `pip install -r requirements.txt`
3. Open `BigMart_Sales_Prediction_fixed.ipynb` and run all cells.

On Kaggle, add the dataset to the notebook; the path is detected automatically.
