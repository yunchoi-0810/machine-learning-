#  Machine Learning Regression Projects Portfolio

## 📘 Overview
This repository contains a collection of **machine learning regression projects** developed for hands-on learning.  
Each project focuses on a unique dataset and modeling approach — from **simple linear regression** to **stochastic gradient descent (SGD)** and **polynomial regression**.

The goal is to understand how feature scaling, data preprocessing, and evaluation metrics influence model performance.

---

## Projects Included

###  1. Wine Quality Prediction (Linear Regression)
**Goal:** Predict the alcohol content of wines based on chemical composition.  
**Dataset:** [UCI Wine Quality Dataset](https://archive.ics.uci.edu/ml/datasets/wine+quality)

**Highlights:**
- Selected features: `residual sugar`, `density`, `citric acid`
- Applied `StandardScaler` for normalization
- Evaluated with MAE, MSE, RMSE, and R²

**Results:**
| Metric | Score |
|--------|--------|
| MAE | 0.673 |
| MSE | 0.720 |
| RMSE | 0.849 |
| R² | 0.503 |

✅ **Insight:**  
Approximately 50% of the variance in alcohol level can be explained by these chemical variables.  
A good baseline demonstrating correlation and scaling effects.

---

### 🍇 2. Polynomial Regression with Stochastic Gradient Descent (SGD)
**Goal:** Improve model accuracy by introducing polynomial terms and iterative learning using SGD.  
**Techniques Used:**
- `PolynomialFeatures(degree=2)`
- `StandardScaler`
- `SGDRegressor` with `warm_start=True` and early stopping

**Results:**
| Metric | Value |
|--------|--------|
| Best Epoch | 40 |
| Minimum Validation MSE | 0.7191 |

✅ **Insight:**  
Polynomial features improved flexibility and reduced validation error slightly compared to the simple linear model.

---

### ⚡ 3. Power Usage Prediction (DACON Energy Dataset)
**Goal:** Predict hourly electricity consumption for 60 buildings using weather and operational data.  
**Dataset:** [DACON Energy Consumption Prediction](https://dacon.io/competitions/official/235736/data)

**Process:**
- Used `LinearRegression`
- Scaled 7 meteorological and operational features using `StandardScaler`
- Evaluated with MAE, MSE, RMSE, and R²

**Results:**
| Metric | Score |
|--------|--------|
| MAE | 1300.12 |
| MSE | 4,068,222.07 |
| RMSE | 2016.98 |
| R² | 0.063 |

⚠️ **Interpretation:**  
The baseline model explains only 6% of the variance — indicating strong nonlinear relationships in the data.  
This establishes a benchmark for future feature engineering and advanced models.

---

### 🌫️ 4. Air Pollution Prediction (PM2.5 Regression)
**Goal:** Predict PM2.5 concentration levels using meteorological and air quality data from Seoul.  
**Methods:**
- Feature selection via correlation analysis and VIF (Variance Inflation Factor)
- Mixed scaling: `StandardScaler` for normal features, `RobustScaler` for skewed data
- Linear regression modeling with metric-based evaluation

**Results Example:**
- Moderate R² (0.4–0.5)
- Improved numerical stability with mixed scaling

✅ **Insight:**  
Different scaling strategies for variables with distinct distributions improved consistency and accuracy.

---

## ⚙️ Common Workflow
1. **Data Loading** – Import and inspect dataset  
2. **Preprocessing** – Clean, select relevant features  
3. **Feature Scaling** – Apply Standard, MinMax, or Robust scaling  
4. **Modeling** – LinearRegression, SGDRegressor, Polynomial Regression  
5. **Evaluation** – MAE, MSE, RMSE, R²  
6. **Visualization** – Compare predicted vs actual values

---

##  Tools & Libraries
| Category | Libraries |
|-----------|------------|
| Language | Python 3.x |
| Data Handling | pandas, numpy |
| Machine Learning | scikit-learn |
| Visualization | matplotlib |
| Environment | Jupyter Notebook |

---

##  Key Takeaways
- **Scaling matters:** Choosing the right scaler can change model accuracy significantly.  
- **Iterative learning helps:** SGDRegressor improves stability through repeated updates.  
- **Evaluation reveals insight:** High R² ≠ good model — interpret in context.  
- **Visualization builds understanding:** Graphs clarify prediction quality.

---

## Future Work
- Apply non-linear models (Random Forest, Gradient Boosting, XGBoost)  
- Feature engineering (time-based and lag variables)  
- Deploy top-performing model with Flask or Streamlit dashboards

---

## 👨 Author
**Yun Choi (최윤)**  
📍 Melbourne, Australia  
🎓 Diploma of Information Technology – RMIT University  
💡 Interests: Artificial Intelligence, Computer Vision, Data Analytics, and Autonomous Systems
