# Online Retail RFM Customer Segmentation

Customer segmentation on the public Online Retail dataset using RFM analysis and K-Means clustering. The notebook turns raw transaction lines into four actionable customer segments (Champions, Loyal Customers, At-Risk / High-Value Churn, Lost / Low-Value) and validates the clustering with a silhouette score.

## Dataset

- **Online Retail** — UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/352/online+retail (DOI 10.24432/C5BW33)
- ~541,909 transaction lines from a UK-based online gift retailer, 01-Dec-2010 to 09-Dec-2011.
- The dataset is **not** included in this repo (it is ~23 MB). Download `Online Retail.xlsx` from the UCI page, convert it to CSV (or point `DATA_PATH` at the xlsx), and set `DATA_PATH` in the notebook.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook 02_RFM_Clustering_Analysis.ipynb
```

Run the cells top to bottom. Everything after the data load works from the loaded dataframe; no other inputs are needed.

## What the segments mean

The notebook derives each segment from the cluster centroids (never from hardcoded cluster IDs): high frequency and spend with recent activity is the best segment; long absence with few orders and low spend is the lost segment. From the saved run (k = 4, silhouette = 0.3371, 4,338 customers):

| Segment | Recency (days) | Frequency (orders) | Monetary (spend) | Customers |
| --- | --- | --- | --- | --- |
| Champions | 12.1 | 13.7 | 8,074 | 716 |
| At-Risk / High-Value Churn | 71.1 | 4.1 | 1,803 | 1,173 |
| Loyal Customers | 18.1 | 2.1 | 552 | 837 |
| Lost / Low-Value | 182.5 | 1.3 | 343 | 1,612 |

Suggested actions: reward Champions with loyalty perks and referral programs; cross-sell to Loyal Customers; win back At-Risk customers with direct offers; treat Lost / Low-Value as low-priority or reactivation-test only.

## Repo contents

- `02_RFM_Clustering_Analysis.ipynb` — the full analysis: cleaning, anomaly check, RFM scoring, EDA, k selection, clustering, segment mapping, 3D visualizations.
- `requirements.txt` — Python dependencies.

## Limitations

- The saved outputs come from the original run; the corrected mapping table and segment counts were re-derived from that run's saved cluster statistics (a relabeling, not new numbers). Re-running with the dataset reproduces everything end to end.
- The static matplotlib figure was removed because it showed the old reversed labels; it regenerates correctly on run. The interactive Plotly figure now calls `fig.show()`.
- Silhouette of 0.3371 means moderate separation, which is typical for RFM data; the segments are a business tool, not hard boundaries.
- Customer `12346` (Frequency = 1, Monetary ≈ 77,184) is flagged in the notebook as a probable cancelled/returned order or one-off wholesale purchase. That is an inference, not a verified fact.
- Recency is measured relative to the dataset's last invoice date (Dec 2011), so the segments describe that snapshot, not current customers.
