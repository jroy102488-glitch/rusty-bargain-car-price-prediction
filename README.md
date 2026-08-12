# 🚗 Rusty Bargain Used-Car Price Prediction

## Machine Learning Regression & Gradient Boosting

### 📌 Project Overview

Rusty Bargain is a used-car sales service developing an application that allows customers to quickly estimate the market value of their vehicles.

The company is interested in three important characteristics of the prediction system:

- **Prediction quality**
- **Prediction speed**
- **Model training time**

The objective of this project is to build and compare multiple machine learning regression models and determine which provides the strongest balance between predictive accuracy and computational efficiency.

---

## 🎯 Business Objective

The goal is to predict the market price of a used vehicle from its technical specifications and historical listing information.

Rather than selecting a model based only on accuracy, the analysis considers three dimensions:

1. RMSE
2. Training time
3. Prediction time

This is important for a production application where models must provide accurate price estimates without unnecessary computational cost.

---

## 🗂️ Dataset

The dataset contains historical used-car listings.

Important vehicle characteristics include:

- Vehicle type
- Registration year
- Gearbox
- Horsepower
- Vehicle model
- Mileage
- Registration month
- Fuel type
- Brand
- Repair status
- Postal code

### Target

`Price` — Vehicle price in euros.

---

## 🧹 Data Preparation

The dataset was inspected and cleaned before modeling.

The preparation process included:

- Examining missing values
- Removing duplicated records
- Handling missing categorical information
- Removing unrealistic vehicle records
- Removing features that do not provide useful information for price prediction
- Preparing categorical variables for machine learning

For conventional scikit-learn models, categorical features were transformed using:

`OneHotEncoder(handle_unknown='ignore')`

inside a `ColumnTransformer`.

LightGBM was allowed to work directly with categorical features.

---

## 🔀 Data Splitting

The cleaned dataset was divided into training and testing subsets.

After One-Hot Encoding, the conventional-model datasets contained approximately:

- **208,102 training observations**
- **69,368 test observations**
- **318 encoded features**

---

## 🛠️ Models Evaluated

Four regression approaches were compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. LightGBM Gradient Boosting

The primary quality metric was:

**RMSE — Root Mean Squared Error**

Lower RMSE indicates better price predictions.

---

## 📏 Linear Regression — Baseline

Linear Regression was used as the baseline model.

### Result

**RMSE ≈ 2807.47**

Training and prediction were extremely fast, but predictive performance was substantially weaker than the nonlinear models.

This establishes an important baseline for evaluating more sophisticated algorithms.

---

## 🌳 Decision Tree

A Decision Tree Regressor was trained with:

`max_depth = 10`

### Result

**RMSE ≈ 1969.12**

The Decision Tree substantially improved prediction quality compared with Linear Regression while maintaining relatively low computational cost.

---

## 🌲 Random Forest

The Random Forest model used:

- `n_estimators = 50`
- `max_depth = 15`
- `random_state = 12345`

### Result

**RMSE ≈ 1674.32**

Random Forest significantly improved predictive quality.

However, this improvement came with a major increase in training time.

The recorded training time was approximately:

**176.5 seconds**

---

## ⚡ LightGBM

LightGBM was used as the gradient-boosting model.

The configuration included:

- `n_estimators = 100`
- `learning_rate = 0.1`
- `max_depth = 10`

Unlike the conventional models, LightGBM was able to work directly with categorical features.

### Result

**RMSE ≈ 1602.64**

LightGBM achieved the lowest prediction error among all tested models.

Its recorded training time was approximately:

**3.9 seconds**

This was dramatically faster than Random Forest while also producing better predictions.

---

## 🏆 Model Comparison

| Model | RMSE | Training Time | Prediction Time |
|---|---:|---:|---:|
| Linear Regression | 2807.47 | ~0.37 s | ~0.002 s |
| Decision Tree | 1969.12 | ~3.29 s | ~0.006 s |
| Random Forest | 1674.32 | ~176.54 s | ~0.197 s |
| **LightGBM** | **1602.64** | **~3.89 s** | ~0.311 s |

*Execution times depend on hardware and runtime environment and are included here as measurements from this experiment.*

---

## 💡 Key Findings

- Linear Regression was extremely fast but produced the weakest predictions.
- Decision Tree substantially reduced RMSE without a major computational penalty.
- Random Forest produced strong predictive performance but required significantly more training time.
- LightGBM achieved the **lowest RMSE**.
- LightGBM trained dramatically faster than Random Forest in this experiment.
- Gradient boosting provided the strongest overall balance between prediction quality and computational efficiency.

---

## 💼 Business Conclusion

For Rusty Bargain, model quality cannot be considered independently from computational performance.

Random Forest produced strong predictions, but its substantially longer training time makes it less attractive when frequent model retraining is required.

**LightGBM provided the strongest overall solution among the tested models.**

It achieved:

- The **best RMSE**
- Fast training
- Fast prediction
- Efficient handling of categorical vehicle information

These characteristics make LightGBM a strong candidate for powering Rusty Bargain's vehicle valuation application.

---

## 🛠️ Technologies & Methods

- Python
- Pandas
- NumPy
- scikit-learn
- LightGBM
- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Gradient Boosting
- One-Hot Encoding
- ColumnTransformer
- RMSE
- Runtime Benchmarking
- Model Comparison

---

## 📁 Repository Contents

- `rusty_bargain_car_price_prediction.ipynb` — Professional English portfolio analysis
- `rusty_bargain_car_price_prediction_original_portuguese.ipynb` — Original Portuguese TripleTen project
- `README.md` — Project documentation
- `.gitignore` — Python Git configuration
- `LICENSE` — MIT License

---

## 👤 Author

**Jean R. Occenac**

Data Science & Machine Learning Portfolio Project
