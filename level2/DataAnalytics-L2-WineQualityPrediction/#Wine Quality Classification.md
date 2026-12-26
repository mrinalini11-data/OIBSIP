# Wine Quality Classification

Predicting whether a red wine is **good** (quality 7 or higher) from its chemical properties, using three classification models.

## Objective

Train and compare Random Forest, SGD and Support Vector Classifier (SVC) models, and choose the most suitable one for deployment.

## Dataset

`WineQT.csv`

- 1143 rows: 11 chemical features, `quality` and `Id`
- No missing values
- 1018 rows after removing `Id` and 125 duplicates
- Quality scores range from 3 to 8

| Quality | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|
| Wines | 6 | 33 | 433 | 409 | 122 | 15 |

## Tech Stack

Python, pandas, numpy, scikit-learn, seaborn, matplotlib, Jupyter Notebook

## How to Run

1. Install the libraries:

   ```bash
   pip install pandas numpy scikit-learn seaborn matplotlib notebook
   ```

2. Start Jupyter with `jupyter notebook`.
3. Create a notebook (for example `wine_quality.ipynb`) and add the project cells.
4. Keep `WineQT.csv` in the same folder and run all cells in order.

## Workflow

1. Load and inspect the data
2. Remove duplicates
3. Explore distributions and correlations
4. Check class imbalance
5. Convert quality into a binary target (good = 7 or higher)
6. Split the data 80/20 with stratification
7. Train the three models with balanced class weights (features scaled for SGD and SVC)
8. Evaluate and compare the models
9. Plot Random Forest feature importance

## Results

| Model | Accuracy | Balanced Accuracy | Macro F1 | ROC AUC |
|---|---|---|---|---|
| **Random Forest** | **0.877** | **0.835** | **0.777** | **0.919** |
| SVC | 0.828 | 0.791 | 0.714 | 0.902 |
| SGD | 0.701 | 0.734 | 0.604 | 0.807 |

## Key Insights

- Only 13.5% of wines are good, so accuracy alone is misleading. Always predicting "not good" would score 0.868 on the test set.
- Alcohol, volatile acidity and sulphates are the most important features in the Random Forest.
- Higher alcohol is linked with better quality, and higher volatile acidity with lower quality.

## Conclusion

Random Forest is the most suitable of the three models. It found 21 of the 27 good wines in the test set.

## Limitations

- About half of the wines predicted as good are not (precision 0.53), so use the model to shortlist wines, not to make the final decision.
- The test set has only 27 good wines, so scores may change with a different split.
- The model predicts good or not good, not the exact quality score.

## Future Work

- Collect more high and low quality wines
- Tune model settings with grid search
- Adjust the decision threshold to reduce false alarms