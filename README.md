

# 📀 DVD Rental Duration Prediction

## 📖 Project Overview

A DVD rental company wants to improve **inventory planning efficiency** by predicting how long a customer is likely to rent a DVD.

Using historical rental data, this project applies regression models to estimate the **number of days a DVD is rented**. The goal is to build a model that achieves a **Mean Squared Error (MSE) ≤ 3** on the test set.

Accurate predictions will allow the company to:

* Optimize inventory allocation.
* Reduce shortages of popular titles.
* Improve customer satisfaction.

---

## 📂 Dataset Information

The dataset is provided in `rental_info.csv` and contains the following features:

| Feature                     | Description                                                                  |
| --------------------------- | ---------------------------------------------------------------------------- |
| `rental_date`               | Date & time when the DVD was rented                                          |
| `return_date`               | Date & time when the DVD was returned                                        |
| `amount`                    | Amount paid by the customer for renting the DVD                              |
| `amount_2`                  | Square of `amount`                                                           |
| `rental_rate`               | Rate at which the DVD is rented                                              |
| `rental_rate_2`             | Square of `rental_rate`                                                      |
| `release_year`              | Year the movie was released                                                  |
| `length`                    | Length of the movie in minutes                                               |
| `length_2`                  | Square of `length`                                                           |
| `replacement_cost`          | Cost to replace the DVD                                                      |
| `special_features`          | Special features included (e.g. trailers, deleted scenes)                    |
| `NC-17`, `PG`, `PG-13`, `R` | Dummy variables representing movie ratings (reference dummy already dropped) |

📌 **Target Variable:**

* `rental_days` → computed as `(return_date – rental_date)` in days.

---

## 🛠️ Methodology

1. **Data Preprocessing**

   * Convert `rental_date` and `return_date` to datetime.
   * Compute `rental_days` (target variable).
   * Handle categorical features (`special_features`, rating dummies).
   * Scale/normalize features where required.

2. **Feature Engineering**

   * Use provided squared features (`amount_2`, `rental_rate_2`, `length_2`) to capture non-linear relationships.
   * Extract time-based features (e.g., rental month, weekday).

3. **Modeling Approaches**

   * **Linear Regression** (baseline).
   * **Regularized Models**: Ridge, Lasso, ElasticNet.
   * **Tree-based Models**: Random Forest, Gradient Boosting, XGBoost.
   * **Evaluation Metric**: Mean Squared Error (MSE).

4. **Model Selection**

   * Compare models on validation and test set.
   * Choose model with **MSE ≤ 3**.

---

## 📊 Expected Outcome

* A predictive model capable of forecasting rental duration with **MSE ≤ 3**.
* Insights into which features (price, length, rating, release year, etc.) most strongly influence rental duration.

---

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/dvd-rental-prediction.git
   cd dvd-rental-prediction
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the Jupyter Notebook:

   ```bash
   jupyter notebook analysis.ipynb
   ```

---

## 📌 Significance of the Study

This project demonstrates how **data-driven predictions** can solve real business problems. By accurately estimating how long DVDs remain in circulation, the company can:

* Forecast demand more effectively.
* Reduce overstocking/understocking.
* Enhance operational planning.

Ultimately, this helps balance **customer satisfaction** with **inventory efficiency**.

---



