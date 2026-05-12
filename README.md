# Stochastic Gradient Descent (SGD) Regressor From Scratch

Implemented a custom **Stochastic Gradient Descent (SGD) Linear Regressor** from scratch using NumPy and compared its performance with sklearn's `LinearRegression` and `SGDRegressor`.

This project was built to deeply understand:
- Gradient Descent
- Stochastic Optimization
- Linear Regression Mathematics
- Cost Function Minimization
- Model Training Internals

---

# Project Overview

The model learns the parameters of linear regression iteratively using **Stochastic Gradient Descent (SGD)** instead of the closed-form normal equation.

The implementation includes:
- Random sampling for SGD updates
- Gradient computation from scratch
- Weight & bias updates
- Cost tracking across epochs
- Feature scaling
- R² score evaluation
- Comparison with sklearn implementations
- Cost vs Epoch visualization

---

# Mathematical Objective

The model minimizes the Mean Squared Error Cost Function:

\[
J(w,b)=\frac{1}{2m}\sum_{i=1}^{m}(y_i-(w^Tx_i+b))^2
\]

using stochastic gradient updates.

---

# Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- scikit-learn

---

# Dataset

Dataset used:
- Student Performance Dataset

Target Variable:
- `Performance Index`

Features Used:
- Previous Scores
- Sleep Hours
- Sample Question Papers Practiced

Dropped Features:
- Extracurricular Activities
- Hours Studied

---
