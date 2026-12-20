# Course references: which lecture supports each step

<!-- GenAI note: this file was written with the help of Claude (Anthropic) and checked by the team. -->

This file maps every step of the project to the course material that teaches it.
In the code, each step has a comment such as `# Ref: R-PCA` that points to a row in this file.
During the code review you can open the slide or notebook cell listed here.

**Where the files are.** The course files are **not** in this repository. They sit in the folder
`учебный материал`, next to the repository folder. The links below are relative, so they
work on our own computers (for example in VS Code). The course slides say "all rights reserved, do not
distribute" (see `1 - Introduction (1).pdf`, slide 2), so we do not upload them to GitHub.

**How to read a reference.** `P12` means PDF page 12. `C7` means cell 7 of a Jupyter notebook,
counted from the top and including markdown cells. To open a PDF on one page,
add `#page=12` to the link in a browser.

**Course material version.** The course folder has duplicate copies, for example `(1)`, `(2)` and `(3)`. The
table uses one copy of each file. Two lectures have two **different** versions:
- `Imbalanced Data (1).pdf` (41 pages, newer) and `Imbalanced Data (2).pdf` (33 pages). We cite **(1)**.
- `EnsamlbeLearning (1).pdf` (96 pages) and `EnsamlbeLearning (2).pdf` (90 pages). We cite **(1)**.

---

## 0. Project requirements

| Topic | Source |
|---|---|
| What the project must include: at least 5 classifiers, at least 3 clustering models, GitHub, README, `requirements.txt` | [Course_Project_2026 (2).pdf](<../../учебный материал/Course_Project_2026 (2).pdf>) P1–P2 |
| Final report: at most 7 pages; oral defense: "change a few parameters in the code" | Course_Project_2026 P3 |
| GenAI rule: mark AI-written code with comments and AI-written text in red | Course_Project_2026 P3–P4 |

---

## 1. Preprocessing

| ID | Project step | Lecture slides | Code example |
|---|---|---|---|
| R-EDA | Look at the data first (`info`, `describe`, plots) | [1 - Introduction (1).pdf](<../../учебный материал/1 - Introduction (1).pdf>) P19–P31 (EDA in four steps: P28); [Data and Preprocessing (1).pdf](<../../учебный материал/Data and Preprocessing (1).pdf>) P69–P93 (summary statistics, box plots, histograms) | [lecture2 (1).ipynb](<../../учебный материал/lecture2 (1).ipynb>) C3–C5 |
| R-MISSING | Drop columns with many missing values; fill the rest with the **median** | Introduction P35–P36 ("Impute small gaps; drop mostly-empty columns"); Data and Preprocessing P33–P34 (`SimpleImputer(strategy="median")`); [Lecture1 (2).pdf](<../../учебный материал/Lecture1 (2).pdf>) P84–P100 | lecture2 (1).ipynb C8–C9 |
| R-LEAK | Remove IDs, text, dates and the food code to avoid **data leakage** | [Classification (1).pdf](<../../учебный материал/Classification (1).pdf>) P37–P49 (leakage through features: P40–P42); Data and Preprocessing P35 ("split first, then fit every learned step on the training rows only") | — |
| R-DUP | Find and remove duplicate rows | Introduction P28 (quality check: types, duplicates, missing values); Data and Preprocessing P32 ("real data has noise, outliers, missing values and duplicates") | — |
| R-RULES | Remove inconsistent records found by a rule check (FFQ rows) | Introduction P37 (noise and inconsistency), P47 ("fix inconsistent data with rule checks") | — |
| R-LOG | Log transformation of right-skewed features | **Not covered in the slides.** Related: outliers break scaling, so use `RobustScaler`: Lecture1 P127–P128. External: scikit-learn `FunctionTransformer(np.log1p)` | lecture2 (1).ipynb C16–C18 |
| R-SCALE | Standardization (z-score) | Lecture1 P121–P126; Introduction P53–P56; Data and Preprocessing P56–P62; [clustering (1).pdf](<../../учебный материал/clustering (1).pdf>) P20 (scale before computing distances) | lecture2 (1).ipynb C14–C15; [SVM - code (1).pdf](<../../учебный материал/SVM - code (1).pdf>) P13–P14 |
| R-CORR | Correlation between features; remove redundant ones | Introduction P51; Data and Preprocessing P88–P89; [lesson3_full (2).pdf](<../../учебный материал/lesson3_full (2).pdf>) P27–P37 (feature selection; `mutual_info_classif`: P36); SVM - code P8 (correlation heatmap) | [MultiColVIF (1).ipynb](<../../учебный материал/MultiColVIF (1).ipynb>) C10, C14 (VIF > 5 rule) |
| R-PCA | PCA: how many components, PCA inside a Pipeline after the scaler | [Dimensionality Reduction (1).pdf](<../../учебный материал/Dimensionality Reduction (1).pdf>) P49–P68: keep about 85% of the variance (P62); PCA in a pipeline (P67); three common mistakes (P68); Data and Preprocessing P99–P101; Introduction P64–P66 | [plot_face_recognition.ipynb](<../../учебный материал/plot_face_recognition.ipynb>) C9–C12 |

---

## 2. Classification

| ID | Project step | Lecture slides | Code example |
|---|---|---|---|
| R-SPLIT | 80/20 train/test split with stratification | Lecture1 P115–P116; Data and Preprocessing P39–P41 (stratified sampling keeps rare groups); [lesson4 (1).pdf](<../../учебный материал/lesson4 (1).pdf>) P14 | [random_seed_demo (1).ipynb](<../../учебный материал/random_seed_demo (1).ipynb>) C1–C11 (`random_state`) |
| R-CV | Stratified 5-fold cross-validation | lesson4 (1).pdf P15–P26 (K-fold: P18; repeated CV: P26) | [parallel (1).ipynb](<../../учебный материал/parallel (1).ipynb>) C4 (`RepeatedStratifiedKFold`); [plot_validation_curve (1).ipynb](<../../учебный материал/plot_validation_curve (1).ipynb>) C3 |
| R-PIPE | scikit-learn `Pipeline` (no leakage between folds) | Classification P50–P59; Data and Preprocessing P62; Dimensionality Reduction P67 | [basicPipe (1).ipynb](<../../учебный материал/basicPipe (1).ipynb>) C2–C6; lecture2 (1).ipynb C20 |
| R-GRID | `GridSearchCV` for hyperparameters | [lesson5_improved (1).pdf](<../../учебный материал/lesson5_improved (1).pdf>) P31–P32 | [lecture5_demo (1).ipynb](<../../учебный материал/lecture5_demo (1).ipynb>) C39–C40; [lecture8_demo (1).ipynb](<../../учебный материал/lecture8_demo (1).ipynb>) C37–C38 (C, gamma heatmap), C44 |
| R-LOGREG | Logistic Regression (multiclass) | [lesson7 (1).pdf](<../../учебный материал/lesson7 (1).pdf>) P9–P18; multiclass, one-vs-rest: P31–P40 | [Mulitclass (1).ipynb](<../../учебный материал/Mulitclass (1).ipynb>) C4–C9 |
| R-RF | Random Forest | lesson5_improved P24–P30; [EnsamlbeLearning (1).pdf](<../../учебный материал/EnsamlbeLearning (1).pdf>) P13–P25 (bagging, OOB) | lecture5_demo (1).ipynb C29–C37 |
| R-KNN | k-Nearest Neighbors | [lesson6 (1).pdf](<../../учебный материал/lesson6 (1).pdf>) P2–P27 (choosing k: P20–P23; distances: P15–P18); Lecture1 P48 | Data and Preprocessing P62 (kNN with and without a scaler) |
| R-SVM | SVM (RBF kernel, C and gamma) | [lesson8 (1).pdf](<../../учебный материал/lesson8 (1).pdf>) P1–P69 (soft margin: P26–P28; kernels: P44–P66); [cs229-notes3 (1).pdf](<../../учебный материал/cs229-notes3 (1).pdf>) (theory) | lecture8_demo (1).ipynb C14–C39; SVM - code P9–P14 |
| R-GB | Gradient Boosting | EnsamlbeLearning (1) P26–P56 (boosting, AdaBoost, gradient boosting: P54–P56); XGBoost/LightGBM/CatBoost: P81–P91 | — |
| R-COMPARE | Compare several models on the same data | — | lecture8_demo (1).ipynb C47–C50 (SVM vs KNN vs LogReg vs RF) |

### Imbalanced classes

| ID | Project step | Lecture slides | Code example |
|---|---|---|---|
| R-IMB | Why imbalance is a problem; accuracy is misleading | [Imbalanced Data (1).pdf](<../../учебный материал/Imbalanced Data (1).pdf>) P4–P5; [L12b_Imbalanced_Data_Warmup_Quiz.pdf](<../../учебный материал/L12b_Imbalanced_Data_Warmup_Quiz.pdf>) P3–P10 | [imbalanced_learning_do_and_dont (1).ipynb](<../../учебный материал/imbalanced_learning_do_and_dont (1).ipynb>) C2–C5 |
| R-WEIGHT | `class_weight="balanced"` | Imbalanced Data (1) P40–P41 (formula n / (classes × count) and results) | imbalanced_learning_do_and_dont (1).ipynb C10–C11 |
| R-SMOTE | SMOTE only on the training data in each fold | Imbalanced Data (1) P27–P30 (variants: P31–P34) | imbalanced_learning_do_and_dont (1).ipynb C8–C9 ("Don't oversample before splitting"); [imbalanced_learning_imblearn (1).ipynb](<../../учебный материал/imbalanced_learning_imblearn (1).ipynb>) C9–C10; [bank (1).zip](<../../учебный материал/bank (1).zip>) notebook C27–C28 |
| R-IMBPIPE | `imblearn.pipeline.Pipeline` (SMOTE inside cross-validation) | **Not covered in the slides.** The idea comes from the "Don't oversample before splitting" cell above. External: imbalanced-learn docs, `imblearn.pipeline.Pipeline` | — |

### Evaluation and interpretation

| ID | Project step | Lecture slides | Code example |
|---|---|---|---|
| R-METRICS | Confusion matrix, precision, recall, F1 | Classification P11–P22 (F1: P21) | lecture5_demo (1).ipynb C41–C43; lecture8_demo (1).ipynb C51–C52 |
| R-MACROF1 | Macro-F1 for imbalanced classes | Imbalanced Data (1) P41 ("Accuracy hides the difference ... Macro F1 shows the change") | — |
| R-BALACC | Balanced Accuracy | **Not covered in the slides.** External: scikit-learn `balanced_accuracy_score` (the mean recall of all classes) | — |
| R-FI | Random Forest feature importance (MDI) | lesson5_improved P30 | lecture5_demo (1).ipynb C34 (SHAP: C35) |
| R-PERM | Permutation importance | lesson5_improved P30 mentions it ("Use permutation importance for critical tasks"). External: scikit-learn `permutation_importance` | — |

---

## 3. Clustering (unsupervised)

| ID | Project step | Lecture slides | Code example |
|---|---|---|---|
| R-KMEANS | K-Means and k-means++ | clustering (1).pdf P62–P78 (scikit-learn and `inertia_`: P72; k-means++: P77) | — |
| R-ELBOW | Elbow method for k | clustering P79, P95–P97 | — |
| R-AGGLO | Agglomerative (hierarchical) clustering, linkage choice | clustering P31–P61 (linkages: P46–P58; code: P59; scaling: P60, P108) | — |
| R-DBSCAN | DBSCAN, eps by the k-distance plot, share of noise points | clustering P87–P93 (noise label −1: P91; choosing eps: P93) | — |
| R-SIL | Silhouette score | clustering P98–P100 | [Silhouette (1).py](<../../учебный материал/Silhouette (1).py>) |
| R-DB | Davies–Bouldin index | **Not covered in the slides.** External: scikit-learn `davies_bouldin_score` | — |
| R-ARI | Adjusted Rand Index against the real food groups | clustering P101–P103 | — |
| R-NMI | Normalized Mutual Information | **Not covered in the slides.** Related: mutual information (lesson3_full P36). External: scikit-learn `normalized_mutual_info_score` | — |
| R-CHOOSE | How to choose and compare clustering methods | clustering P105–P108 | — |
| R-TSNE | 2-D plots with PCA and t-SNE | Dimensionality Reduction P82–P93 (parameters: P91; how to read the plot: P92; perplexity: P93) | [pcaTSNE (1).py](<../../учебный материал/pcaTSNE (1).py>) |

---

## 4. Optional parts (only if we add them)

| ID | Topic | Source |
|---|---|---|
| R-ANOMALY | Anomaly detection, for example foods with unusual nutrient values | [Outlier Discovery and Anomaly Detection (1).pdf](<../../учебный материал/Outlier Discovery and Anomaly Detection (1).pdf>) (Isolation Forest: P52–P55; LOF: P44–P49; DBSCAN noise: P58–P59); [isolationForest (1).ipynb](<../../учебный материал/isolationForest (1).ipynb>); [plot_lof_outlier_detection (1).ipynb](<../../учебный материал/plot_lof_outlier_detection (1).ipynb>); [outlierWine.ipynb](<../../учебный материал/outlierWine.ipynb>) |
| R-RECSYS | Recommendation, for example a substitute food with a similar nutrient profile | [Recommender_system_in_Python_updated (1).pdf](<../../учебный материал/Recommender_system_in_Python_updated (1).pdf>) (similarity: P14–P21; content-based: P22–P25); [recsys_lecture_students (1).zip](<../../учебный материал/recsys_lecture_students (1).zip>) |

---

## Methods that are not in the course material

The proposal includes some methods that the slides do not teach. For these we cite the
library documentation, and in the report we explain why we chose them:

- Log transformation (`FunctionTransformer(np.log1p)`)
- `imblearn.pipeline.Pipeline` with SMOTE inside cross-validation
- Balanced Accuracy
- Permutation importance (the slides only mention it)
- Davies–Bouldin index
- NMI

The course rules allow this. Question 2 in Course_Project_2026 P4 says: "you are not restricted to them".
