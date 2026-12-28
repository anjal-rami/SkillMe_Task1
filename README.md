# Handwritten Digit Classification using Machine Learning

## 📌 Project Overview

This project focuses on building a Machine Learning model to recognize handwritten digits (0–9) using the Scikit-learn Digits Dataset.

The project uses the K-Nearest Neighbors (KNN) algorithm to classify handwritten digit images based on pixel values. It also compares different K values to identify the best-performing model.

As an optional extension, Logistic Regression is implemented and compared with KNN to understand the performance of different classification algorithms.

## 🎯 Objectives

- Understand how images are represented as pixel values.
- Load and explore a handwritten digit dataset.
- Understand features (X) and labels (y).
- Split data into training and testing sets.
- Build an image classification model using KNN.
- Compare model performance using different K values.
- Visualize predicted vs. actual results.
- Compare KNN with Logistic Regression.

## 📂 Dataset

**Dataset:** Scikit-learn Digits Dataset

- Total Images: 1,797
- Image Size: 8 × 8 pixels
- Image Features: 64 pixel values
- Classes: 10 (Digits 0–9)

The dataset is loaded directly using:

```python
from sklearn.datasets import load_digits

digits = load_digits()
```

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the Scikit-learn Digits Dataset.
3. Explore dataset dimensions and labels.
4. Visualize handwritten digit images.
5. Separate features (X) and labels (y).
6. Split the dataset into 80% training and 20% testing data.
7. Train a KNN classification model.
8. Compare KNN performance using different K values.
9. Visualize predicted vs. actual digit classifications.
10. Train and evaluate a Logistic Regression model.
11. Compare the performance of both algorithms.

## 🤖 Machine Learning Algorithms

### 1. K-Nearest Neighbors (KNN)

KNN is a supervised Machine Learning algorithm that predicts a class based on the nearest data points.

Different values of K are tested:

- K = 1
- K = 3
- K = 5
- K = 9

### 2. Logistic Regression (Stretch Goal)

Logistic Regression is a supervised classification algorithm used to predict digit classes.

It is trained on the same training dataset and evaluated using the same test dataset as KNN.

## 📊 Model Performance

### KNN Model Comparison

| K Value | Test Accuracy |
|---|---|
| 1 | [Add Result]% |
| 3 | [Add Result]% |
| 5 | [Add Result]% |
| 9 | [Add Result]% |

### Algorithm Comparison

| Algorithm | Test Accuracy |
|---|---|
| KNN (Best K) | [Add Result]% |
| Logistic Regression | [Add Result]% |

**Best Performing Model:** [Add Model Name]

*Note: Replace the placeholders with your actual notebook results.*

## 📈 Visualizations

The project includes:

- Handwritten digit image visualization.
- KNN accuracy comparison for different K values.
- Predicted vs. actual digit visualization.
- KNN vs. Logistic Regression accuracy comparison.

## 📁 Project Structure

```text
Handwritten-Digit-Classification/
│
├── Handwritten_Digit_Classification.ipynb
├── README.md
└── screenshots/
    ├── digit_visualization.png
    ├── knn_comparison.png
    ├── prediction_results.png
    └── model_comparison.png
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

3. Open the Jupyter Notebook or upload it to Google Colab.

4. Run all notebook cells.

## 💡 Key Learnings

- Understanding image data and pixel representation.
- Practical implementation of supervised Machine Learning.
- Understanding training and testing datasets.
- Building classification models using Scikit-learn.
- Evaluating models using accuracy.
- Comparing different algorithms and hyperparameters.
- Visualizing model predictions.

## 🏁 Conclusion

This project provided practical experience in building an image classification system using Python and Scikit-learn.

By implementing KNN and Logistic Regression, I learned how different Machine Learning algorithms classify handwritten digits and how their performance can be evaluated using unseen test data.

This project was completed as part of **Week 1 of the Skill-Me Machine Learning Internship**.

## 👨‍💻 Author

**Anjal Rami**

M.Sc. IT (Data Science) Student | Aspiring AI/ML Engineer

GitHub: anjal-rami

LinkedIn:https://www.linkedin.com/in/anjal-rami-289952363/

## 🔖 Tags

`Machine Learning` `Python` `Scikit-learn` `KNN` `Logistic Regression` `Image Classification` `Data Science` `AI`
