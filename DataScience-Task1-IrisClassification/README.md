# Iris Flower Classification

Classify iris species from four flower measurements.

## Data
Loaded with `sklearn.datasets.load_iris()`.

## Run
From this folder:

```
pip install -r ../requirements.txt
jupyter notebook iris_classification.ipynb
```

## Results
Logistic Regression, KNN and Decision Tree tie at 95.8% cross-validation accuracy; Random Forest gets 95.0%. I choose **Logistic Regression**: it ties for best, it's simple and it gives class probabilities. It scores 93.3% on the test set. The Decision Tree scores higher there (96.7%), but that's one flower out of 30 and isn't a reason to switch.

## Files
- `iris_classification.ipynb`: the full analysis with outputs
- `screenshots/`: saved charts
