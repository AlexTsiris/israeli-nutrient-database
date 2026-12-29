# The Israeli National Nutrient Database

Course project for **Advanced Topics in Machine Learning / Data Mining (2026)**, Ariel University.

This project uses the Israeli National Nutrient Database from the Ministry of Health.
The goal is to build a full classification pipeline and an unsupervised analysis on this data.

> **Team:** Alexander Tsiris, Shoval Avraham
>
> **Project proposal:** [docs/project_proposal.pdf](docs/project_proposal.pdf)

---

## About the dataset

The data comes from the Israeli government open data portal:

- **Portal page:** https://data.gov.il/datasets/ministry-health/nutrition-database
- **Publisher:** Ministry of Health (משרד הבריאות)
- **Main file:** `data/raw/moh_mitzrachim.csv` — **4,624 rows × 85 columns**

Every row is a food item or a cooked dish. Every column is a nutrient value.
All values are given **per 100 grams**, so all foods can be compared directly.

The database contains both raw foods (for example `Milk, cow, 3% fat`) and
prepared dishes (for example `Bulgur, cooked with white beans and tomatoes`).

## Files in `data/raw/`

| File | Size | What it contains |
|---|---|---|
| `moh_mitzrachim.csv` | 4,624 × 85 | **Main file.** Foods and dishes with 85 nutrient columns per 100 g |
| `moh_matkonim.csv` | 8,324 × 8 | Recipes: which ingredients are used in each dish, and how much |
| `moh_yehidot_mida.csv` | 108 × 2 | List of measurement units (code → name) |
| `moh_yehidot_mida_lemitzrachim.csv` | 19,024 × 3 | Weight in grams for one unit of each food |

### How the files connect

The main file uses the column `smlmitzrach` as the food code.
The other two files use the name `mmitzrach` for the same code.
The column names are different, but the values are the same, so you can join on them.

### The class label

The dataset has no ready "food category" column. The category is **inside the food code**.
The column `smlmitzrach` is hierarchical:

- the **first digit** gives 9 main food groups
- the **first two digits** give 50 smaller sub-groups

For example, `11111009` (*Milk, cow, 3% fat*) starts with `11`, which is the dairy group.

The 9 main groups are:

| Digit | Group | Rows |
|---|---|---|
| 1 | Milk and dairy | 527 |
| 2 | Meat, poultry and fish | 915 |
| 3 | Eggs | 45 |
| 4 | Legumes and nuts | 272 |
| 5 | Grains and baked goods | 1,064 |
| 6 | Fruit | 299 |
| 7 | Vegetables | 882 |
| 8 | Fats and oils | 87 |
| 9 | Sweets, drinks and other | 533 |

The classes are **not balanced**. The smallest group has 45 rows and the largest has 1,064.
At the 50-class level the imbalance is much stronger. This makes the data a good example
for methods that deal with imbalanced data.

## How the data was downloaded

The download links on the portal are behind a Google login, so they do not work for scripts.
The open CKAN API was used instead. It needs no login:

```
https://data.gov.il/api/3/action/datastore_search?resource_id=<RESOURCE_ID>&limit=1000&offset=<N>
```

The API returns 1,000 rows per request, so the rows were read page by page until all rows were read.
The resource id of the main file is `c3cb0630-0650-46c1-a068-82d575c094b2`.

All files are saved in `utf-8-sig` encoding, so Hebrew text opens correctly in Excel.

## Repository structure

```
.
├── data/
│   ├── raw/        # original data from data.gov.il (not changed)
│   └── processed/  # clean table, created by notebook 01 (not tracked by git)
├── code/           # the three notebooks
├── figures/        # plots for the report
├── outputs/        # results, tables, model metrics
├── docs/           # proposal, course references
└── requirements.txt
```

The file names in `figures/` and `outputs/` start with the number of the notebook that creates them.

## Course references

Every step in the notebooks has a reference like `Ref: R-PCA` in its description.
The file [docs/course_references.md](docs/course_references.md) maps each of these IDs
to the lecture slide or the notebook cell from the course that teaches this step.

## Notebooks

The text in the notebooks is in Hebrew. Each stage ends with a short summary of its results.

| Notebook | Stages | What it does | Run time |
|---|---|---|---|
| [code/01_eda_preprocessing.ipynb](code/01_eda_preprocessing.ipynb) | 1–2 | Data exploration (EDA) and cleaning. Saves `data/processed/nutrients_clean.csv` | < 1 min |
| [code/02_classification.ipynb](code/02_classification.ipynb) | 3–8 | Classification of the 9 food groups with 5 models, plus an extra experiment with the subgroups | ~ 9 min |
| [code/03_clustering.ipynb](code/03_clustering.ipynb) | 9–11 | Clustering with K-Means, Agglomerative and DBSCAN, and comparison with the food groups | ~ 1.5 min |

## How to run

```bash
pip install -r requirements.txt
cd code
jupyter notebook
```

Run the notebooks **in order**: notebooks 02 and 03 read the clean table that notebook 01 creates.
All random steps use `RANDOM_STATE = 42`, so the results are the same in every run.
The main parameters of each stage are in one cell at the start of the stage, so they are easy to change.

## Main results

**Data cleaning.** 4,624 foods → **4,088 foods** with **24 nutrient features** (columns with less than 10% missing values).
Removed: 116 food-frequency questionnaire (FFQ) items that copy other foods, 347 rows that miss more than half of the features, and 73 duplicates.

**Classification (9 food groups).** Pipeline: median imputation → `log(1 + x)` → standardization → model.
Hyperparameters were chosen with `GridSearchCV` and stratified 5-fold cross-validation on the training set (80%).

| Model | Imbalance method | CV Macro-F1 | Test Macro-F1 |
|---|---|---|---|
| **Random Forest** (final model) | SMOTE | 0.907 | **0.922** |
| Gradient Boosting | SMOTE | 0.903 | 0.917 |
| SVM | none | 0.896 | 0.918 |
| KNN | SMOTE | 0.891 | 0.902 |
| Logistic Regression | none | 0.851 | 0.854 |

- The log transform helps the linear and distance-based models a lot; PCA makes all models worse.
- `class_weight="balanced"` and SMOTE raise balanced accuracy, but change Macro-F1 only a little.
- The most important features are carbohydrates, cholesterol, protein, calcium and sodium.
- Many errors are foods whose group in the database is based on the type of food and not on its nutrients
  (for example, beef moussaka is listed under vegetables).
- With 40 subgroups instead of 9 groups, the best test Macro-F1 drops to 0.825 (Random Forest).

**Clustering.** Pipeline: median imputation → `log(1 + x)` → standardization → PCA (85% of the variance, 9 components).

| Method | Clusters | Silhouette | ARI vs. food groups |
|---|---|---|---|
| **K-Means** | 5 | 0.265 | **0.373** |
| Agglomerative (ward) | 3 | 0.230 | 0.146 |
| DBSCAN | 2 + 3.3% noise | 0.470 | 0.008 |

- The clusters follow the **nutritional type** of a food (high protein, watery, dry and energy-dense, ...),
  not the food group. For example, the high-protein cluster holds meat, but also most eggs and a third of the dairy.
- DBSCAN finds one very large cluster: the foods form a continuum and not well separated groups.

## Note on generative AI

Following the course rules, any code or text created or edited with the help of a
generative AI tool is marked with a comment in the code, or in red in the report.

## Data license

The data is public open data from https://data.gov.il/ and belongs to the Israeli
Ministry of Health. It is included here so that the project can be reproduced.
