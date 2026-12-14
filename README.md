# Customer Segmentation with K-Means Clustering

This project applies K-Means clustering to **customer segmentation** using the [Mall Customers dataset on Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) (`Mall_Customers.csv`), grouping customers into distinct segments based on their annual income and spending score.

While demonstrated on the Mall Customers dataset, the notebook also works with any standard CSV dataset (with at least 2 numeric columns and 10+ rows). Place a different CSV inside the data/ folder, and it will automatically pick the last two numeric non-ID columns, scale the data, find the best number of clusters, and export all updated plots to graphs/.

## Concepts Covered

- **Data Preprocessing:** Encoding categorical text columns (`LabelEncoder`) and scaling numeric features to a 0–1 range (`MinMaxScaler`) so distance calculations aren't skewed by larger numbers.
- **Elbow Method:** Running K-Means for `k` from 1 to 10 and plotting inertia (Sum of Squared Error) to find where the curve bends.
- **Silhouette Score:** Comparing silhouette scores across `k = 2` to `10` to confirm the optimal number of clusters.
- **Cluster Visualization & Interpretation:** Fitting the final model with a fixed `random_state` for reproducibility, plotting each cluster with `cluster_centers_`, and summarizing what each group represents.

## Technologies Used

- **Python 3**
- **pandas** for loading and inspecting the CSV data
- **scikit-learn** for preprocessing (`MinMaxScaler`, `LabelEncoder`), clustering (`KMeans`), and evaluation (`silhouette_score`)
- **matplotlib** for plotting and saving graphs
- **Jupyter Notebook**

## Project Structure

```
.
├── data/                     # Dataset folder (Mall_Customers.csv or any CSV)
├── graphs/                   # Generated PNG plots saved automatically
├── kmeans_clustering.ipynb   # Main clustering notebook
└── README.md
```

## How to Run

1. Install the required libraries:
   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```
2. Place your CSV file inside the `data/` folder (currently set up with `Mall_Customers.csv`).
3. Execute the notebook from your terminal:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace kmeans_clustering.ipynb
   ```
   Or open it in your browser with `jupyter notebook kmeans_clustering.ipynb` and run all cells.