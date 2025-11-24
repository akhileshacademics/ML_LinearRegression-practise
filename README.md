# ML_LinearRegression-practise
# Linear Regression on Advertising Dataset

This repository contains my learning and implementation of **Linear Regression** using the `advertising.csv` dataset.
I explored how advertising budgets across different media (TV, Radio, Newspaper) affect product sales, and built a regression model to predict sales based on these factors.

---

## 📌 What I Learned

### ✔ Linear Regression Formula

The prediction equation for multiple linear regression:

```
y = b0 + b1*x1 + b2*x2 + ... + bn*xn
```

Where:

* **y** = predicted output (Sales)
* **b0** = intercept
* **b1, b2, ..., bn** = coefficients
* **x1, x2, ..., xn** = input features

---

## 📊 Model Performance Metrics

I learned and implemented the following regression evaluation metrics:

| Metric   | Meaning                 |
| -------- | ----------------------- |
| **MAE**  | Mean Absolute Error     |
| **MSE**  | Mean Squared Error      |
| **RMSE** | Root Mean Squared Error |

These metrics measure how far predictions are from true values.
Example: **Lower RMSE / MAE means a better model.**

---

## 📈 Visualizations

Using **Seaborn**, I created plots such as:

* Scatter plots comparing features vs sales
* Best-fit regression line using `sns.regplot()`

These visuals help understand the relationship between advertising spend and resulting sales.

---

## 🧠 Key Takeaways

* Linear regression is used to model relationships between continuous variables.
* Error metrics evaluate prediction quality.
* Graphs help visualize patterns and interpret the model.
* Regression does **not** use accuracy scoring (unlike classification).

---

## 🛠 Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Seaborn & Matplotlib

---

## 🚀 Next Steps

* Add cross-validation
* Compare with Ridge & Lasso Regression
* Try Polynomial Regression
* Explore feature selection

---

## 📂 Dataset

`advertising.csv`

---

If helpful, ⭐ the repo and feel free to contribute!
