# Data-Mining-Business-Intelligence-Analysis-of-Olist-E-Commerce-Data
This includes Association Rule Mining, K-Means Clustering, and Classification—to the Olist Brazilian E-Commerce dataset. It explores customer purchasing patterns, segments users based on RFM metrics, and predicts delivery satisfaction. The analysis provides actionable business intelligence to optimize logistics and marketing strategies.

This project applies advanced data mining and business intelligence techniques to the **Olist Brazilian E-Commerce Dataset** (2016–2018). The goal is to derive actionable insights from real commercial data through market basket analysis, logistical bottleneck prediction, and customer segmentation.

Key Objectives:
Market Basket Analysis: Discovering purchasing patterns and frequent itemsets.
Logistical Prediction: Classifying factors leading to late deliveries and customer dissatisfaction. 
Customer Segmentation: Clustering the customer base for targeted marketing strategies.

📊 Dataset Description

The analysis utilizes approximately 115,000 merged records sourced from Kaggle. The raw data consists of 9 relational tables including Orders, Items, Customers, Reviews, Products, and Payments.

Key Features include:

`order_id`, `customer_id`, `order_status`.

`order_purchase_timestamp`, `order_delivered_customer_date`.
 
`price`, `freight_value`, `customer_state`, `product_category_name`.


🛠️ Tech Stack

Language: Python 3.x.

Data Manipulation: Pandas, NumPy.
 
Visualization: Matplotlib, Seaborn.

Machine Learning: Scikit-Learn (Decision Tree, Random Forest, KNN, K-Means).
 
Mining: Mlxtend (Apriori, Association Rules).

⚙️ Methodology & Preprocessing

1. 
Data Integration: Merging multiple relational tables to create a unified transaction view.

2. 
Data Cleaning: Handling missing values and removing records with null critical fields (e.g., `review_score`).

3. 
Feature Engineering: Calculated `delivery_days` by subtracting purchase timestamps from delivery timestamps.

Converted categorical product names into English.

4. 
Exploratory Data Analysis (EDA): Analyzed correlation between delivery speed and review scores, and identified seasonal sales trends.

📈 Models & Analysis
 
Association Rule Mining: Used FP-Growth to identify frequent itemsets despite high data sparsity.

Classification: Implemented Decision Tree, Random Forest, and KNN to predict customer satisfaction.
 
Clustering: Utilized K-Means for RFM (Recency, Frequency, Monetary) segmentation after log transformation and scaling.

