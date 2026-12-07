# 🌸 AI-Lab-Iris-Classification
 
### KNN vs Decision Tree on the Iris Dataset
 
A complete machine learning pipeline that classifies Iris flowers into three species (**Setosa, Versicolor, Virginica**) and compares two classifiers: **K-Nearest Neighbours (KNN)** and **Decision Tree**.
 
> AI Lab Assignment · Department of CSE, Metropolitan University, Sylhet
 
---
 
## 📌 Overview
 
| Item | Details |
|---|---|
| **Dataset** | Iris (scikit-learn built-in `load_iris()`): 150 samples, 4 features, 3 classes (50 each) |
| **Features** | Sepal Length, Sepal Width, Petal Length, Petal Width (cm) |
| **Models** | KNN (K = 3, scaled data) and Decision Tree (max_depth = 3) |
| **Split** | 80% train (120) / 20% test (30), stratified, `random_state = 42` |
| **Tools** | Python, pandas, NumPy, matplotlib, seaborn, scikit-learn |
 
---
 
## 🔄 Pipeline
 
```
Load → Explore (EDA) → Clean → Select Features → Train → Evaluate → Predict → Experiments → Reliability Checks
```
 
1. **Load:** Iris dataset loaded into a pandas DataFrame
2. **Explore:** Summary statistics, class balance, histograms, scatter plot, pair plot, correlation heatmap
3. **Clean:** Missing values and duplicates checked, labels encoded (0 / 1 / 2)
4. **Feature selection:** All 4 features used for the main models
5. **Train:** KNN on standardized data, Decision Tree on raw data
6. **Evaluate:** Accuracy, precision, recall, F1, confusion matrix, 5-fold cross-validation
7. **Predict:** Species prediction for new, unseen flowers
8. **Experiments:** Effect of K, KNN vs Tree, 2 features vs 4 features
9. **Reliability:** Overfitting/underfitting check and GridSearchCV tuning
 
---
 
## 📊 Results
 
| Measure | KNN (K = 3) | Decision Tree (depth = 3) |
|---|---|---|
| Train accuracy | 95.83% | 98.33% |
| **Test accuracy** | 93.33% | **96.67%** |
| Mistakes (of 30) | 2 | **1** |
| F1-score (macro) | 93.27% | **96.66%** |
| 5-fold CV accuracy | 94.67% | **96.00%** |
| Needs scaling | Yes | No |
| Interpretable | No | Yes (if–else rules) |
 
🏆 **Best model: Decision Tree (max_depth = 3)**, with 96.67% test accuracy.
 
### Feature comparison (5-fold CV)
 
| Feature set | KNN | Decision Tree |
|---|---|---|
| All 4 features | 94.67% | 96.00% |
| Petal only (2) | 96.00% | 96.00% |
| Sepal only (2) | 69.33% | 76.67% |
 
---
 
## 💡 Key Findings
 
- **Setosa** is always classified correctly. The only confusion is between **Versicolor and Virginica**.
- **Petal length and petal width** are the most important features. Using only these two gives 96% accuracy.
- **Scaling** is required for KNN (distance-based) but not for the Decision Tree.
- Both models **generalize well**: the train–test accuracy gap is small, so there is no overfitting.
- **GridSearchCV** confirmed K = 3 and max_depth = 3 as the best settings.
 
---
 
## 🚀 How to Run
 
**Option 1: Google Colab**
Open the `.ipynb` file in this repository and click **Open in Colab**, or upload it to [Google Colab](https://colab.research.google.com/) and run all cells.
 
**Option 2: Locally**
 
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```
 
No dataset download is needed. Iris is built into scikit-learn.
 
---
 
## 👤 Author
 
**Syed Tahmed Ahmed**
Department of CSE,
Metropolitan University, Sylhet
 
**Course instructor:** Raisa Fairooz, 
Lecturer
Department of CSE, Metropolitan University
 
