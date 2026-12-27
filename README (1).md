# Model Shelf-Life Predictor

Can we predict, at training time, how many weeks a model will stay accurate before it needs retraining?

This is an early experiment. So far, a fixed 30-day schedule beats the predictor on 2 of 3 datasets.

## How it works
1. Train Ridge, random forest and gradient boosting models on many time windows.
2. Mark a model as expired when its weekly error exceeds 1.25× its validation error for two weeks in a row.
3. Train a survival-style classifier to predict when that happens (26-week horizon).
4. Test it on a dataset it was not trained on.

## Datasets
Downloaded from the UCI repository when the code runs.
- [Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
- [Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume)
- [Beijing PM2.5](https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data)

## First results
Leave-one-dataset-out, mean absolute error in weeks (lower is better), expired models only.
These come from the first version, before the extra warning-sign features were added.

| Test dataset | Models | Expired | Predictor | Fixed 30 days | Training median | Range hit |
|---|---|---|---|---|---|---|
| Traffic | 483 | 56% | 5.5 | 5.9 | 6.6 | 60% |
| Bike | 162 | 85% | 7.0 | 4.1 | 4.2 | 56% |
| Air | 504 | 91% | 6.7 | 3.7 | 4.2 | 41% |

## Run it
    pip install -r requirements.txt
    python shelf_life.py          # UCI data
    python shelf_life.py --demo   # synthetic data

Or open `shelf_life.ipynb` in Colab and choose Run all.

## Limitations
- The predictor does not yet generalize well across datasets.
- Error scores ignore models that never expired.
- Training windows overlap, so the models are not independent samples.
- Needs timestamped, roughly hourly data with a numeric target.
