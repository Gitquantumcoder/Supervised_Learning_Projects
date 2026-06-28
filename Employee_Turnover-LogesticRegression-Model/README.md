# 🧠 Employee Turnover Prediction 

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> ** Supervised Machine Learning Project **  
> Predicting employee attrition using Logistic Regression with L1 and L2 regularization.

---

## 📌 Problem Statement

multinational company, has been facing a sharp rise in employee resignations — leading to increased recruitment costs, project delays, and loss of skilled talent.

The HR department needs an **intelligent ML system** that can predict whether an employee is likely to leave the company, based on factors like job satisfaction, salary, work-life balance, training hours, and more.

---

## 🎯 Objectives

1. Build a **Baseline Logistic Regression** model
2. Improve it using **L1 Regularization (Lasso)** and **L2 Regularization (Ridge)**
3. **Compare** all three models and recommend the best one

---

## 📊 Dataset Description

The dataset contains **900 rows** and **15 features** representing various employee metrics in a corporate environment.

| Feature | Description |
|---|---|
| `Job_Satisfaction` | Level of satisfaction with the job |
| `Performance_Rating` | Employee performance score |
| `Years_At_Company` | Number of years worked at the company |
| `Work_Life_Balance` | Balance between work and personal life |
| `Distance_From_Home` | Distance of home from workplace |
| `Monthly_Income` | Monthly salary |
| `Education_Level` | Education qualification level |
| `Age` | Age of the employee |
| `Num_Companies_Worked` | Number of previous companies worked at |
| `Employee_Role` | Encoded job role |
| `Annual_Bonus` | Annual bonus received |
| `Training_Hours` | Training hours attended |
| `Department` | Encoded department |
| `Annual_Bonus_Squared` | Engineered feature — bonus² |
| `Annual_Bonus_Training_Hours_Interaction` | Interaction term: bonus × training hours |
| **`Employee_Turnover`** *(Target)* | **1 = Left, 0 = Stayed** |

---

## 🔬 Methodology

### 1. Data Loading & Preprocessing
- Loaded dataset using `pandas`
- Separated features (`X`) from target (`y`)
- Split data into **80% train / 20% test** using `train_test_split`

### 2. Models Built

| Model | Configuration |
|---|---|
| **Baseline Logistic Regression** | Default settings, `max_iter=200` |
| **Lasso (L1)** | `penalty='l1'`, `solver='liblinear'`, `C=0.5` |
| **Ridge (L2)** | `penalty='l2'`, `C=1`, `max_iter=200` |

### 3. Evaluation Metrics
- **Accuracy Score**
- **Classification Report** (Precision, Recall, F1-Score)

---

## ⚙️ Setup & Usage

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/employee-turnover-prediction.git
cd employee-turnover-prediction
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook employee_turnover_project.ipynb
```

> Make sure `employee_turnover.csv` is in the same directory as the notebook.

---

## 📈 Results & Recommendation

Three models were evaluated on the test set:

| Model | Key Strength |
|---|---|
| Baseline LR | Good general performance, no regularization |
| Lasso (L1) | Feature selection — drives irrelevant weights to zero |
| Ridge (L2) | Better generalization — shrinks all weights smoothly |

> **Recommendation:** Ridge (L2) is generally preferred when all features are expected to contribute to the prediction, while Lasso (L1) is better when feature selection is desired. Compare the F1-scores in the notebook output to confirm which performs best on this specific dataset.

---

## 🛠️ Tech Stack

- **Python 3.8+**
- **pandas** — data manipulation
- **scikit-learn** — model building & evaluation
- **Jupyter Notebook** — interactive development

---

## 👤 Author

**Afzal**  
BTech — Computer Science  
*Supervised ML Project*

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
