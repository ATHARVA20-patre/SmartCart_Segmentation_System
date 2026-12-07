# 🛒 SmartCart Customer Intelligence System

An **unsupervised machine learning** project that segments retail customers into meaningful groups based on their demographics, income, and purchasing behaviour. Using PCA, K-Means, and Agglomerative Clustering, the project uncovers distinct customer personas that a business can use for targeted marketing, personalised offers, and better campaign ROI.

---

## 📌 Problem Statement

A retail business has thousands of customers but treats them all the same way. Mass marketing wastes budget and misses high-value customers.

**Goal:** Group customers into homogeneous segments (without any labels) so that marketing strategies can be tailored to each segment.

- **Task:** Customer segmentation (clustering)
- **Learning type:** Unsupervised

---

## 📊 Dataset

- **File:** `smartcart_customers.csv`
- **Size:** 2,240 customers × 22 columns

| Category | Features |
|----------|----------|
| **Demographics** | Year_Birth, Education, Marital_Status, Kidhome, Teenhome |
| **Income** | Income |
| **Customer history** | Dt_Customer (join date), Recency |
| **Product spending** | MntWines, MntFruits, MntMeatProducts, MntFishProducts, MntSweetProducts, MntGoldProds |
| **Purchase channels** | NumDealsPurchases, NumWebPurchases, NumCatalogPurchases, NumStorePurchases, NumWebVisitsMonth |
| **Engagement** | Complain, Response (campaign response) |

> Only the `Income` column had missing values (24 rows).

---

## 🔄 Project Workflow

### 1. Data Preprocessing
- Filled the 24 missing `Income` values with the **median** (robust to outliers)

### 2. Feature Engineering
| New Feature | Derived From |
|-------------|--------------|
| `Age` | Year_Birth |
| `Customer_Tenure_Days` | Days between joining date and the latest join date in the data |
| `Total_Spending` | Sum of all six product-category spends |
| `Total_Children` | Kidhome + Teenhome |
| `Living_With` | Marital_Status simplified to *Partner* / *Alone* |
| `Education` (simplified) | Grouped into *Undergraduate*, *Graduate*, *Postgraduate* |

Redundant columns (`ID`, `Year_Birth`, `Marital_Status`, `Kidhome`, `Teenhome`, `Dt_Customer`, and the individual spending columns) were dropped.

### 3. Outlier Removal
- Used pair plots to spot extreme values
- Removed unrealistic records (`Age ≥ 90`, `Income ≥ 600,000`), leaving **2,236 customers**

### 4. Encoding & Scaling
- **One-Hot Encoding** for `Education` and `Living_With`
- **StandardScaler** so that all features contribute equally to distance-based clustering

### 5. Dimensionality Reduction (PCA)
- Reduced the 18 scaled features to **3 principal components** for clustering and 3D visualisation
- The 3 components together explain about **45%** of the variance (23.2%, 11.4%, 10.4%)

### 6. Finding the Optimal Number of Clusters
- **Elbow Method** with `KneeLocator` automatically detected **k = 4**
- **Silhouette Score** analysis for k = 2 to 10 to validate the choice
- Combined WCSS and silhouette plot for a side-by-side comparison

### 7. Clustering
- **K-Means** (k = 4)
- **Agglomerative Clustering** (Ward linkage, k = 4)
- Visualised both results in 3D PCA space
- Agglomerative labels were used for the final cluster profiling

### 8. Cluster Characterisation
Profiled each cluster using average income, spending, children, living status, channel usage, and campaign response.

---

## 🎯 Customer Segments Discovered

| Cluster | Avg. Income | Avg. Total Spending | Avg. Children | Living Status | Campaign Response | Persona |
|:-------:|:-----------:|:-------------------:|:-------------:|:-------------:|:-----------------:|---------|
| **0** | ~39.7K | ~222 | 1.24 | With partner | 7.6% | 👨‍👩‍👧 Budget-conscious families |
| **1** | ~72.8K | ~1,237 | 0.51 | With partner | 16.7% | 💎 Affluent premium couples |
| **2** | ~37.0K | ~166 | 1.27 | Alone | 14.2% | 🧍 Low-spending singles with children |
| **3** | ~70.7K | ~1,190 | 0.46 | Alone | **32.0%** | 🌟 High-value singles, most responsive to campaigns |

> Persona names are an interpretation of each cluster's profile. Adjust them to match your own reading of the results.

### Key Insights
- **Income is the main separator.** Clusters 1 and 3 earn nearly twice as much as clusters 0 and 2 and spend roughly **5–7× more**.
- **High-income customers shop across channels.** They make far more catalog purchases (about 5 vs fewer than 1) and store purchases, and visit the website less often.
- **Low-income customers are deal- and web-visit-driven.** They make more deal purchases and have more monthly web visits, but spend little.
- **Cluster 3 is the most responsive to marketing,** with a campaign response rate of about 32%, roughly double that of cluster 1 and four times that of cluster 0. This makes it the best target for promotions.
- **Customers with fewer children spend more** across the board.

### 💼 Business Recommendations
- **Cluster 3:** Prioritise for new campaigns, loyalty rewards, and exclusive offers.
- **Cluster 1:** Upsell premium products through catalog and in-store channels. Re-engage them, since their campaign response is lower than their spending power suggests.
- **Clusters 0 & 2:** Use discounts and bundle deals to increase basket size.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, Matplotlib, Seaborn, Scikit-learn, KneeLocator (`kneed`)
- **Techniques:** PCA, K-Means, Agglomerative (Hierarchical) Clustering, Elbow Method, Silhouette Score
- **Environment:** Jupyter Notebook

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install dependencies
pip install pandas matplotlib seaborn scikit-learn kneed jupyter

# 3. Launch the notebook
jupyter notebook Smart_cart_Intelligence_sys.ipynb
```

> Make sure `smartcart_customers.csv` is in the same folder as the notebook.

---

## 📁 Repository Structure

```
├── Smart_cart_Intelligence_sys.ipynb   # Complete project notebook
├── smartcart_customers.csv             # Dataset
└── README.md
```

---

## 🔮 Future Improvements

- Try other algorithms such as DBSCAN and Gaussian Mixture Models
- Compare clustering quality with the Davies-Bouldin and Calinski-Harabasz indices
- Use more PCA components (or t-SNE / UMAP) to retain more variance
- Add RFM (Recency, Frequency, Monetary) analysis for richer segments
- Build an interactive Streamlit dashboard for exploring segments
- Use the segments as labels for a supervised model that predicts the segment of a new customer

---

## 👤 Author

**Atharva Patre**
[GitHub](https://github.com/ATHARVA20-patre) · [LinkedIn](https://linkedin.com/in/<your-profile>)

⭐ If you found this project useful, consider giving it a star!
