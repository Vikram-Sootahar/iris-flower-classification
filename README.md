# Iris Flower Classification — CodeAlpha Internship

A machine learning project that classifies Iris flowers into three species using five different classification algorithms, with full visual analysis and model comparison.

---

## Project Overview

The Iris dataset is one of the most well-known datasets in machine learning. This project builds and compares multiple classification models to predict the species of an Iris flower based on its physical measurements — and identifies the best-performing model automatically.

---

## Flower Species

| Species | Description |
|---|---|
| Setosa | Small petals, easily separable |
| Versicolor | Medium-sized, moderate overlap |
| Virginica | Largest petals, complex patterns |

---

## Dataset Information

- **Source:** Scikit-learn built-in Iris dataset
- **Total Samples:** 150 flowers
- **Features:** 4 (sepal length, sepal width, petal length, petal width)
- **Classes:** 3 (Setosa, Versicolor, Virginica)
- **Missing Values:** None

---

## Technologies Used

| Tool | Purpose |
|---|---|
| Python 3.x | Core programming language |
| Pandas | Data loading and manipulation |
| Matplotlib | Data visualisation |
| Seaborn | Advanced plotting |
| Scikit-learn | Machine learning models |

---

## Models Compared

| Model | Type |
|---|---|
| Decision Tree | Rule-based splitting |
| Logistic Regression | Linear classification |
| K-Nearest Neighbors | Distance-based |
| Support Vector Machine | Margin-based classifier |
| Random Forest | Ensemble of decision trees |

---

## Visualisations Generated

| File | Description |
|---|---|
| `species_count.png` | Bar chart of flower distribution |
| `pairplot.png` | Feature relationships across species |
| `accuracy_comparison.png` | Side-by-side model accuracy chart |
| `confusion_matrix.png` | Best model prediction breakdown |

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/Vikram-Sootahar/iris-flower-classification.git
cd iris-flower-classification
```

**2. Install required libraries**
```bash
pip install pandas matplotlib seaborn scikit-learn
```

**3. Launch Jupyter Notebook**
```bash
jupyter notebook
```

**4. Open and run** `iris_classification.ipynb`

---

## Author

**Vikram Sootahar**
CodeAlpha Data Science Intern

[![GitHub](https://img.shields.io/badge/GitHub-Vikram--Sootahar-black?logo=github)](https://github.com/Vikram-Sootahar)