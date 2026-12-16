# 🛒 Shopper Spectrum – Customer Segmentation & Product Recommendations

RFM + KMeans customer segmentation and item-based collaborative-filtering product recommendations for an online retailer (Dec 2022 – Dec 2023 transactions), served through a Streamlit app.

## Structure
```
app.py                          Streamlit app (recommender + segment predictor)
notebooks/Shopper_Spectrum.ipynb  Full analysis: cleaning, EDA, RFM, clustering, recommender, model export
models/                         rfm_kmeans_pipeline.joblib, item_similarity.joblib, cluster_meta.json
data/                           the two source CSVs + customer_rfm_segments.csv (output)
images/                         charts exported from the notebook
requirements.txt
```

## Run
```bash
pip install -r requirements.txt
streamlit run app.py            # models are already trained and saved
# To retrain / regenerate charts: open notebooks/Shopper_Spectrum.ipynb and Run All
```

## Method summary
| Step | Detail |
|---|---|
| Cleaning | 541,909 rows → 392,692 (drop missing CustomerID, cancelled `C…` invoices, qty/price ≤ 0, exact duplicates) |
| RFM | Recency vs snapshot (last date + 1 day), Frequency = distinct invoices, Monetary = total spend; 4,338 customers |
| Preprocessing | `log1p` → `StandardScaler` (data is heavily right-skewed) |
| Clustering | KMeans, k = 4 (elbow, silhouette, Davies-Bouldin; compared with Hierarchical & DBSCAN) |
| Labels | High-Value, Regular, Occasional, At-Risk – assigned by rule from cluster averages |
| Recommender | Customer × product binary matrix (products with ≥ 20 buyers), item-item cosine similarity, top 5 |

## Results
| Segment | Customers | Avg Recency (d) | Avg Freq | Avg Spend | % revenue |
|---|---|---|---|---|---|
| High-Value | 16.3% | 12 | 13.8 | 8,113 | 64.7% |
| Regular | 27.0% | 70 | 4.1 | 1,805 | 23.8% |
| Occasional | 19.3% | 18 | 2.1 | 543 | 5.1% |
| At-Risk | 37.3% | 183 | 1.3 | 348 | 6.3% |

Recommender leave-one-out hit-rate@10 ≈ 22% vs ≈ 4.5% for a popularity baseline.
