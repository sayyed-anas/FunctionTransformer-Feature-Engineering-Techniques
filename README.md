# FunctionTransformer Feature Engineering Techniques

This repository demonstrates how to use **FunctionTransformer from Scikit-learn** to apply mathematical transformations to features for improving machine learning model performance.

---

## It includes practical implementations of the following transformations:

1. Log Transformer
2. Reciprocal Transformer
3. Square Transformer
4. Square Root Transformer

## Why Feature Transformation?

---

### Feature transformation helps:

1. Normalize skewed data
2. Reduce variance
3. Improve model accuracy
4. Handle outliers
5. Meet ML algorithm assumptions

## Transformations Covered

---

### 1️. Log Transformer

Used when data is Right skewed.

Formula:
**X' = log(X)**

✔ Compresses large values
✔ Makes distribution more normal

---

### 2️. Reciprocal Transformer

Useful for reducing effect of large values.

Formula:
**X' = 1 / X**

✔ Reduces influence of outliers
✔ Converts decreasing relationships to linear

---

### 3️. Square Transformer

Enhances differences between values.

Formula:
**X' = X²**

✔ Emphasizes large differences
✔ Useful for polynomial relationships

---

### 4️. Square Root Transformer

Reduces skewness moderately.

Formula:
**X' = √X**

✔ Stabilizes variance
✔ Good for moderately skewed data

---

### Project Structure

FunctionTransformer/
│
├── Function Transformer.ipynb
├── tested.csv
├── README.md

---

### Use Cases

1. Data preprocessing pipelines
2. Feature engineering experiments
3. Model performance comparison
4. ML interview preparation
5. Learning Scikit-learn transformations

---

### Requirements
Python
NumPy
Scikit-learn
Pandas

---

### Install dependencies:

pip install numpy pandas scikit-learn

---

### Conclusion

FunctionTransformer allows custom mathematical transformations in ML pipelines. Choosing the right transformation improves data quality, model performance, and interpretability.

---

### Tip: This repo is perfect for beginners learning feature engineering concepts practically.