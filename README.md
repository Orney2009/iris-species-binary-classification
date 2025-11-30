# Iris Species Binary Classification

## Overview

This project implements a **binary classification system** using the famous Iris dataset. It demonstrates machine learning workflows including data exploration, model training, hyperparameter tuning, and performance evaluation.

## Project Objective

The goal is to build binary classifiers that can distinguish each iris species from all other species combined using **Linear Support Vector Classification (LinearSVC)**. The project compares model performance with and without data standardization, and optimizes the regularization parameter (C) for improved accuracy.

## Dataset

- **Source**: `dataset/iris_dataset.csv`
- **Features**: Petal length and petal width
- **Target**: Iris species (Setosa, Versicolor, Virginica)
- **Approach**: One-vs-Rest binary classification (each species vs. "Others")

## Methodology

### 1. Data Exploration
- Summary statistics and data description
- Null value and duplicate checking
- Species distribution analysis

### 2. Feature Engineering
- Binary transformation: Converting multi-class to binary classification
- Data standardization using `StandardScaler` to normalize feature ranges

### 3. Model Training
- Algorithm: **LinearSVC** (Linear Support Vector Classifier)
- Train-test split: 70% training, 30% testing
- Hyperparameter tuning: C values from 0.001 to 1000

### 4. Model Evaluation
- **Confusion Matrix**: TP, FP, TN, FN values
- **Precision Score**: TP / (TP + FP)
- **Recall Score**: TP / (TP + FN)
- **ROC Curves**: Visual representation of model performance
- **Decision Boundaries**: Visualization of classifier predictions

## Key Features

- Comparative analysis with/without data standardization
- Comprehensive hyperparameter search (C-parameter optimization)
- Visual representations including decision boundaries and ROC curves
- Detailed performance metrics for each species classifier

## Results

The project generates:
- Performance metrics (precision, recall) for each classifier
- Confusion matrices showing classification accuracy
- Decision boundary plots illustrating model behavior
- ROC curves for performance comparison
- Optimal C parameter recommendations per species

## Technologies Used

- **Python 3**
- **scikit-learn**: Machine learning library
- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization

## Requirements

```
scikit-learn
pandas
matplotlib
```

## Usage

Run the Jupyter Notebook:
```bash
jupyter notebook binary-classification.ipynb
```

The notebook will execute all cells sequentially, generating:
1. Data exploration summary
2. Individual species classifiers (without standardization)
3. Individual species classifiers (with standardization)
4. Hyperparameter optimization results

## Project Structure

```
project/
├── binary-classification.ipynb
└── dataset/
    └── iris_dataset.csv
```

## Author

Created: November 30, 2025

## License

Open source - feel free to use and modify