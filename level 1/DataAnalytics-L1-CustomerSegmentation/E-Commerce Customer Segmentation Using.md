# E-Commerce Customer Segmentation Using Python and K-Means Clustering

## 1. Project Overview

This project focuses on understanding customer purchasing behaviour and dividing customers into meaningful groups using machine learning.

The goal is to identify customers with different spending habits, purchasing frequencies, and levels of engagement so that businesses can make better marketing decisions.

Instead of treating every customer the same, this project uses **RFM analysis and K-Means clustering** to discover customer behaviour patterns from transaction data.

## 2. Business Problem

E-commerce businesses have a large number of customers, but not every customer behaves in the same way.

Some customers purchase frequently and spend more money, while others make occasional purchases or have not purchased recently.

When a business sends the same marketing campaigns, offers, and discounts to every customer, it may waste marketing resources and miss opportunities to retain valuable customers.

### Key Business Questions

- Who are the most valuable customers?
- Which customers purchase frequently?
- Which customers spend more but purchase less often?
- Which customers may need attention to encourage repeat purchases?
- How can customers be grouped to support targeted marketing?
- How can a business improve customer retention and engagement?

## 3. Why Customer Clustering?

Customer clustering is an unsupervised machine learning technique.

It groups customers based on similarities in their purchasing behaviour without requiring predefined customer labels.

For this project, clustering helps move from a general customer list to behaviour-based customer segments.

**The purpose is not just to create clusters, but to understand what each cluster represents from a business point of view.**

## 4. Project Workflow

### Step 1: Data Loading and Understanding

The dataset is loaded into Python using Pandas.

The initial analysis includes:

- Understanding the dataset structure
- Reviewing column names and data types
- Checking the number of rows and columns
- Examining customer and transaction information
- Identifying missing values and potential data-quality issues

This step helps understand what information is available before starting the analysis.

### Step 2: Data Cleaning

The dataset is prepared for analysis by handling data-quality issues.

The cleaning process includes:

- Identifying missing values
- Handling numerical missing values using category-wise IQR-based logic where appropriate
- Filling categorical missing values using the mode
- Reviewing data types and inconsistent values
- Preparing the transaction data for customer-level analysis

The purpose of cleaning is to reduce data-quality problems that could affect the results of the analysis.

### Step 3: Customer Behaviour Analysis

Before clustering, customer purchasing behaviour is summarized using descriptive metrics.

Examples include:

- Average purchase value
- Purchase frequency
- Total customer spending
- Customer lifetime value (CLV) estimate

These metrics help understand how customers behave and which variables may be useful for segmentation.

### Step 4: RFM Feature Engineering

RFM stands for:

| Feature | Meaning | Business Interpretation |
|---|---|---|
| Recency | How recently a customer made a purchase | Recent activity and engagement |
| Frequency | How often a customer purchases | Customer purchasing habit |
| Monetary | How much a customer spends | Customer spending value |

RFM analysis transforms transaction-level data into customer-level behavioural features.

It provides a structured way to compare customers using their purchase history.

### Step 5: Feature Scaling

Customer spending and purchasing frequency can have different numerical ranges.

For example, monetary values may be much larger than purchase frequency.

StandardScaler is used to scale the selected features so that one feature does not dominate clustering simply because it has a larger numerical range.

Log transformation may also be applied to highly skewed numerical features before scaling.

### Step 6: Finding the Number of Clusters

K-Means requires the number of clusters to be selected in advance.

To help choose an appropriate value, the project uses:

- **Elbow Method:** Examines how the within-cluster sum of squares changes as the number of clusters increases.
- **Silhouette Score:** Evaluates how well customers fit within their assigned clusters compared with other clusters.

These methods help assess clustering quality and guide the selection of the number of customer groups.

### Step 7: K-Means Clustering

K-Means is applied to the prepared and scaled customer features.

The algorithm groups customers based on similarities in their RFM behaviour.

Each customer receives a cluster assignment.

These cluster labels are then used for customer profiling and business interpretation.

### Step 8: Cluster Profiling

After clustering, the groups are analyzed using their original RFM values.

This step examines:

- Average or median Recency
- Average or median Frequency
- Average or median Monetary value
- Number of customers in each cluster
- Relative spending and purchasing patterns

Cluster profiling is important because a cluster number alone does not explain customer behaviour.

The numerical profiles help convert machine learning output into meaningful customer segments.

### Step 9: Visualization

Visualizations are used to understand the differences between clusters.

The project includes:

- Cluster size comparison
- Customer distribution across clusters
- RFM comparison between clusters
- Scatter plots using different feature combinations
- Cluster-level behavioural patterns

These charts help communicate the analysis to both technical and non-technical audiences.

## 5. What Does Clustering Tell the Business?

Clustering can reveal different types of customer behaviour.

For example, depending on the actual cluster profiles, customer groups may represent:

| Possible Segment | Behaviour | Possible Business Action |
|---|---|---|
| High-value loyal customers | Frequent purchases and high spending | Loyalty benefits and personalized rewards |
| High-value but less active customers | Strong spending history but less recent activity | Retention campaigns and personalized offers |
| Frequent low-spending customers | Regular purchases but lower order value | Bundles, cross-selling, and product recommendations |
| New or developing customers | Limited purchase history | Welcome campaigns and repeat-purchase incentives |
| Occasional or inactive customers | Low frequency or less recent activity | Re-engagement campaigns |

**These are examples of how clusters can be interpreted, not confirmed segment names from the model.** Final segment labels should be assigned after reviewing the actual cluster profiles.

## 6. Findings and Business Insights

The main outcome of this project is a customer-level segmentation model that groups customers according to their purchasing behaviour.

The analysis helps:

- Identify differences in customer spending and purchasing frequency
- Understand which customer groups contribute more value
- Compare customer engagement and purchasing patterns
- Recognize groups that may benefit from retention efforts
- Support more focused marketing strategies instead of treating every customer equally

The actual cluster-level numerical findings, customer counts, and final segment descriptions should be reported from the completed notebook results.

## 7. Business Recommendations

Based on the final cluster profiles, a business can consider:

- Creating different marketing campaigns for different customer groups
- Providing loyalty benefits to high-value customers
- Designing retention campaigns for valuable customers who have become less active
- Encouraging repeat purchases among occasional customers
- Testing product bundles or cross-selling for frequent low-spending customers
- Monitoring changes in customer segments over time

These recommendations should be validated through campaign performance and customer response data before being treated as proven outcomes.

## 8. Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- RFM Analysis
- K-Means Clustering
- StandardScaler
- Elbow Method
- Silhouette Score

## 9. Project Limitations

- The analysis depends on the available transaction history.
- RFM features do not capture every aspect of customer behaviour, such as customer satisfaction, demographics, or marketing preferences.
- K-Means works best when clusters are reasonably compact and separated; real customer behaviour may not always follow this structure.
- The selected number of clusters affects the final segmentation.
- Historical spending is not a guaranteed prediction of future customer lifetime value.
- Customer segment labels are interpretations of the cluster profiles, not labels generated by the algorithm.
- Marketing recommendations are analytical suggestions and require real-world testing to measure their impact.

## 10. Conclusion

This project demonstrates how transaction data can be transformed into meaningful customer segments using RFM analysis and K-Means clustering.

By identifying similarities and differences in purchasing behaviour, businesses can gain a better understanding of their customers and develop more targeted marketing and retention strategies.

The project combines data cleaning, feature engineering, machine learning, visualization, and business interpretation to turn customer transaction data into actionable analytical insights.

## 11. Future Improvements

- Compare K-Means with alternative clustering algorithms
- Add customer demographics or product preference features if available
- Evaluate segment stability over different time periods
- Develop a dashboard for exploring customer segments
- Test targeted marketing campaigns and measure their results
- Build a model to predict customer churn or future spending

---

**Project Focus:** Customer Behaviour Analysis | RFM Segmentation | Unsupervised Machine Learning | Targeted Marketing | Customer Retention | Python Data Analytics
