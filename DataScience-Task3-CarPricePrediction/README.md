# Used Car Price Prediction

Predict the selling price of used vehicles.

## Data
CarDekho `car data.csv` (301 rows), in `data/`. Downloaded from the public GitHub copy at krishnaik06/Car-Price-Prediction.

## Run
From this folder:

```
pip install -r ../requirements.txt
jupyter notebook car_price_prediction.ipynb
```

## Results
**Linear Regression on log price** wins: cross-validation MAE 0.49 lakh, test MAE 0.54 lakh, RMSE 0.88, R² 0.97. Random Forest (R² 0.69) and Gradient Boosting (0.81) do worse on the test set. A likely reason is that trees can't predict beyond the prices they've seen, which hurts on expensive cars.

`Present_Price` matters most by a wide margin, followed by car age.

**Limits:** 299 rows after cleaning, cars and two-wheelers mixed, and data ending at model year 2018. Don't use it to price a vehicle today.

## Files
- `car_price_prediction.ipynb`: the full analysis with outputs
- `screenshots/`: saved charts
