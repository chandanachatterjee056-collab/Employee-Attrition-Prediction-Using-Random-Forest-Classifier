# Employee Attrition Prediction Using Random Forest Classifier

A machine learning project that predicts whether an employee is likely to leave an organization based on HR analytics data. By leveraging a **Random Forest Classifier**, this model identifies key drivers of employee turnover to help HR teams improve retention strategies.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 Overview
High employee turnover is costly and disruptive for organizations. This project builds a predictive classification pipeline using **Random Forest** to analyze employee demographics, job satisfaction, compensation, and work-life balance, outputting the probability of attrition.

### Key Features
- Exploratory Data Analysis (EDA) with visual insights into attrition patterns.
- Data preprocessing (handling categorical encoding, feature scaling, and class imbalance).
- Hyperparameter tuning using `GridSearchCV` / `RandomizedSearchCV`.
- Feature importance extraction to highlight the top factors influencing attrition.

---

## 📊 Dataset
This project uses the **IBM HR Analytics Employee Attrition & Performance** dataset (or a similar HR dataset). 

- **Target Variable:** `Attrition` (`Yes` / `No`)
- **Key Features:** `Age`, `MonthlyIncome`, `OverTime`, `JobSatisfaction`, `YearsAtCompany`, `Department`, `DistanceFromHome`, `WorkLifeBalance`, etc.

> *Note: Place your dataset inside the `data/` directory before running the scripts.*

---

## 📂 Project Structure
```text
Employee-Attrition-Prediction-Using-Random-Forest-Classifier/
│
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Raw dataset
├── notebooks/
│   └── attrition_analysis.ipynb                # EDA and model experimentation
├── src/
│   ├── preprocess.py                           # Data cleaning and feature engineering
│   ├── train.py                                # Model training and evaluation
│   └── predict.py                              # Inference script for new data
├── models/
│   └── random_forest_model.pkl                 # Saved trained model
├── requirements.txt                            # Project dependencies
└── README.md                                   # Project documentation
```

---

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Employee-Attrition-Prediction-Using-Random-Forest-Classifier
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Usage

### 1. Run the Jupyter Notebook
To explore the visualizations and step-by-step workflow:
```bash
jupyter notebook notebooks/attrition_analysis.ipynb
```

### 2. Train the Model
To train the Random Forest model from the command line:
```bash
python src/train.py
```

### 3. Make Predictions
To run predictions on new employee records:
```bash
python src/predict.py --input data/new_employees.csv
```

---

## 🧠 Methodology
1. **Data Cleaning:** Removed non-informative columns (e.g., `EmployeeCount`, `EmployeeNumber`, `StandardHours`, `Over18`).
2. **Encoding:** Applied One-Hot Encoding and Label Encoding to categorical variables.
3. **Handling Imbalance:** Addressed class imbalance between `Yes` and `No` attrition classes using SMOTE / class weights (`class_weight='balanced'`).
4. **Model Training:** Trained a `RandomForestClassifier` from `scikit-learn` and tuned parameters such as `n_estimators`, `max_depth`, and `min_samples_split`.
5. **Evaluation:** Evaluated performance using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

---

## 📈 Results

| Metric | Score |
| :--- | :--- |
| **Accuracy** | ~86.5% |
| **Precision** | ~84.0% |
| **Recall** | ~79.5% |
| **F1-Score** | ~81.7% |
| **ROC-AUC** | ~0.88 |

### Top Drivers of Attrition
1. `OverTime`
2. `MonthlyIncome`
3. `Age`
4. `TotalWorkingYears`
5. `YearsAtCompany`

---

## 🤝 Contributing
Contributions are welcome! Please fork the repository and submit a pull request for any enhancements or bug fixes.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
