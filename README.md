# 🧠 Pen-Digits Classification Project  

## 📌 Overview
This project focuses on classifying handwritten digits using the **Pen-Digits Dataset**.  
We apply **data preprocessing**, **exploratory data analysis (EDA)**, **feature selection**, **dimensionality reduction using PCA**, and evaluate multiple **machine learning models** such as **Decision Tree**, **Bagging**, **Random Forest**, **Gradient Boosting**, and **XGBoost**.

---

## 📂 Dataset
- **Source**: Pen-Digits dataset
- **Rows**: ~7494 samples
- **Columns**: 15 pixel features + 1 `target` column
- **Target**: Digit labels (0 → 9)

---

## 🔄 Data Preprocessing
- Verified **no missing values** ✅
- Dropped **highly correlated pixels** (e.g., `pixel2`, `pixel8`, `pixel13`).
- Scaled pixel values where needed.
- Split data into **train** and **test** sets.

---

## 📊 Exploratory Data Analysis (EDA)
- Generated **scatterplot matrix** to visualize relationships between features.
- Created a **heatmap** to identify correlations and removed redundant attributes.
- Observed that some pixels are strongly correlated and do not add significant information.

---

## 🌳 Decision Tree Classifier
- **Criterion** comparison:

| Criterion   | Accuracy |
|------------|----------|
| Gini       | 0.8927   |
| Entropy    | **0.9097** ✅ |
| Log Loss   | 0.9097   |

- **Best Decision Tree Accuracy**: **~90.97%**

---

## 👜 Bagging Approaches

### Bagging with Decision Tree
- **Accuracy**: **88%**
- Performance improved slightly but not better than optimized single Decision Tree.

### Bagging with SVM
- **Accuracy**: **95.48%** ✅
- Using **SVM** as base estimator gives a significant improvement.

---

## 🌲 Random Forest Classifier
- Tuned **n_estimators** within [10, 200]:
  
| n_estimators | Accuracy |
|-------------|----------|
| 10          | 93.62%   |
| 50          | 94.83%   |
| 100         | 95.05%   |
| 150         | **95.23%** ✅ |
| 200         | 95.17%   |

- **Best Accuracy**: **95.23%** with **150 trees**.

---

## 🚀 Boosting Approaches

### Gradient Boosting Classifier
- **Best number of estimators** = **200**  
- **Tuned learning rate** = **0.3**

**Final Gradient Boosting Accuracy** = **95.05%**

---

### XGBoost Classifier
- Tuned with same hyperparameters as Gradient Boosting.
- **Accuracy**: **~95.05%**
- Comparable performance but slightly faster than Gradient Boosting.

---

## 🧩 Dimensionality Reduction & Feature Selection

- Applied **Principal Component Analysis (PCA)** to reduce dimensionality while maintaining ~95% variance.
- Retained **key features** based on PCA loadings + feature importance from Random Forest.
- After PCA + Feature Selection:
  - Training time improved.
  - Model interpretability enhanced.
  - Accuracy remained **almost identical**.

---

## 🤖 Model Performance Summary

| Model                | Accuracy | Precision | Recall | F1-score |
|----------------------|---------|-----------|--------|----------|
| Decision Tree        | 90.97%  | 0.91      | 0.91   | 0.91     |
| Bagging (Decision Tree) | 88.00% | 0.89      | 0.88   | 0.88     |
| Bagging (SVM)        | **95.48%** ✅ | 0.95      | 0.95   | 0.95     |
| Random Forest        | **95.23%** ✅ | 0.95      | 0.95   | 0.95     |
| Gradient Boosting    | 95.05%  | 0.95      | 0.95   | 0.95     |
| XGBoost              | 95.05%  | 0.95      | 0.95   | 0.95     |

---

## 📈 Bagging vs Boosting (Comment)
- **Bagging**:  
  - Reduces variance by combining multiple weak learners.  
  - Works better when the base model **overfits** (e.g., Decision Trees).  
  - Example: **Bagging with SVM** gave **95.48%** accuracy.
- **Boosting**:  
  - Focuses on reducing **bias** by sequentially improving weak learners.  
  - Works better when base learners are underperforming.  
  - **Gradient Boosting** and **XGBoost** both reached **95.05%** accuracy with optimized parameters.

**Conclusion:**  
> For this dataset, **Bagging with SVM** and **Random Forest** provided the **best performance**, while Boosting achieved comparable results.

---

## ⚡ How to Run the Project
```bash
# Clone the repository
git clone https://github.com/alaa-abdelstar/PenDigits-Classification.git

# Navigate to the project folder
cd PenDigits-Classification

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
