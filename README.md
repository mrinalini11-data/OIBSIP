# OIBSIP: Data Analytics Internship Projects

**Oasis Infobyte (AICTE) Internship | Data Analytics Track**
By **Mrinalini Tripathi** | [LinkedIn](https://www.linkedin.com/in/mrinalini-tripathi-456984313/) | [GitHub](https://github.com/mrinalini11-data)

This repository holds my completed projects from the Oasis Infobyte Data Analytics internship. Each project follows the full analysis workflow: data inspection and cleaning, exploratory analysis, modelling where needed, and clear business recommendations.

---

## Projects at a glance

| Level | Task | Project | Core Skills |
|-------|------|---------|-------------|
| 1 | 1 | [Retail Sales EDA](level-1/task-1-retail-sales-eda) | EDA, data cleaning, visualisation, business insights |
| 1 | 2 | [Customer Segmentation](level-1/task-2-customer-segmentation) | RFM analysis, K-Means clustering, Elbow Method |
| 2 | 1 | [House Price Prediction](level-2/task-1-house-price-prediction) | Linear Regression, feature encoding, RMSE and R² |
| 2 | 2 | [Wine Quality Prediction](level-2/task-2-wine-quality-prediction) | Random Forest, SGD, SVC, class imbalance |
| 2 | 3 | [Fraud Detection](level-2/task-3-fraud-detection) | SMOTE, imbalanced data, Precision/Recall, AUC-ROC |

---

## Project summaries

### 1. Retail Sales EDA (Level 1, Task 1)
**Goal:** Find what drives sales and what a retail business can improve.

- Dataset: **4,310 records, 21 columns**
- Cleaned the data: handled missing values and **removed 109 duplicate rows**
- Analysed sales, profit, customer behaviour, product categories and regions

**Key findings**
- Total revenue was about **₹26.43 Cr**, with **₹4.95 Cr** in recorded profit
- The **South region** generated the highest revenue at **₹7.35 Cr**
- **Books** had the highest average customer satisfaction (3.10/5) and **Sports** the lowest (2.92/5)

**Tools:** Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

---

### 2. Customer Segmentation (Level 1, Task 2)
**Goal:** Group customers by purchasing behaviour to support targeted marketing.

- Built **RFM** (Recency, Frequency, Monetary) features
- Standardised features with `StandardScaler`
- Chose the number of clusters with the **Elbow Method**, then applied **K-Means**
- Profiled each cluster and recommended a marketing action per segment


**Tools:** Python, Pandas, scikit-learn, Matplotlib, Seaborn

---

### 3. House Price Prediction (Level 2, Task 1)
**Goal:** Predict house prices from features such as area, rooms and location.

- EDA, missing-value handling and One-Hot Encoding
- Trained a **Linear Regression** model (80/20 split)
- Evaluated with **MSE, RMSE and R²**, plus actual-vs-predicted and residual plots

**Key results:** `[add R², RMSE, and the top 2 features that affect price]`

**Tools:** Python, Pandas, scikit-learn, Matplotlib, Seaborn

---

### 4. Wine Quality Prediction (Level 2, Task 2)
**Goal:** Predict wine quality from physicochemical properties and compare models.

- Checked class imbalance and used a **stratified** train/test split
- Compared **Random Forest, SGD and SVC** using accuracy, classification report and confusion matrix
- Plotted feature importance for the Random Forest model

**Key results:** `[add the best model, its accuracy, and the most important feature]`

**Tools:** Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn

---

### 5. Fraud Detection (Level 2, Task 3)
**Goal:** Detect fraudulent transactions in a heavily imbalanced dataset.

- Explained why **accuracy is misleading** on imbalanced data
- Handled imbalance with **SMOTE** (`imbalanced-learn`)
- Trained **Logistic Regression** and a tree-based model
- Evaluated with **Precision, Recall, F1 and AUC-ROC**

**Key results:** `[add fraud % in the data, best model, its recall and precision]`

**Tools:** Python, Pandas, scikit-learn, imbalanced-learn, Matplotlib, Seaborn

---

## Repository structure

```
OIBSIP/
├── README.md
├── requirements.txt
├── level-1/
│   ├── task-1-retail-sales-eda/
│   └── task-2-customer-segmentation/
└── level-2/
    ├── task-1-house-price-prediction/
    ├── task-2-wine-quality-prediction/
    └── task-3-fraud-detection/
```

Each project folder contains a Jupyter Notebook (`.ipynb`) with the code and written observations, and the dataset or a link to it.

---

## Tech stack

- **Language:** Python
- **Data:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Machine learning:** scikit-learn, imbalanced-learn
- **Environment:** Jupyter Notebook

---

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/mrinalini11-data/OIBSIP.git
cd OIBSIP

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open any project notebook
jupyter notebook
```

`requirements.txt`:
```
pandas
numpy
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
```

---

## What I learned

- Data quality comes first: duplicates and missing values change every result downstream
- Choosing the right metric matters (for example, Recall over accuracy for fraud)
- Every analysis should end with an action a business can take, not just a chart

---

## Connect

Open to **Data Analyst** and **Business Analyst** roles in India (remote or on-site).
[LinkedIn](https://www.linkedin.com/in/mrinalini-tripathi-456984313/)

*Internship tasks completed as part of the Oasis Infobyte (AICTE) Data Analytics program.*
