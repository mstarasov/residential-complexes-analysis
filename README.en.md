[🇷🇺 Русский](README.md) | **🇬🇧 English**

# Residential-Complex Rating Analysis (ERZ): New-Build Market Segmentation

> **Summary.** Exploratory analysis and market segmentation of a residential-complex rating (3,979 complexes × 373 columns, 221 analysis regions), prepared for a property developer. Pipeline: data cleaning → standardization → PCA → K-Means (elbow + silhouette) → correlation analysis of sub-parameters with the overall complex score, overall and by housing class → segmentation of regions into 5 market types with score ranges per class.
> Stack: Python, pandas, scikit-learn, matplotlib/seaborn/plotly.

## Business problem

A property developer commissioned an analysis of the residential real-estate market based on a ready-made export of a residential-complex rating. The client's goals:

1. exploratory data analysis (EDA);
2. grouping cities (regions) by product level;
3. finding ways to improve the product, i.e. which complex parameters influence the overall score the most.

## Data

- ERZ rating export: **3,979 complexes × 373 columns**; **221 regions** are used for the analysis (647 localities, 82 Russian regions).
- Target variable — **"Оценка ЖК" (complex score)**: mean 27.3, median 25.35, standard deviation 11.4, min 2.4, max 88.4.
- Housing classes: comfort — 2,382 complexes, economy — 887, business — 530, elite — 180.
- The dataset is included: [`data/raw/erz_rating.xlsx`](data/raw/erz_rating.xlsx) (≈ 5.9 MB). Source: the public ERZ rating (ЕРЗ.РФ); the export was compiled for the project. Author metadata and local paths have been removed from the file. Schema description: [`data/README.md`](data/README.md) (in Russian).
- Column names, class names and notebook text are in Russian, as in the source data.

## Stack

Python 3.13 · pandas · NumPy · scikit-learn · SciPy · matplotlib · seaborn · Plotly · ipywidgets · openpyxl · Jupyter (ipykernel, nbformat).

## Repository structure

```text
.
├── README.md                # Russian version
├── README.en.md             # English version
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md            # source, schema, missing values
│   └── raw/erz_rating.xlsx  # ERZ rating export (3,979 × 373)
├── notebooks/
│   ├── 01_eda_and_clustering.ipynb     # EDA, PCA, K-Means, correlations
│   ├── 02_market_segmentation.ipynb    # 5 market types and score ranges by class
│   └── 03_score_ranges_tables.ipynb    # final score-range tables
├── images/                  # charts used in the README
└── results/                 # Excel/HTML outputs of a run (not committed)
```

## Methodology

1. **Data preparation.** Initial inspection, replacing the `#NA` marker with missing values, filling missing values with 0, checking duplicates and outliers.
2. **Standardization and PCA.** Standardizing the parameters; principal component analysis on region-level aggregated scores.
3. **K-Means clustering.** The number of clusters is chosen with the elbow method and the silhouette score; several set-ups are compared (by product level, by parameters, by PCA, by PC1/PC2 quadrants, by housing class).
4. **Parameter influence analysis.** Correlations of sub-parameters with the overall "Оценка ЖК", overall and separately by class.
5. **Market segmentation.** Regions are split into **5 market types** using **18 main parameters** (PCA + K-Means); within each type, score ranges ("low" … "high") are computed for the economy / comfort / business classes.

## Key findings

### Score distribution

The complex score is close to normally distributed with a long right tail: mean 27.3, median 25.35, std 11.4, range 2.4–88.4. By class: comfort — 2,382, economy — 887, business — 530, elite — 180.

![Histogram of the complex score](images/score_histogram.png)
*Fig. 1. Histogram of the "Оценка ЖК" (complex score) variable, 3,979 complexes.*

### Principal components and region clustering

- PC1 ("quality of residential infrastructure") is strongly correlated with the complex score: **0.797**; PC2 — **−0.282**.
- Silhouette scores by set-up: clustering by product level — **0.535**; 22 parameters without PCA — **0.086**; PCA (2 components) + K-Means — **0.356**; PC1/PC2 quadrants — **0.220**; by housing class — **0.524**. Takeaway: reducing the data to two principal components separates clusters much better than clustering on the raw parameters.

![PCA loadings](images/pca_loadings.png)
*Fig. 2. Parameter loadings on PC1 and PC2.*

### What influences the score most

The strongest correlates of the complex score are: the **management company** (up to 0.61 in one class slice), **hidden engineering niches**, **greenery and landscape design**, **absence of curbs** in the courtyard, **noise- and heat-insulating windows**, and a **car-free courtyard**. In other words, product level is determined first of all by courtyard landscaping, an accessible environment for people with limited mobility, engineering solutions and management quality.

![Top-10 sub-parameters by correlation with the complex score](images/top10_correlations_with_score.png)
*Fig. 3. Top-10 sub-parameters by correlation with the complex score.*

![Top-5 sub-parameters by class](images/top5_correlations_by_class.png)
*Fig. 4. Top-5 most influential sub-parameters by housing class (economy, comfort, business, elite).*

### Market segmentation

Segmentation on 18 main parameters: the first principal component explains **23.09 %** of variance; **5 market types** were identified with a silhouette score of **0.340**. For each market type, score ranges were computed for the economy / comfort / business classes (notebook 03; the table is saved to `results/segmentation_ranges_readable.xlsx`). They make it possible to judge whether a product is strong or weak *relative to its own market type and class*.

![Elbow method and silhouette for segmentation](images/segmentation_elbow_silhouette.png)
*Fig. 5. Elbow method and silhouette score for K-Means on PC1 and PC2 (5 clusters chosen, silhouette 0.340).*

![Market segments in PC1–PC2 space](images/market_segments_pc1_pc2.png)
*Fig. 6. Regions in PC1–PC2 space, colored by market type (segments 0–4). Of the 221 regions, one outlier is excluded during segmentation.*

Note: chart titles and axis labels inside the images are in Russian, as in the notebooks.

## How to reproduce

```bash
git clone <repository-URL>
cd <repository-folder>

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install jupyterlab             # for the Jupyter UI (or open the notebooks in VS Code)

# the data is already in data/raw/erz_rating.xlsx
# to use another file: export REALTY_DATA_FILE=/path/to/file.xlsx
jupyter lab
```

Run the notebooks **in order** (Run All in each): `notebooks/01_eda_and_clustering.ipynb` → `02_market_segmentation.ipynb` → `03_score_ranges_tables.ipynb`. Results (Excel tables and interactive Plotly HTML charts) appear in `results/` (this folder is not committed). Notebook 03 does not read the data: the score ranges there are entered manually from the results of notebook 02.

Tested on Python 3.13 with the library versions from `requirements.txt`. Static charts are saved in the notebooks; interactive Plotly widgets are re-created on run.

## Author

**Maxim Tarasov** — data analyst.

Contacts: _add your GitHub / Telegram / e-mail link_
