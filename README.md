# Statistical Learning Project: scRNA-seq Clustering (`paul15`)

Unsupervised clustering analysis of ~2,730 mouse myeloid progenitor cells (`sc.datasets.paul15()`) to identify cell subpopulations based on gene expression profiles and validate them against the 19 cell types defined by Paul et al. (2015).

---

## 📁 Repository Structure

```text
scRNAseqProject/
├── data/               # Shared processed AnnData object (paul15_processed.h5ad)
├── notebooks/          # Individual analysis notebooks
│   ├── 01_preprocessing_A.ipynb
│   ├── 02_kmeans_gmm_B.ipynb
│   ├── 03_leiden_C.ipynb
│   └── 04_validation_markers_D.ipynb
├── results/            # Output cluster assignments (.csv) and evaluation metrics
├── figures/            # Exported plots (.png)
├── .gitignore          # Ignored local environment/cache files
└── README.md
```

---

## 👥 Team Roles & Execution Order

1. **Aina Grané (Person A) – Data & Preprocessing (`01_preprocessing_A.ipynb`)**
   * Exploratory Data Analysis (EDA), normalization, `log1p`, Highly Variable Genes (top 10%), PCA, and kNN graph construction.
   * *Generates:* `data/paul15_processed.h5ad` (required before running final versions of notebooks 02 & 03).
2. **Ivet Capdevila (Person B) – Centroid & Distribution Clustering (`02_kmeans_gmm_B.ipynb`)**
   * k-Means and Gaussian Mixture Models (GMM), $k$ selection, internal validation (Silhouette & stability).
   * *Generates:* `results/clusters_B.csv`.
3. **Núria Planas (Person C) – Graph-Based Clustering (`03_leiden_C.ipynb`)**
   * Leiden and Louvain community detection, `resolution` tuning, stability analysis, and comparison with Persona B.
   * *Generates:* `results/clusters_C.csv`.
4. **Daria Lunina (Person D) – External Validation & Biomarkers (`04_validation_markers_D.ipynb`)**
   * ARI/NMI comparison against `paul15_clusters`, contingency heatmaps, marker gene identification (Wilcoxon), and dot/matrix plots.

---

## ⚙️ Environment Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/nplanasmartinez/scRNAseqProject.git](https://github.com/Nuria/scRNAseqProject.git)
   cd scRNAseqProject
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Mac/Linux:
   source .venv/bin/activate
   ```
3. Install required packages:
   ```bash
   pip install scanpy scikit-learn leidenalg igraph seaborn ipykernel
   ```
   *(Note: `louvain` can be executed via `sc.tl.louvain(..., flavor='igraph')` without needing the standalone `louvain` C-compiled package).*

---

## 📌 Shared Conventions & Parameters *(To be updated)*
* **Random seed:** `0` across all stochastic steps
* **Target sum (normalization):** `1e4`
* **Highly Variable Genes:** `345` (10%)
* **Scaling before PCA:** `[TBD]`
* **Number of PCs ($N$):** `[TBD]`
* **kNN `n_neighbors`:** `15`
