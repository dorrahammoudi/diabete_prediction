# 🩺 Diabetes Prediction Using Machine Learning

## 📌 Project Overview

This project aims to predict the risk of diabetes using machine learning classification algorithms based on medical and diagnostic measurements.

The objective is to classify patients into two categories:
- **0:** Non-diabetic
- **1:** Diabetic

This project explores data analysis, preprocessing, model training, and performance evaluation to compare different machine learning approaches.

## 📊 Dataset

The project uses a diabetes dataset containing **768 observations and 9 columns**.

The dataset includes the following features:

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | 2-hour serum insulin |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Patient's age |
| Outcome | Diabetes classification (0 or 1) |

## ⚙️ Project Workflow

The project follows these main steps:

1. **Data Collection:** Loading the dataset using Pandas.
2. **Data Exploration:** Examining dataset structure, feature types, and missing or invalid values.
3. **Data Preprocessing:** Preparing the data for machine learning.
4. **Train-Test Split:** Dividing the dataset into training and testing sets.
5. **Model Development:** Building and training three classification models.
6. **Model Evaluation:** Measuring and comparing model performance.

## 🤖 Machine Learning Algorithms

Three classification algorithms are implemented:

- **Logistic Regression:** A statistical classification algorithm used for binary prediction.
- **K-Nearest Neighbors (KNN):** A distance-based algorithm that classifies observations using their nearest neighbors.
- **Random Forest:** An ensemble learning algorithm that combines multiple decision trees.

## 📈 Model Evaluation

The models are evaluated using several performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

These metrics help compare the classification performance of the different algorithms.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📁 Project Structure

```text
diabete_prediction/
│
├── Prediction_Risque_Diabete_(2) (1).ipynb
├── diabetes.csv
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dorrahammoudi/diabete_prediction.git
```

### 2. Navigate to the project directory

```bash
cd diabete_prediction
```

### 3. Install the required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open `Prediction_Risque_Diabete_(2) (1).ipynb` to explore the analysis and machine learning implementation.

## 🎯 Project Objective

This project provides practical experience in applying machine learning techniques to a binary classification problem, with a focus on data preprocessing, model development, and performance evaluation.

## ⚠️ Disclaimer

This project is developed for educational purposes only. Its predictions are not intended to replace professional medical diagnosis or clinical advice.

---

**Developed by:** [Dorra Hammoudi]