# 🌸 Iris Species Classification (End-to-End ML)

This project performs a comprehensive **Exploratory Data Analysis (EDA)** and builds a **Machine Learning model** to classify Iris flower species (Setosa, Versicolor, and Virginica) based on their sepal and petal measurements.

---

## 🚀 Key Features of this Project
* **Data Visualization:** Used `Seaborn` and `Matplotlib` for distribution and relationship analysis (Boxenplots, Violin plots, Scatter plots).
* **Robust Preprocessing:** Followed industry-standard practices by performing **Feature Scaling (StandardScaler)** and **Label Encoding** *after* the Train-Test Split to avoid **Data Leakage**.
* **Predictive Modeling:** Implemented a **Logistic Regression** model for multi-class classification.

---

## 📊 Exploratory Data Analysis (Insights)
During the analysis, I observed:
* **Setosa** is easily separable from the other two species based on petal length and width.
* **Versicolor and Virginica** have some overlap but can be distinguished using scaled features.
* Used `sns.boxenplot` to visualize the distribution and identify potential outliers across species.

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python 
- **Libraries:** - `Pandas` (Data Manipulation)
  - `NumPy` (Numerical Operations)
  - `Seaborn` & `Matplotlib` (Visualization)
  - `Scikit-Learn` (Machine Learning & Preprocessing)

---

## 📈 Project Workflow
1. **Data Loading:** Importing the Iris dataset.
2. **EDA:** Visualizing class balance with Pie charts and Countplots.
3. **Data Splitting:** Using `train_test_split` (80/20 ratio).
4. **Encoding & Scaling:** - Applied `LabelEncoder` to the target variable (`y`).
   - Applied `StandardScaler` to the features (`X`).
5. **Model Training:** Fitting a `Logistic Regression` model.
6. **Evaluation:** Achieving high accuracy on the test set.

---

## 🏁 Results
- **Model Accuracy:** `1.0` (100% on the Iris test set).
- **Key Learning:** The importance of proper scaling and the "Fit on Train, Transform on Test" rule.

---

## 👨‍💻 Author
**[Ujjawal kumar sah]**
*BCA Student | Aspiring Data Analyst*
