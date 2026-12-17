# 🌸 Iris Species Classification Using K-Nearest Neighbors (KNN)

## 📌 Project Overview

This project demonstrates the classification of **Iris flower species** using the **K-Nearest Neighbors (KNN)** machine learning algorithm. The model predicts the species of an Iris flower based on four features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The complete project was implemented and executed using **Google Colab**.

---

## 📊 Dataset

The **Iris dataset** is a well-known dataset commonly used for machine learning classification problems.

It contains **150 samples** belonging to three Iris species:

* `Iris-setosa`
* `Iris-versicolor`
* `Iris-virginica`

### Features

| Feature        | Description                 |
| -------------- | --------------------------- |
| `sepal_length` | Sepal length in centimeters |
| `sepal_width`  | Sepal width in centimeters  |
| `petal_length` | Petal length in centimeters |
| `petal_width`  | Petal width in centimeters  |

The dataset was loaded directly from the **UCI Machine Learning Repository**.

---

## 🔍 Data Exploration

Before training the model, the dataset was explored to understand its structure, feature distributions, and relationships between different features.

The following operations were performed:

### View the first few records

```python
iris_data.head()
```

### Generate descriptive statistics

```python
iris_data.describe()
```

### Visualize feature relationships

A **Seaborn pair plot** was created to visualize relationships between the features and identify how the three Iris species are distributed.

```python
sns.pairplot(iris_data, hue="species")
```

The visualization shows that the Iris species can be distinguished effectively based on their feature values, particularly petal length and petal width.

---

## 🤖 Machine Learning Model

### K-Nearest Neighbors (KNN)

**K-Nearest Neighbors (KNN)** is a supervised machine learning algorithm used for classification and regression.

In this project:

```text
Number of Neighbors (K) = 3
```

The model determines the class of a new flower by examining the **3 closest training samples** and assigning the most common class among them.

---

## 🛠️ Data Preparation

### 1. Feature and Target Separation

The input features were separated from the target variable.

**Features (X):**

```text
sepal_length
sepal_width
petal_length
petal_width
```

**Target (y):**

```text
species
```

### 2. Train-Test Split

The dataset was divided into training and testing sets:

* **70%** → Training data
* **30%** → Testing data
* `random_state = 42`

This ensures that the same split can be reproduced when the notebook is executed again.

---

## 📈 Model Training

The KNN classifier was initialized with `n_neighbors=3` and trained using the training dataset.

```python
KNeighborsClassifier(n_neighbors=3)
```

The trained model was then used to predict the species of flowers in the test dataset.

---

## 🏆 Results

The model achieved an accuracy of:

```text
Accuracy = 1.00
Accuracy = 100%
```

This means that **all samples in the test dataset were correctly classified**.

### Classification Report

| Class           | Precision | Recall | F1-Score |
| --------------- | --------: | -----: | -------: |
| Iris-setosa     |      1.00 |   1.00 |     1.00 |
| Iris-versicolor |      1.00 |   1.00 |     1.00 |
| Iris-virginica  |      1.00 |   1.00 |     1.00 |

### Evaluation Metrics

**Precision**

Measures how many of the samples predicted as positive are actually positive.

$$
Precision = \frac{TP}{TP + FP}
$$

**Recall**

Measures how many of the actual positive samples were correctly identified.

$$
Recall = \frac{TP}{TP + FN}
$$

**F1-Score**

The harmonic mean of precision and recall.

$$
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
$$

---

## 🔮 Prediction on New Data

The trained KNN model was tested with a new, unseen Iris flower having the following measurements:

```text
Sepal Length = 6.2 cm
Sepal Width  = 3.7 cm
Petal Length = 5.7 cm
Petal Width  = 3.3 cm
```

### Prediction

```text
Iris-virginica
```

The model successfully predicted the new flower as **Iris-virginica**.

---

## 💻 Technologies Used

* **Python**
* **Google Colab**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **K-Nearest Neighbors (KNN)**

---

## 📁 Project Structure

```text
iris-flower-classification/
│
├── iris_flower.ipynb
└── README.md
```

The main `.ipynb` file contains the complete implementation, including data loading, exploration, visualization, model training, evaluation, and prediction.

---

## 🚀 How to Run

1. Open the project in **Google Colab**.
2. Open `iris_flower.ipynb`.
3. Run the notebook cells sequentially.
4. The notebook will:

   * Load the Iris dataset
   * Explore the data
   * Visualize feature relationships
   * Split the dataset
   * Train the KNN model
   * Evaluate the model
   * Predict the species of a new flower

---

## 📌 Conclusion

This project demonstrates how the **K-Nearest Neighbors algorithm** can be used to classify Iris flower species.

The model achieved **100% accuracy on the test dataset**, with precision, recall, and F1-score of **1.00** for all three classes. The data visualization also showed clear separation between the Iris species, making this dataset well suited for demonstrating classification techniques.

Overall, the project provides a simple and practical introduction to **supervised machine learning, data exploration, model training, and classification using Python and Google Colab**.

---

## 👨‍💻 Author

**Murali Shankar**

*CSE – Artificial Intelligence & Machine Learning*

