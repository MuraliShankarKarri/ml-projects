# Machine Learning Projects

Two machine learning projects I built while learning, kept together in one place. Both are Jupyter notebooks written for **Google Colab**, and both use a standard Python ML stack.

| Project | What it does | Approach | Dataset |
| ------- | ------------ | -------- | ------- |
| [MNIST Digit Recognition](mnist-digit-recognition/) | Recognises a handwritten digit (0–9) from a 28 × 28 grayscale image | Convolutional Neural Network in TensorFlow/Keras | MNIST — 60,000 training and 10,000 test images |
| [Iris Flower Classification](iris-flower-classification/) | Predicts the species of an Iris flower from four measurements | K-Nearest Neighbors (k = 3) | Iris — 150 samples, 4 features, 3 classes |

## 📁 Repository Structure

```text
ml-projects/
│
├── README.md
│
├── mnist-digit-recognition/
│   ├── MNIST_digit_recognition.ipynb
│   └── README.md
│
└── iris-flower-classification/
    ├── iris_flower.ipynb
    └── README.md
```

Each folder has its own README with the full write-up for that project: dataset details, preprocessing, model configuration, evaluation and results.

---

## 🧠 MNIST Digit Recognition

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MuraliShankarKarri/ml-projects/blob/main/mnist-digit-recognition/MNIST_digit_recognition.ipynb)

A **Convolutional Neural Network** that classifies handwritten digits from the MNIST dataset.

### Approach

The notebook walks through the full workflow:

1. Load the MNIST dataset with `tensorflow.keras.datasets.mnist`
2. Explore the images and labels, and plot a sample digit
3. Normalise pixel values from **0–255** to **0–1**
4. Reshape the images from `(28, 28)` to `(28, 28, 1)` for the grayscale channel
5. One-hot encode the labels with `to_categorical()`
6. Build the CNN: `Conv2D` → `MaxPooling2D` → `Flatten` → `Dense` → `Softmax` over 10 classes
7. Train with the Adam optimiser and categorical cross-entropy, using an **EarlyStopping** callback
8. Evaluate on the test set with a classification report and confusion matrix
9. Plot the training and validation loss and accuracy curves
10. Predict a single image and compare the predicted digit with the actual one

### Dataset

**MNIST handwritten digits** — 60,000 training images and 10,000 test images, 28 × 28 pixels, grayscale, 10 classes (0–9). It downloads automatically through Keras, so there is nothing to fetch by hand.

### Result

In the notebook's saved output, the model reaches **98.76% accuracy on the 10,000-image test set** after training for 10 epochs, and the classification report and confusion matrix are printed for each digit class.

---

## 🌸 Iris Flower Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MuraliShankarKarri/ml-projects/blob/main/iris-flower-classification/iris_flower.ipynb)

A **K-Nearest Neighbors** classifier that predicts the species of an Iris flower from four measurements.

### Approach

1. Load the Iris dataset from the **UCI Machine Learning Repository**
2. Explore it with `head()`, `describe()` and a Seaborn pair plot coloured by species
3. Separate the four features (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`) from the target (`class`)
4. Split the data **70% train / 30% test** with `random_state = 42`
5. Fit a `KNeighborsClassifier(n_neighbors=3)`
6. Evaluate with accuracy, a classification report and precision, recall and F1-score
7. Predict the species of a new, unseen flower

### Dataset

The classic **Iris dataset** — 150 samples, four numeric features, three species (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`). The notebook reads it directly from the UCI URL, so it needs an internet connection when it runs.

### Result

The notebook reports an accuracy of **1.00 on the 45-sample test set**, with precision, recall and F1-score of 1.00 for all three species. The pair plot also shows the species separate cleanly on petal length and petal width, which is why a simple KNN does well here.

---

## ▶️ How to Run

Both notebooks are designed for **Google Colab**, so there is nothing to install locally.

### Option 1 — Open in Colab

Click the **Open in Colab** badge at the top of either project section above, or the badge in the first cell of the notebook itself.

### Option 2 — From GitHub

1. Open the notebook you want in this repository.
2. Click **Open in Colab** at the top of the file.
3. Choose **Runtime → Run all**.
4. Wait for the dataset to load and the model to train, then read the outputs.

### Running locally

If you would rather run them on your own machine:

```bash
pip install notebook tensorflow numpy pandas matplotlib seaborn scikit-learn
jupyter notebook
```

Then open the `.ipynb` file you want. The MNIST notebook downloads its data through Keras; the Iris notebook downloads it from the UCI URL.

---

## 📦 Requirements

```text
tensorflow
numpy
pandas
matplotlib
seaborn
scikit-learn
```

TensorFlow is only needed for the MNIST project. All of these libraries are pre-installed in Google Colab.

---

## 👨‍💻 Author

**Murali Shankar**

CSE – Artificial Intelligence & Machine Learning
