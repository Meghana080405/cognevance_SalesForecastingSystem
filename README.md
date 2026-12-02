# Sales Forecast with Linear Regression (Python)

A small machine learning project where I predict the monthly sales of a fictional company. The data covers January 2022 to October 2026 (58 months).

I built two linear regression models, compared them on months the models had not seen, and used the better one to forecast the next 3 months.

## Files

- `sales_forecast.ipynb` is the notebook with all the code, results and comments
- `monthly_sales.csv` holds the data (one row per month)
- `requirements.txt` lists the Python packages
- three `.png` files with the charts

## What I did

1. **Explored the data** and found two patterns: a steady upward trend and a seasonal pattern that repeats every year.
2. **Split the data** into 52 months for training and the last 6 months for testing.
3. **Model 1 (trend only):** linear regression on the month number.
4. **Model 2 (trend + seasonality):** the same model, plus the month of the year as 0/1 columns.
5. **Compared** the two models with the mean absolute error (MAE) on the test months.
6. **Forecast** the next 3 months with the better model, retrained on all the data.

## Results

| Model | MAE on test months | Error as % of sales |
|---|---|---|
| Model 1: trend only | about 22,000 | about 9% |
| Model 2: trend + seasonality | about 8,700 | about 3.7% |

Adding seasonality cut the error by about 60%.

![Actual vs predicted](model_comparison.png)

### Forecast

| Month | Forecast |
|---|---|
| November 2026 | about 270,000 |
| December 2026 | about 259,000 |
| January 2027 | about 225,000 |

![Forecast](sales_forecast.png)

## Conclusions

- Sales grow by about 2,100 per month on average.
- A straight-line model follows the growth but misses the summer dip and the autumn peak.
- Telling the model which month of the year it is makes the predictions much closer to reality.
- The model is simple and assumes that the trend and the seasonal pattern stay the same. It cannot predict unusual events.

## How to run

```
pip install -r requirements.txt
```
Then open `sales_forecast.ipynb` in Jupyter or PyCharm and run all cells.

## Tools

Python, pandas, scikit-learn, matplotlib, Jupyter Notebook

## Note

The data is generated for practice and does not belong to a real company.
