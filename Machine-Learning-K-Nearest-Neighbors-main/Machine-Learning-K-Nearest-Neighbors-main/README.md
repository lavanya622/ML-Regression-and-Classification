# K-Nearest Neighbors (KNN) — Machine Learning Practical

## Overview

This repository contains hands-on implementations of the **K-Nearest Neighbors (KNN)** algorithm using Python and Scikit-learn.

As part of my Machine Learning practical work, I explored KNN using **two different regression datasets** to understand how a distance-based algorithm can be applied to different types of real-world data.

The practical also focuses on important preprocessing techniques such as **missing-value handling, outlier treatment, categorical encoding, and feature scaling**.

---

## Objective

The main objectives of this practical are to:

* Understand the working principle of K-Nearest Neighbors
* Apply KNN to regression problems
* Understand distance-based learning
* Handle missing values
* Detect and handle outliers using the IQR method
* Process categorical features
* Apply feature scaling
* Split data into training and testing sets
* Train a KNN regression model
* Generate predictions and evaluate model performance

---

# Dataset 1 — Financial / Loan Dataset

The first dataset contains financial and demographic information.

### Features

| Feature           | Description               |
| ----------------- | ------------------------- |
| `age`             | Age of the individual     |
| `income`          | Income                    |
| `loan_amount`     | Loan amount               |
| `credit_score`    | Credit score              |
| `city`            | City                      |
| `employment_type` | Employment category       |
| `target`          | Numerical target variable |

### Categorical Features

* `city`
* `employment_type`

### Numerical Features

* `age`
* `income`
* `loan_amount`
* `credit_score`

The dataset contains missing values, which require preprocessing before model training.

---

# Dataset 2 — Student Performance Dataset

The second dataset focuses on factors related to student academic performance.

### Features

| Feature                 | Description                     |
| ----------------------- | ------------------------------- |
| `hours_studied`         | Number of hours spent studying  |
| `previous_score`        | Previous academic score         |
| `attendance_percentage` | Attendance percentage           |
| `sleep_hours`           | Hours of sleep                  |
| `assignments_completed` | Number of completed assignments |
| `internet_quality`      | Quality of internet access      |
| `study_method`          | Method of studying              |
| `exam_score`            | Exam score / target variable    |

### Categorical Features

* `internet_quality`
* `study_method`

### Numerical Features

* `hours_studied`
* `previous_score`
* `attendance_percentage`
* `sleep_hours`
* `assignments_completed`

The target variable is:

```text
exam_score
```

Since `exam_score` is a continuous numerical value, the practical uses **KNN Regression**.

---

# What is K-Nearest Neighbors?

**K-Nearest Neighbors (KNN)** is a supervised Machine Learning algorithm that makes predictions based on the similarity between observations.

KNN identifies the closest data points to a new observation and uses those neighboring observations to make a prediction.

For regression problems, KNN generally uses the target values of the nearest neighbors to estimate the target value for a new observation.

### Basic Concept

```text
New Data Point
      ↓
Calculate Distance
      ↓
Find K Nearest Neighbors
      ↓
Use Neighbor Target Values
      ↓
Generate Prediction
```

---

# Why Feature Scaling is Important

KNN is a **distance-based algorithm**.

The features in these datasets have different numerical ranges.

For example:

* Age may be in tens
* Income may be in thousands
* Loan amount may be much larger
* Credit score may be in hundreds

Similarly, in the student dataset:

* Study hours
* Previous score
* Attendance percentage
* Sleep hours

have different scales.

Without scaling, features with larger numerical ranges can disproportionately affect distance calculations.

Therefore, **feature scaling is an important preprocessing step for KNN**.

---

# Data Preprocessing

The practical includes several important preprocessing steps.

### 1. Missing Value Handling

Missing values are identified and handled before model training.

### 2. Outlier Detection

For the student performance dataset, the **Interquartile Range (IQR)** method was used to identify potential outliers in selected numerical features.

The IQR is calculated as:

```text
IQR = Q3 - Q1
```

The lower and upper limits are determined using:

```text
Lower Bound = Q1 - 1.5 × IQR
Upper Bound = Q3 + 1.5 × IQR
```

Values outside these boundaries can be treated as outliers.

In the practical, selected outliers were handled using **boundary clipping**.

### 3. Categorical Feature Encoding

Categorical variables such as:

* `city`
* `employment_type`
* `internet_quality`
* `study_method`

need to be converted into numerical representations before being provided to the KNN model.

### 4. Feature Scaling

Numerical features are scaled so that distance calculations are not dominated by features with larger numerical ranges.

---

# Machine Learning Workflow

The overall workflow followed in the practical is:

```text
Load Dataset
      ↓
Understand Dataset
      ↓
Check Missing Values
      ↓
Handle Missing Values
      ↓
Detect & Handle Outliers
      ↓
Separate Features and Target
      ↓
Encode Categorical Features
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
KNN Regressor
      ↓
Model Training
      ↓
Prediction
      ↓
Model Evaluation
```

---

# Model

The KNN regression model is implemented using Scikit-learn:

```python
from sklearn.neighbors import KNeighborsRegressor
```

The model predicts a continuous numerical target based on the target values of its nearest observations.

The number of neighbors, **K**, is an important hyperparameter because it controls how many nearby observations are considered when making predictions.

---

# Model Evaluation

Since these practicals use regression targets, common regression evaluation metrics include:

* **MAE — Mean Absolute Error**
* **MSE — Mean Squared Error**
* **RMSE — Root Mean Squared Error**
* **R² Score — Coefficient of Determination**

The final metric values depend on the preprocessing steps, train-test split, and model configuration used in the practical.

---

# Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook / VS Code**

---

# Key Learning Outcomes

Through these KNN practicals, I strengthened my understanding of:

* Distance-based Machine Learning
* K-Nearest Neighbors Regression
* Missing-value handling
* IQR-based outlier detection
* Outlier clipping
* Categorical feature encoding
* Feature scaling
* Train-test splitting
* Regression model evaluation
* The importance of preprocessing for distance-based algorithms

---

# Repository Structure

```text
K-Nearest-Neighbors/
│
├── KNN.ipynb
├── dataset/
│   ├── financial_loan_dataset.csv
│   └── student_performance_dataset.csv
│
├── README.md

```

> The file names can be updated according to the actual files included in the repository.

---

# Machine Learning Learning Journey

This project is part of my ongoing Machine Learning practical series, where I am implementing algorithms step by step to strengthen both theoretical understanding and practical skills.

### Algorithms in My Learning Journey

* Linear Regression
* Polynomial Regression
* Logistic Regression
* K-Nearest Neighbors
* Decision Tree
* Random Forest
* Support Vector Machine
* Naive Bayes
* K-Means Clustering

---


## Conclusion

This KNN practical provided hands-on experience with applying a **distance-based regression algorithm** to different datasets while understanding the importance of data preprocessing, outlier handling, categorical encoding, and feature scaling.

It forms another step in my practical Machine Learning learning journey and helps build a stronger foundation for implementing more advanced Machine Learning algorithms.
