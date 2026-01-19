# 🌸 Iris Flower Classification Using Machine Learning

---

## 📘 Introduction

**Classification** is one of the fundamental tasks in **supervised Machine Learning**.
It consists of assigning a class label to an observation based on measurable characteristics.

In this project, we use the famous **Iris dataset** to build a classification model capable of identifying the **species of a flower** based on its **morphological measurements**.

This project follows the **standard Machine Learning workflow**:

* 🔍 Data Exploration (EDA)
* 🧹 Data Preparation
* 🤖 Model Training
* 📊 Performance Evaluation

---

## 🎯 Project Objectives

The main goals of this project are:

* ✅ Understand the principles of **supervised classification**
* ✅ Manipulate a real-world dataset using **Scikit-learn**
* ✅ Build a Machine Learning model to predict **Iris flower species**
* ✅ Evaluate the model using **appropriate performance metrics**

---

## 🌼 Dataset: Iris

The **Iris dataset** contains **150 observations** representing **3 species of Iris flowers**:

* 🌺 **Iris Setosa**
* 🌸 **Iris Versicolor**
* 🌷 **Iris Virginica**

---

### 🔢 Features (Explanatory Variables)

Each flower is described by **4 numerical features**:

| Feature             | Description         |
| ------------------- | ------------------- |
| `sepal length (cm)` | Length of the sepal |
| `sepal width (cm)`  | Width of the sepal  |
| `petal length (cm)` | Length of the petal |
| `petal width (cm)`  | Width of the petal  |

---

### 🎯 Target Variable

The target variable represents the **species** of the flower:

| Label | Species    |
| ----- | ---------- |
| `0`   | Setosa     |
| `1`   | Versicolor |
| `2`   | Virginica  |

---

## 🗂️ Project Structure

```
📁 Project Folder
│
├── 📓 Untitled3.ipynb   # Main notebook (analysis + model)
└── 📄 Untitled3.pdf    # Exported PDF report
```

---

## ⚙️ Requirements

To run this project, you need the following Python libraries:

* `numpy`
* `pandas`
* `scikit-learn`
* `matplotlib`

### 📦 Installation

```bash
pip install numpy pandas scikit-learn matplotlib
```

---

## 🧪 Methodology

### 1️⃣ Exploratory Data Analysis (EDA)

* Checking for **missing values**
* Statistical summary of the dataset
* Visual exploration using:

  * Histograms
  * Correlation matrix

---

### 2️⃣ Data Preprocessing

* Feature scaling using **StandardScaler**
* Improves distance-based model performance

---

### 3️⃣ Modeling

* Implementation of **K-Nearest Neighbors (KNN)** algorithm
* A simple yet powerful classification model

---

### 4️⃣ Evaluation

The model is evaluated using:

* ✔️ **Accuracy Score**
* 📄 **Classification Report**
* 🧮 **Confusion Matrix**

---

## 📊 Results

The model shows **high classification performance**, especially for the **Setosa** class, which is **linearly separable** from the other species.

Overall, the KNN model successfully distinguishes between the three Iris species with strong predictive accuracy.

---

## 🏁 Conclusion

This project provides a **clear and complete implementation** of a Machine Learning classification pipeline.

It highlights:

* The importance of **data exploration**
* The role of **feature scaling**
* The effectiveness of **KNN** for well-structured datasets

➡️ A perfect introductory project for anyone learning **Machine Learning classification**.


