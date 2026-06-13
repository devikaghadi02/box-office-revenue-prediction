# 🎬 Box Office Revenue Prediction Using Linear Regression

## 📌 Project Overview

A machine learning project to predict movie box office revenue before release using regression models. The project compares **Linear Regression** and **XGBoost** to identify the most accurate approach, while also analyzing which features have the greatest influence on domestic revenue.

---

## 🎯 Objectives

1. Build a predictive model to estimate movie box office revenue before release.
2. Analyze feature importance to understand which factors most affect revenue.
3. Compare model performance between Linear Regression and XGBoost.

---

## 📂 Dataset Features

| Feature | Description |
|---|---|
| `title` | Movie title |
| `distributor` | Movie distributor |
| `budget` | Production budget |
| `opening_theaters` | Number of theaters on opening weekend |
| `MPAA` | Movie rating |
| `genres` | Movie genres |
| `release_days` | Number of release days |
| `domestic_revenue` | 🎯 Target variable (box office revenue) |

---

## 🛠️ Technologies Used

| Library | Purpose |
|---|---|
| `Python` | Core programming language |
| `Pandas` | Data manipulation and analysis |
| `NumPy` | Numerical computations |
| `Matplotlib` | Data visualization |
| `Seaborn` | Statistical data visualization |
| `Scikit-learn` | Machine learning (Linear Regression, preprocessing) |
| `XGBoost` | Gradient boosting regression model |

---

## ⚙️ Project Workflow

```
Data Loading → Cleaning → EDA → Feature Engineering → Modeling → Evaluation → Prediction
```

### 1. 📥 Data Collection & Loading
Import the dataset and inspect its structure, data types, and initial statistics.

### 2. 🧹 Data Cleaning & Preprocessing
- Handle missing values
- Remove unnecessary columns
- Convert data types and encode categorical features

### 3. 📊 Exploratory Data Analysis (EDA)
- Visualize distributions of key features
- Identify trends, outliers, and correlations

### 4. 🔧 Feature Engineering
- Prepare numerical and categorical features for modeling
- Apply encoding and scaling where needed

### 5. 🤖 Model Training
- **Linear Regression** — baseline interpretable model
- **XGBoost** — gradient boosting for improved accuracy

### 6. 📈 Model Evaluation
Evaluate and compare both models using standard regression metrics.

### 7. 💰 Revenue Prediction
Use the trained model to predict domestic box office revenue for new movies.

---

## 📊 Evaluation Metrics

| Metric | Description |
|---|---|
| **MAE** | Mean Absolute Error — average magnitude of prediction errors |
| **MSE** | Mean Squared Error — penalizes larger errors more heavily |
| **R² Score** | Proportion of variance in revenue explained by the model |

---

## 🚀 Results

Both **Linear Regression** and **XGBoost** models were trained and compared. The evaluation metrics helped determine which model provides more accurate box office revenue predictions.

> 📌 XGBoost generally captures non-linear relationships better, while Linear Regression offers greater interpretability for understanding feature impact.

---



## 🏃 Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/box-office-revenue-prediction.git
cd box-office-revenue-prediction

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook notebooks/box_office_prediction.ipynb
```

