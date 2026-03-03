# 🛒 Customer Segmentation with K-Means & DBSCAN
A machine learning project that groups mall customers into meaningful segments based on their **Annual Income** and **Spending Score** — because apparently data knows shoppers better than the shoppers know themselves.

---

## 📌 Project Overview

This project applies **unsupervised learning** techniques to the [Mall Customers dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) to discover natural groupings in customer behaviour. No labels. No hints. Just vibes and math.

Built as part of the **Elevvo Data Science & Machine Learning programme**.

---

## 📂 Project Structure

```
customer-segmentation/
│
├── Mall_Customers.csv          # Raw dataset (200 customers)
├── segmentation_complete.ipynb # Full analysis notebook
└── README.md                   # You are here
```

---

## 📊 Dataset

| Column | Description |
|---|---|
| `CustomerID` | Unique customer identifier |
| `Gender` | Male / Female |
| `Age` | Customer age |
| `Annual Income (k$)` | Annual income in thousands USD |
| `Spending Score (1-100)` | Mall-assigned score based on spending behaviour |

**200 rows. Zero null values.** Genuinely the cleanest dataset I've encountered — a beautiful thing at 2am.

---

## 🔧 Tech Stack

- **Python 3.11**
- **Pandas** — data loading & wrangling
- **NumPy** — numerical operations
- **Scikit-learn** — StandardScaler, KMeans, DBSCAN, silhouette_score
- **Matplotlib** — all visualisations

---

## 🚀 What's Inside the Notebook

### 1. 📥 Load & Explore
- Loaded 200 customer records
- Checked for nulls (none — luxury)
- Reviewed distributions and basic statistics

### 2. 🔍 Visual Exploration (EDA)
- Histograms of Annual Income and Spending Score
- Scatter plot of Income vs Spending Score to visually spot clusters before any algorithm touches the data

### 3. ⚖️ Feature Scaling
Applied `StandardScaler` to Annual Income and Spending Score so neither feature bullies the other in Euclidean distance calculations.

### 4. 📐 Finding Optimal k
Used **two methods** because picking k randomly is not a personality trait:
- **Elbow Method** — plots inertia (WCSS) vs k, look for the bend
- **Silhouette Score** — measures how well-separated clusters are (higher = better)

Both agreed: **k = 5** is the move.

### 5. 🎯 K-Means Clustering (k = 5)
Fitted K-Means and produced a clean 2D scatter with centroids marked. Five distinct customer groups emerged.

### 6. 📈 Cluster Analysis *(Bonus)*
Computed per-cluster averages for income, spending score, and age. Visualised with bar charts. Named each segment like a proper data scientist:

| Cluster | Segment | Avg Income | Avg Spend Score |
|---|---|---|---|
| 0 | Medium Income / Medium Spend | $55k | 50 |
| 1 | High Income / High Spend ⭐ | $87k | 82 |
| 2 | Low Income / High Spend | $26k | 79 |
| 3 | High Income / Low Spend | $88k | 17 |
| 4 | Low Income / Low Spend | $26k | 21 |

### 7. 🔬 DBSCAN *(Bonus)*
Threw in DBSCAN because one clustering algorithm is never enough when you're running on caffeine and curiosity.

- Found **7 density-based clusters** automatically — no k required
- Flagged **35 noise points** (outlier customers who don't fit neatly anywhere)
- Parameters used: `eps=0.3`, `min_samples=5`

---

## 🧠 Key Takeaways

- **Unsupervised learning feels like doing a puzzle with no picture on the box.** Stressful. Addictive. Weirdly satisfying.
- Scaling your features before clustering isn't optional — it's the difference between good clusters and chaos.
- The Elbow Method alone is not enough. Pair it with Silhouette Score. Always.
- K-Means gives clean, actionable segments. DBSCAN gives nuance and handles noise. Use both.
- **Cluster 1 (High Income / High Spend)** is every mall's favourite customer. Target accordingly.

---

## ▶️ How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/Jibex-Banks/Customer-Segmentation.git
   cd customer-segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy scikit-learn matplotlib
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook segmentation.ipynb
   ```

4. Run all cells. Watch clusters appear. Feel like a data scientist. You are one.

---

## 📬 Connect

Built by **[Your Name]** — a tech student grinding through machine learning one dataset at a time.

- 🔗 [LinkedIn](https://www.linkedin.com/in/mudathir-mudathir)
- 🐙 [GitHub](https://github.com/Jibex-Banks)

---

## 🏷️ Tags

`machine-learning` `clustering` `k-means` `dbscan` `unsupervised-learning` `data-science` `python` `scikit-learn` `customer-segmentation` `elevvo`