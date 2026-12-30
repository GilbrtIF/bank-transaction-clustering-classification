# Bank transaction clustering and classification

**Can a classifier reproduce K-Means labels, and what drives its accuracy?** This project examines 2,537 transaction records from a Dicoding machine learning assignment. After removing incomplete records, duplicates and outliers, 1,945 transactions remained.

[Clustering notebook](01_clustering.ipynb) · [Classification notebook](02_classification.ipynb) · [Windows guide in Indonesian](PANDUAN.md)

## Clustering

The first notebook removes identifiers, IP addresses and dates, encodes categories, filters numeric outliers with the IQR rule, standardizes numeric fields and groups ages into thirds. K-Means with two clusters assigned 980 transactions to one group and 965 to the other. The silhouette score was **0.5722**.

![Two-dimensional PCA projection with K-Means labels and centroids](docs/pca.png)

The plot projects the original labels onto two principal components. A second K-Means model fitted in PCA space is saved separately. Each point represents a transaction, so these groups should not be interpreted as verified customer segments.

## Classification

The second notebook uses a stratified 80/20 split with 1,556 training rows and 389 test rows. The random forest grid search compares 27 settings using five-fold cross-validation. Two checks isolate the contribution of location on the same test rows.

| Method | Correct | Accuracy |
|---|---:|---:|
| Decision Tree | 389/389 | 100.00% |
| Random Forest | 389/389 | 100.00% |
| Tuned Random Forest | 389/389 | 100.00% |
| Location only | 389/389 | 100.00% |
| Random Forest without location | 210/389 | 53.98% |

[Results as CSV](docs/metrics.csv)

## Interpretation

**A city lookup alone matched all 389 test labels.** Removing location reduced Random Forest accuracy to 53.98%. The full score is largely explained by how the clusters were constructed.

Location was encoded alphabetically as integers from 0 to 42. K-Means uses distances, so that arbitrary ordering can outweigh standardized variables such as amount and balance. Each of the 43 cities appeared in only one cluster. The location-only check assigns each city its most frequent training label and falls back to the overall training majority for unseen cities.

K-Means generated the targets on the full dataset before the supervised split. These scores measure agreement with a precomputed partition. They cannot establish fraud detection performance or generalization to future transactions.

## Reproduce

Use Python 3.12. From the repository root, install the dependencies in a virtual environment.

```sh
python -m pip install -r requirements.txt
```

In VS Code with Jupyter support, select that environment and run notebook 01 followed by 02. The first notebook reads the [coursework CSV](https://docs.google.com/spreadsheets/d/e/2PACX-1vTbg5WVW6W3c8SPNUGc3A3AL-AG32TPEQGpdzARfNICMsLFI0LQj0jporhsLCeVhkN5AoRsTkn08AYl/pub?output=csv) unless a local copy exists at `data/transactions.csv`. Run both notebooks from the project root. Generated CSVs and Joblib artifacts stay local. The source URL is external and its contents may change.

## Credits

Gilbert Christian Rumtotmey · UPN “Veteran” Jawa Timur

Portfolio adaptation of the Dicoding BMLP submission. AI-assisted revisions include notebook cleanup, reproducibility checks, a location baseline and a comparison without location. The original clustering and supervised learning tasks are preserved.
