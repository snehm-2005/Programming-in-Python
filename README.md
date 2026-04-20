# Blood Pressure Prediction using Linear Regression

## 📌 Overview

This project aims to predict blood pressure (systolic/diastolic) using a machine learning approach based on **Linear Regression**. The model is trained on a cardiovascular dataset containing patient health and lifestyle information.

---

## 📂 Dataset

* Source: Kaggle - Cardiovascular Disease Dataset
* The dataset includes features such as:

  * Age (converted from days to years)
  * Gender
  * Height
  * Weight
  * Cholesterol level
  * Glucose level
  * Smoking status
  * Alcohol intake
  * Physical activity
* Target variables:

  * `Systolic_BP` (Systolic Blood Pressure)
  * `Diastolic_BP` (Diastolic Blood Pressure)

---

## 🛠️ Data Preprocessing

* Loaded dataset using `pandas` with proper delimiter (`;`)
* Converted age from days to years
* Removed irrelevant column (`id`)
* Cleaned invalid blood pressure values:

  * Ensured systolic > diastolic
  * Filtered unrealistic BP ranges
* Handled outliers in numerical features (age, height, weight)
* Split dataset into training and testing sets
* Standardized feature variables using `StandardScaler`

---

## 🤖 Model

* Algorithm: **Linear Regression**
* Library: `scikit-learn`
* Supports:

  * Single-target prediction (systolic or diastolic)
  * Multi-output prediction (both)

---

## 📊 Evaluation Metrics

* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone <your-repo-link>
```

2. Install dependencies:

```bash
pip install pandas numpy scikit-learn
```

3. Run the script:

```bash
python main.py
```

---

## 📈 Results

* The model provides baseline predictions for blood pressure
* Performance depends on feature selection and data quality
* Linear regression serves as a simple benchmark model

---

## ⚠️ Limitations

* Assumes linear relationships between features and BP
* May not capture complex medical patterns
* Dataset contains noise and requires careful preprocessing

---

## 🔮 Future Improvements

* Use advanced models (Random Forest, XGBoost, Neural Networks)
* Feature engineering for better accuracy
* Hyperparameter tuning
* Use larger and more diverse datasets

---

## 📎 Requirements

* Python 3.x
* pandas
* numpy
* scikit-learn

---

## 👤 Author- Sneh Mansharamani, Enrolment No. - 00214803123
