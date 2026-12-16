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
- The dataset is included: [`data/raw/erz_rating.xlsx`](data/raw/erz_rating.xlsx) (≈ 5.9 MB). Source: the public residential-complex rating [ERZ.RF](https://erzrf.ru/) (ЕРЗ.РФ, Единый ресурс застройщиков); the export was compiled for the project from the public rating. Author metadata and local paths have been removed from the file. Schema description: [`data/README.md`](data/README.md) (in Russian).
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

The description below follows what the notebooks actually do: method parameters are taken from their code, numbers from cell outputs.

### 1. Data preparation (notebooks 01 and 02)
- **Initial inspection.** The export (3,979 × 373) is loaded; the first rows, column types and missing-value counts are displayed.
- **Missing values.** The text marker `#NA` is replaced with a missing value. In notebook 01, missing values in "Размер города" (city size) are filled with "малые до 250" (most cities with missing values fit this category), while missing values in the numeric parameter scores ("Клиентский сервис", "Инженерные системы", "Параметры застройки", "Инфраструктура для автомобилистов", "Потребительские особенности дома и квартир", "Лифты") are not filled: they stay NaN, and the mean skips them when aggregating by region. Zero would mean a low score rather than missing data. The fill of "Размер города" is kept: it is a text column and is not used in clustering (the numeric "Размер города, числ." is used there). In the current export these columns have no missing values, so results are unchanged; before standardization and PCA an assertion checks that the aggregated data contains no missing values. The remaining missing values are only in columns not used for clustering ("Улица" — 428, "Жилая площадь, м2" — 8, "Количество квартир, шт." and the two construction dates — 2,617 each).
- **Duplicates.** Full duplicate rows and duplicates by "ID ЖК" are checked; none are found.
- **Outliers.** Outliers are assessed visually from the histogram of "Оценка ЖК" (with a density estimate). The distribution is close to normal with a right tail; values above 70 are rare but, since complexes belong to different classes, they are not treated as outliers and no rows are removed. No formal criterion (IQR, z-score) was applied. In notebook 02 one complex from the "Боброво" region (row 3076) is additionally removed.
- **Encoding.** Categorical features are not encoded separately: the analysis uses the numeric parameter scores and their numeric counterparts ("Размер города, числ.", "Масштаб проекта, числ."). Text sub-parameter columns are used only for labels.

### 2. Feature selection and aggregation by region
- The unit of analysis is **"Регион для анализа"** (221 regions): complex values are averaged per region (`groupby(...).mean()`).
- **Notebook 01:** clustering by product level uses the region's mean "Оценка ЖК". Clustering by parameters and PCA use **22 parameters**: the 18 main rating parameters plus "Размер города, числ.", "Жилая площадь, м2", "Масштаб проекта, числ." and "HHI". The same computations are repeated separately for the economy, comfort and business classes.
- **Notebook 02:** segmentation uses the **18 main rating parameters** (without the four additional region/project characteristics).
- Why aggregation: the client's task is to group cities (regions), not individual complexes.

### 3. Standardization
Before PCA and K-Means, features are standardized with `StandardScaler` (mean subtracted, divided by the standard deviation). This is needed because parameters have different scales, while K-Means and PCA rely on distances and variances. "Оценка ЖК" is also standardized before clustering by product level.

### 4. PCA (principal component analysis)
- **Notebook 01.** PCA (`random_state=42`) is applied to the 22 standardized regional parameters. PC1 explains **22.4 %** of variance, PC2 — **11.1 %** (about 33 % together); each of the remaining components explains less than 10 %. The code also computes how many components are needed for 75 % of cumulative variance (10 components, 75.6 %), but only the **first two** components are kept for clustering.
- **Interpretation of loadings (all classes).** Largest positive PC1 loadings: "Входные группы, подъезды, МОП" (0.346), "Дворовое пространство" (0.338), "Среда для маломобильных граждан" (0.325), "Безопасность" (0.303) — PC1 reflects the overall quality of the residential complex. For PC2, the largest loadings in absolute value are "Жилая площадь, м2" (0.416), "Масштаб проекта, числ." (0.415) and "Параметры застройки" (0.392), all positive, and "Инфраструктура для массового отдыха" (−0.383) and "Транспортная доступность" (−0.246), negative — PC2 contrasts project scale with the surrounding environment.
- **Relation to the score.** Correlation of PC1 with the region's mean "Оценка ЖК" is **0.797**, of PC2 — **−0.282**.
- **Notebook 02.** PCA on 18 parameters: PC1 explains **23.09 %** of variance, PC2 — 10.8 %; PC1 and PC2 are used for clustering. Why PCA: it reduces dimensionality and noise of correlated parameters and gives a plane convenient for viewing segments.

### 5. K-Means
- **Parameters.** All runs use `random_state=42`; `n_init` = 100 (search over k and clustering by parameters), 150 (clustering by product level, by PCA and by class), 500 (market segmentation in notebook 02), 300 (score ranges within segments). Centroid initialization is the scikit-learn default (`k-means++`).
- **Choosing k.** For each variant, elbow (inertia) and silhouette plots are drawn: in notebook 01 for k from 2 to 10, in notebook 02 for k from 3 to 6. The final k is set in the code: 5 — by product level, by parameters, by housing class and for market segments; 4 — by PCA (all classes, economy, comfort) and in the MDS check; 5 — by PCA for the business class.
- **Cluster labels.** For one-dimensional clusterings (by "Оценка ЖК"), cluster numbers are replaced with levels in ascending order of the cluster center: "низкий", "ниже среднего", "средний", "выше среднего", "высокий" (low … high).
- **Quadrants.** Regions are also split into 4 quadrants by the signs of PC1 and PC2 (boundaries at zero).
- **MDS.** For the economy class, clustering after dimensionality reduction with MDS (4 clusters) was additionally checked.
- Why K-Means: a simple, interpretable method that yields compact groups and is easy to compare across set-ups.

### 6. Silhouette score as the quality metric
The silhouette of an object shows how much closer it is to its own cluster than to the nearest neighboring cluster; it ranges from −1 to 1, and values closer to 1 mean better separated clusters. The mean over all objects is used to compare variants:

| Set-up (notebook 01 unless stated otherwise) | Silhouette |
|---|---:|
| By product level (mean "Оценка ЖК") | 0.535 |
| 22 parameters without PCA | 0.086 |
| PCA (2 components) + K-Means | 0.356 |
| PC1/PC2 quadrants | 0.220 |
| By housing class | 0.524 |
| PCA + K-Means, economy / comfort / business class | 0.277 / 0.317 / 0.333 |
| MDS + K-Means, economy class | 0.298 |
| Market segmentation, 5 segments (notebook 02) | 0.340 |

In notebook 02 the silhouette for k from 3 to 6 is 0.309 / 0.329 / **0.340** / 0.331 — the maximum is at 5 clusters.

### 7. Correlation analysis
- **Pearson correlation** is used (`scipy.stats.pearsonr` and `DataFrame.corr`), together with p-values.
- Sub-parameters are linked to the score columns "Оценка", "Оценка.N": the score column is located right after the sub-parameter column. The correlation of the sub-parameter score with "Оценка ЖК" is computed over all complexes and sorted by absolute correlation (top 10).
- Correlations are also computed **by housing class** (top 5 sub-parameters per class).
- Correlations of sub-parameters with the overall score of their main parameter are computed as well (top 5, interactive charts).
- Why Pearson: the scores are numeric and a simple measure of linear association is needed. Correlation does not imply causation.
- Caveat: sub-parameter scores are components of the overall "Оценка ЖК", so part of the correlation reflects how the rating itself is built rather than an independent effect of the sub-parameter.

### 8. Market segmentation and score ranges (notebooks 02 and 03)
- Regions are split into **5 market segments** by K-Means on PC1 and PC2 (18 parameters).
- Each complex is assigned the segment of its region. Within each "segment × class" pair (economy, comfort, business classes) "Оценка ЖК" is standardized and complexes are split by K-Means into product-level ranges; the number of ranges (1 to 5) is set in the code separately for each pair, and labels are renamed in ascending order of cluster centers.
- **Notebook 03** produces the final table: the range boundaries (minimum and maximum "Оценка ЖК" for the levels "Низкий" … "Высокий") were set there manually (expert adjustment) based on the K-Means clusters from notebook 02. The table contains segments 0–3 and the economy, comfort and business classes; segment 4 is absent from the table (the reason is not stated).

### 9. Limitations
- **Missing values.** Missing values in the numeric parameter scores are not filled with zero (zero would mean a low score); they stay NaN and are skipped when averaging by region. If in another export a region has no values at all for a parameter, the mean becomes NaN and the assertion before standardization will fail.
- **Outliers** were assessed only visually, without a formal criterion.
- **K-Means** is sensitive to the choice of k, feature scaling and (in general) initialization; `random_state=42` and a large `n_init` are fixed, but stability under other initial conditions was not checked. The method assumes convex clusters of similar size.
- **Low silhouette on raw parameters** (0.086 on 22 parameters) means the groups are barely separated in the original space; PCA improves separation (0.356), but the first two components explain only about a third of the variance, so some information is lost.
- **Aggregation by region** hides differences between complexes within a region; averages for regions with few complexes are less stable.
- **Correlations** show association, not influence; sub-parameters are correlated with each other, and sub-parameter scores feed into the overall "Оценка ЖК", so high correlations partly reflect the design of the rating itself.
- **Ranges in notebook 03** were set manually (expert adjustment) based on the K-Means clusters from notebook 02 and are not computed automatically; segment 4 is absent from the table (the reason is not stated).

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

Run the notebooks **in order** (Run All in each): `notebooks/01_eda_and_clustering.ipynb` → `02_market_segmentation.ipynb` → `03_score_ranges_tables.ipynb`. Results (Excel tables and interactive Plotly HTML charts) appear in `results/` (this folder is not committed). Notebook 03 does not read the data: the score range boundaries there were set manually (expert adjustment) based on the K-Means clusters from notebook 02.

Tested on Python 3.13 with the library versions from `requirements.txt`. Static charts are saved in the notebooks; interactive Plotly widgets are re-created on run.

## Author

**Maxim Tarasov** — data analyst.

Contacts:
- GitHub: [mstarasov](https://github.com/mstarasov)
- Telegram: [@mstarasov](https://t.me/mstarasov)
- E-mail: [tarmaxserg@gmail.com](mailto:tarmaxserg@gmail.com)
