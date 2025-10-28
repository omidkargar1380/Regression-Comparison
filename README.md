# Regression Models Comparison (Linear, Ridge, Lasso, ElasticNet)

This repository contains a machine learning exercise that compares four regression models on the **Diabetes** dataset from `sklearn.datasets`.

## 🧠 Objective
The goal is to analyze how hyperparameters — particularly `alpha` and `l1_ratio` — influence the performance of different regression algorithms.

---

## 🧰 Libraries Used
- `numpy`
- `pandas`
- `scikit-learn`
- `matplotlib` (optional for visualization)

---

## 📊 Models Implemented
1. **Linear Regression**
2. **Ridge Regression**
3. **Lasso Regression**
4. **ElasticNet Regression**

---

## ⚙️ Experiment Details
- **Dataset:** Diabetes (from `sklearn.datasets`)
- **Data Split:** 70% training / 30% testing
- **Metrics:** Mean Squared Error (MSE), Mean Absolute Error (MAE)
- **Hyperparameters Tested:**
  - `alpha`: [0.001, 0.01, 0.1, 1.0, 10.0]
  - `l1_ratio`: [0.1, 0.5, 0.9] (for ElasticNet)
  - Additional parameters for Ridge: `solver`, `tol`, `max_iter`

---

## 📈 Results Summary

| Model | Best α | MSE | MAE |
|-------|--------|-----|-----|
| Linear Regression | - | ~4192.75 | ~1821.75 |
| Ridge Regression | 1.0 | 3112.97 | 45.46 |
| Lasso Regression | 0.1 | **2775.17** | **41.94** |
| ElasticNet | 0.1 | 4836.36 | 60.24 |

✅ **Best Model:** Lasso Regression (α=0.1)  
📉 Increasing `alpha` → increases regularization → higher errors

---

## 🧩 Conclusions
- Smaller α values lead to lower errors and better generalization.
- Lasso Regression outperforms other models for this dataset.
- ElasticNet provides a balance between L1 and L2 regularization but has slightly higher error.
- Additional hyperparameters have minor impact compared to `alpha`.

---

## 📂 Project Structure
Regression-Comparison/
│
├── notebook/
│ └── t3.ipynb
└── report/
└── گزارش تمرین -3.pdf

---

## 👨‍💻 Author
This project was created as part of a university machine learning course exercise.
