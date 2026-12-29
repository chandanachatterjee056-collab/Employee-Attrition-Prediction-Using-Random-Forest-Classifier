# 📊 Employee Attrition Prediction Using Random Forest Classifier

Predicting which employees are likely to leave, so that HR can act before they resign.

**Team DS Enthusiasts · 5th Semester, CSE**

## 🎯 Problem Statement

Employee turnover is costly: recruitment, onboarding and the loss of institutional knowledge. This project analyses historical HR data and builds a binary classification model for `Attrition`, moving from reacting to resignations to spotting risk early.

| Class | Meaning | Employees |
|---|---|---|
| Yes (1) | Employee left (positive class) | 237 (16.1%) |
| No (0) | Employee stayed | 1,233 (83.9%) |

### 🌲 Why Random Forest?

- **Non-linear patterns:** captures interactions such as income, overtime and job satisfaction acting together.
- **Mixed data:** works with numeric and (encoded) categorical features without scaling.
- **Stability:** averaging many trees reduces overfitting compared with a single decision tree.
- **Explainability:** feature importance and SHAP show what drives the predictions.

## 🗂️ Dataset

1,470 rows and 35 columns (IBM HR Analytics Employee Attrition dataset), covering demographics, job profile, compensation, satisfaction and tenure. There are no missing values or duplicate rows.

`EmployeeCount`, `Over18`, `StandardHours` and `EmployeeNumber` are dropped as they carry no predictive information.

## 📓 Notebook Structure

| # | Section | What it covers |
|---|---|---|
| 1 | Project introduction | Problem statement, objectives, business challenge |
| 2 | Libraries and data loading | Imports, dataset overview |
| 3 | Data cleaning | Quality checks |
| 4 | Exploratory data analysis | Univariate, bivariate and multivariate analysis, statistical tests |
| 5 | Feature engineering | 17 new features (ratios, domain features, interactions, flags, bins, log transforms) |
| 6 | Preprocessing | IQR outlier detection, business rule validation, missing values, scaling and encoding experiments |
| 7 | Feature selection | Variance threshold, correlation, Chi-square, ANOVA, RFE, Random Forest importance |
| 8 | Class imbalance | SMOTE demonstration on training data |
| 9 | Model training | Stratified 75/25 split, SMOTENC pipeline, baseline Random Forest |
| 10 | Hyperparameter tuning | `RandomizedSearchCV`, 20 candidates, 5-fold stratified CV, ROC-AUC scoring |
| 11 | Explainability | Feature importance, SHAP beeswarm, heatmap and bar plots |
| 12 | Key observations | Findings and HR recommendations |

## ⚙️ Modelling Approach

1. Stratified split: 1,102 training rows and 368 test rows.
2. `SMOTENC` sits inside an `imblearn` pipeline, so only training data (and each CV training fold) is resampled.
3. Numeric features are median-imputed; categorical features are imputed and one-hot encoded.
4. A baseline Random Forest is compared with a tuned one.

**Best parameters:** `n_estimators=500`, `criterion='entropy'`, `max_depth=None`, `min_samples_split=2`, `min_samples_leaf=4`, `max_features='log2'`, `class_weight='balanced_subsample'`

## 📈 Results (test set)

| Metric | Baseline | Tuned |
|---|---|---|
| Accuracy | 0.829 | 0.821 |
| ROC-AUC | 0.778 | 0.768 |
| Precision (leavers) | 0.45 | 0.43 |
| Recall (leavers) | 0.32 | 0.37 |
| F1-score (leavers) | 0.38 | 0.40 |

Best cross-validation ROC-AUC: **0.805**

Tuning improved recall from 19 to 22 of the 59 leavers, with slightly lower accuracy and ROC-AUC. The model still misses most leavers, so it should be used as a screening aid and never as an automatic decision-maker. Predicting "stays" for everyone would already give 83.9% accuracy, which is why accuracy alone is not a good measure here.

## 💡 Key Insights

- ⏰ **Overtime:** 30.5% attrition with overtime vs 10.4% without.
- 💼 **Job role:** Sales Representatives (39.8%), Laboratory Technicians (23.9%) and HR (23.1%) are highest.
- 🌱 **Early tenure:** 29.8% attrition at 0–2 years; 35.8% among ages 18–25.
- 💰 **Stock options:** 24.4% attrition with none vs 9.4% at level 1.
- 🔑 **Top model drivers:** stock options, overtime, satisfaction and tenure-related features.

These are associations in the data, not proof of cause.

## ✅ Recommendations

1. Monitor overtime and rebalance workload in high-risk roles.
2. Strengthen onboarding with mentoring and regular feedback.
3. Run regular satisfaction and work-life balance surveys.
4. Review pay and stock option benefits.
5. Build retention plans for Sales Representatives and Laboratory Technicians.
6. Use model flags to support, not replace, human judgement.

## 🛠️ Technology Stack

| Category | Tools |
|---|---|
| 🐍 Programming | Python |
| 📊 Data analysis | pandas, NumPy, SciPy |
| 🎨 Visualization | Matplotlib, Seaborn |
| 🤖 Machine learning | scikit-learn |
| ⚖️ Imbalance handling | imbalanced-learn (SMOTE, SMOTENC) |
| 🔍 Explainability | SHAP |
| 💻 Environment | Jupyter Notebook / Google Colab |

## 🚀 How to Run

1. Clone this repository and open its folder.

```bash
git clone https://github.com/akadrija2005-png/Employee-Attrition-Prediction-Using-Random-Forest-Classifier.git
cd Employee-Attrition-Prediction-Using-Random-Forest-Classifier
```

2. Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly scipy scikit-learn imbalanced-learn shap jupyter
```

3. In the notebook, set the dataset file name in the loading cell:

```python
attrition = pd.read_csv('DATASET_HR_Employee_Attrition.csv')
```

4. Open the notebook and run all cells:

```bash
jupyter notebook DS__ENTHUSIASTS.ipynb
```

## 📁 Repository Structure

| File | Description |
|---|---|
| [DS__ENTHUSIASTS.ipynb](DS__ENTHUSIASTS.ipynb) | Full analysis and modelling |
| [DATASET_HR_Employee_Attrition.csv](DATASET_HR_Employee_Attrition.csv) | Dataset |
| [DS ENTHUSIASTS(SEM 5).pdf](DS%20ENTHUSIASTS%28SEM%205%29.pdf) | Presentation (PDF) |
| [DS ENTHUSIASTS(SEM 5).pptx](DS%20ENTHUSIASTS%28SEM%205%29.pptx) | Presentation (PowerPoint) |
| README.md | Project overview |

## 👥 Team

- 🧑‍💻 Arghyadeep Datta
- 🧑‍💻 Adrija Kundu
- 🧑‍💻 Rahul Chatterjee
- 🧑‍💻 Soumen Modak
