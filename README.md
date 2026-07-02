# Mental Health in Tech – Clustering Analysis

## Project Description
This project uses unsupervised learning to cluster survey respondents from the 2016 Mental Health in Tech survey. The aim is to reduce the high‑dimensional dataset into interpretable groups that can inform HR about different employee profiles and their attitudes towards mental health.

## Dataset
The dataset is provided as `mental-heath-in-tech-2016_20161114.csv`. It contains ~60 columns with a mix of categorical, ordinal, and free‑text responses from technology workers.

## Requirements
- Python 3.8+
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `yellowbrick` 

Install with:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick

How to Run
Clone the repository.

Ensure the CSV file is in the same directory as the notebook.

Open the Jupyter Notebook:
jupyter notebook mental_health_clustering.ipynb

Run all cells. The notebook will:

Load and explore the data

Preprocess (handle missing values, encode categories, scale)

Apply PCA for dimensionality reduction

Perform K‑means clustering (with elbow and silhouette evaluation)

Visualise clusters and interpret them

Save cluster profiles and summary statistics

