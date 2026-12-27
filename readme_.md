# House Price Prediction (Ames, Iowa)

Data analysis, model comparison and buyer suggestions for 1,460 house sales.

## Results
| Model | CV RMSE (log) | Test MAE | Test R2 |
|---|---|---|---|
| **Lasso** | 0.1120 | $14,104 | 0.918 |
| Ridge | 0.1125 | $14,551 | 0.914 |
| Gradient Boosting | 0.1147 | $14,383 | 0.915 |
| Random Forest | 0.1277 | $16,219 | 0.890 |
| Baseline | 0.3906 | $59,930 | -0.006 |

Living area, overall quality and total floor area were the most important features.

## Run it
1. `pip install -r requirements.txt`
2. Place `data.csv` (not included) next to the notebook.
3. Run `python -m notebook`, open the notebook and choose **Run All**.

## Built with
Python, pandas, scikit-learn, matplotlib, seaborn.
