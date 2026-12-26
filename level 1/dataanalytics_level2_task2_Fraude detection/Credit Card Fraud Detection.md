# Credit Card Fraud Detection

A machine learning pipeline that detects fraudulent transactions in a heavily imbalanced dataset.

## Dataset

`credit_card_fraud_10k.csv`: 10,000 transactions, 151 of them fraud (**1.51%**), with no missing values or duplicate rows.

| Column | Description |
|---|---|
| `transaction_id` | Row identifier (not used for training) |
| `amount` | Transaction amount |
| `transaction_hour` | Hour of day, 0 to 23 |
| `merchant_category` | Clothing, Electronics, Food, Grocery or Travel |
| `foreign_transaction` | 1 if foreign |
| `location_mismatch` | 1 if the location does not match |
| `device_trust_score` | Device trust, 25 to 99 |
| `velocity_last_24h` | Recent activity count over 24 hours |
| `cardholder_age` | Age, 18 to 69 |
| `is_fraud` | Target: 1 = fraud |

## Setup

```bash
pip install pandas scikit-learn imbalanced-learn matplotlib seaborn joblib notebook
jupyter notebook
```

Create a notebook (for example `fraud_detection.ipynb`), paste in the notebook cells in order, keep the CSV in the same folder and choose **Run All**.

Tested with pandas 3.0.6, scikit-learn 1.9.1, imbalanced-learn 0.14.2 and seaborn 0.13.2.

## Pipeline

1. Load the data and measure class imbalance.
2. Explore amounts, time of day and other risk signals.
3. Add `is_night` (hours 0 to 3).
4. Make a stratified 80/20 split (121 training frauds, 30 test frauds).
5. Scale numeric features and one-hot encode the merchant category.
6. Compare no treatment, class weights, SMOTE and undersampling using 5-fold cross-validation.
7. Choose the threshold that maximises F2 on out-of-fold training predictions.
8. Evaluate on the test set and analyse feature importance.
9. Benchmark scoring speed.

Resampling runs inside the pipeline, so it never touches validation or test data.

## Key findings

- 80% of fraud occurs between hours 0 and 3.
- Fraud is more often foreign or location-mismatched, with lower device trust and higher velocity.
- Median amounts are similar for both classes; fraud has a heavier upper tail.
- A model that predicts "genuine" every time scores 98.5% accuracy but catches no fraud.

## Results

Final model: **Random Forest with `class_weight='balanced'`**, threshold 0.451.

| Test metric | Value |
|---|---|
| Precision | 1.000 |
| Recall | 0.967 (29 of 30) |
| F1 | 0.983 |
| False alarms | 0 |

Recall is the priority because a missed fraud costs money. Precision is still tracked because false alarms block genuine customers.

## Scalability

One million transactions per hour averages about 278 per second. On a single test core:

| Scoring mode | Speed |
|---|---|
| Random Forest, chunks of 10,000 | 1 million rows in about 10 s |
| Random Forest, one at a time | about 22 to 30 ms each |
| Logistic Regression, one at a time | about 4 ms each |

A production setup would use a message queue such as Kafka, autoscaled scoring workers, a fast feature store and drift monitoring. These timings exclude network, feature lookup and database time.

The notebook saves the model and threshold to `fraud_model.joblib`. Only load joblib files from sources you trust.

## Limitations

- Near-perfect scores suggest the data is synthetic or unusually clean, so real performance is likely to differ.
- The test set has only 30 frauds; one case changes recall by 3.3 points.
- The `is_night` window was chosen using the full dataset, which may make results slightly optimistic.
- The split is random. Validate with a time-based split before real use; this dataset has an hour column but no date.