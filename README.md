# Stellar Class Prediction using CatBoost

## Overview

This project was developed for the Kaggle competition **"Predicting Stellar Class – Playground Series Season 6 Episode 6"**.

The objective is to classify celestial objects into one of three categories:

- GALAXY
- STAR
- QSO (Quasi-Stellar Object)

A CatBoost Classifier was used to train a multiclass classification model on astronomical observation data and generate predictions for the competition test set.

---

## Dataset

The dataset contains observations of celestial objects and includes:

### Numerical Features
- alpha
- delta
- u
- g
- r
- i
- z
- redshift

### Categorical Features
- spectral_type
- galaxy_population

### Target Variable
- class

Classes:
- GALAXY
- STAR
- QSO

Training Dataset Size:
- 577,347 rows
- 12 columns

Test Dataset Size:
- 247,435 rows
- 11 columns

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- CatBoost
- Jupyter Notebook

---

## Project Workflow

### 1. Data Loading
Loaded training and test datasets using Pandas.

### 2. Data Exploration
Performed initial analysis to:
- Understand feature types
- Check dataset dimensions
- Inspect class labels
- Verify missing values

### 3. Feature Preparation
Selected relevant numerical and categorical features.

### 4. Train-Validation Split
Created a validation set using stratified sampling to preserve class distribution.

### 5. Model Training
Trained a CatBoost Classifier for multiclass classification.

Model Parameters:
- Iterations: 1000
- Depth: 8
- Learning Rate: 0.05
- Loss Function: MultiClass

### 6. Model Evaluation
Evaluated performance using Balanced Accuracy.

**Validation Balanced Accuracy:** 0.9479

### 7. Kaggle Submission
Generated predictions on the test dataset and submitted results to Kaggle.

---

## Results

### Validation Score
**Balanced Accuracy:** 0.9479

### Kaggle Public Leaderboard Score
**0.95053**

---

## Repository Structure

```text
stellar-class-prediction-kaggle/
│
├── train.csv
├── test.csv
├── sample_submission.csv
├── submission_catboost.csv
├── stellar.ipynb
├── requirements.txt
└── README.md
|___ .gitignore
```

---

## How to Run

### Clone the Repository

```bash
git clone <repository-url>
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Open the Notebook

```bash
jupyter notebook stellar.ipynb
```

### Run All Cells
Execute all notebook cells to reproduce the results and generate predictions.

---

## Competition Information

**Competition:** Predicting Stellar Class  
**Platform:** Kaggle Playground Series Season 6 Episode 6

**Task:** Predict whether a celestial object is a:
- GALAXY
- STAR
- QSO

using astronomical observation features.

---

## Author

**Vijaya Lakshmi Pokala**

Data Science Student | Machine Learning Enthusiast 

GitHub:  https://github.com/vijayalakshmipokala
LinkedIn:  https://www.linkedin.com/in/vijayalakshmi-pokala-831035348