# Customer Segmentation Using K-Means Clustering

An exploratory data analysis and customer segmentation project that applies **K-Means clustering** to identify groups of customers with similar demographic, financial, and debt profiles.

The notebook evaluates candidate cluster counts with the elbow method and silhouette score, trains a K-Means model, and visualizes the resulting segments in two and three dimensions.

## Dataset

The project uses `Cust_Segmentation.csv`, which contains 850 customer records and 10 columns.

| Column | Description |
|---|---|
| Customer Id | Unique customer identifier |
| Age | Customer age |
| Edu | Education level |
| Years Employed | Number of years employed |
| Income | Annual income |
| Card Debt | Card debt amount |
| Other Debt | Other debt amount |
| Defaulted | Whether the customer previously defaulted |
| Address | Encoded address code |
| DebtIncomeRatio | Debt as a percentage of income |

`Defaulted` has 150 missing values. It and `Address` are excluded from clustering because the analysis does not treat the default status or address code as model features.

## Methodology

1. Load and inspect the customer dataset.
2. Rename and clean the customer ID column.
3. Remove irrelevant or categorical columns.
4. Select seven numerical features:
   - Age
   - Education
   - Years employed
   - Income
   - Card debt
   - Other debt
   - Debt-to-income ratio
5. Standardize the features with `StandardScaler`.
6. Compare K-Means models using:
   - Elbow method
   - Silhouette score
7. Assign each customer to a cluster.
8. Analyze the cluster means and create 2D and 3D visualizations.

The silhouette analysis selects **2 clusters** for this dataset.

## Cluster Findings

| Cluster | Typical profile | Observed average values |
|---|---|---|
| 0 | Established customers with higher income and more accumulated debt | Age: 42.58, Income: 94.38, Debt-income ratio: 14.02 |
| 1 | Younger customers with lower income and lower debt levels | Age: 32.96, Income: 33.59, Debt-income ratio: 9.12 |

These clusters provide a simple starting point for customer analysis. Cluster 0 generally represents higher-income customers, while cluster 1 represents lower-income customers who are typically younger and earlier in their careers.

> K-Means discovers patterns in the supplied data and does not by itself explain the reason customers belong to a segment. Cluster labels can change if the feature set or preprocessing changes.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Getting Started

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/Josh-chief/Customer-Segmentation-Using-K-Means-Clustering.git
cd Customer-Segmentation-Using-K-Means-Clustering
python -m venv .venv
```

Activate the virtual environment:

**Windows**

```powershell
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
python -m pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Cust_Segmentation.ipynb` and run the cells in order.

## Project Structure

```text
.
├── Cust_Segmentation.csv
├── Cust_Segmentation.ipynb
└── README.md
```

## Future Improvements

- Create a reproducible `requirements.txt` or `environment.yml`
- Handle and evaluate the missing `Defaulted` values instead of excluding the column
- Add per-cluster sample sizes and silhouette values
- Export the clustered dataset for downstream use
- Add principal component analysis for higher-dimensional visualization
- Compare K-Means with other clustering algorithms
- Add unit tests for the data-preprocessing workflow

## Author

Created as a learning project in customer analytics and unsupervised machine learning.
