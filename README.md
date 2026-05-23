# 🛒 E-Commerce Customer Segmentation 

## 📌 Project Overview
This project applies Unsupervised Machine Learning to identify distinct customer groups for a mall's marketing team. By clustering customers based on their financial behavior, we can optimize marketing budgets, target VIPs, and identify new business opportunities without manually labeling thousands of data points.

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (K-Means Clustering)
* **Visualization:** Matplotlib

## ⚙️ The Process
1. **Data Ingestion:** Loaded customer data (Annual Income and Spending Score).
2. **Algorithm Implementation:** Deployed K-Means clustering to mathematically group customers based on distance without prior labeling.
3. **Data Visualization:** Generated a scatter plot to visually represent the distinct customer clusters.

## 📊 Business Insights & Strategy
Based on the clustering model, I identified three critical demographics for the marketing team:
* 🌟 **The VIPs (High Income / High Spending):** The primary target for the new Luxury Loyalty Program.
* ⚠️ **The High-Risk Customers (Low Income / High Spending):** Customers spending beyond their means. Recommended pausing credit card promotions to this group.
* 🔍 **The Missed Opportunity (High Income / Low Spending):** Customers with high purchasing power who do not shop at this mall. Recommended surveying this group to identify missing retail brands.

## 🚀 How to Run
1. Clone this repository.
2. Open `Customer_Segmentation_Project.ipynb` in Jupyter Notebook.
3. Run all cells to view the clustering and visualization.
