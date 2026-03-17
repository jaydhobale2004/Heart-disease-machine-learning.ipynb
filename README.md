[README_Heart_Disease_ML.md](https://github.com/user-attachments/files/26058829/README_Heart_Disease_ML.md)
# Heart Disease Machine Learning

A machine learning project for predicting **heart disease risk** using structured clinical features from the UCI heart disease dataset.

## Overview

This project explores a healthcare classification problem by combining exploratory data analysis, preprocessing, feature engineering, and model comparison. The notebook creates a binary target (`risk`) from the dataset and evaluates multiple machine learning models.

The workflow includes:

- loading and inspecting the dataset
- reviewing missing values and data types
- performing exploratory analysis
- imputing missing values
- encoding categorical variables
- training multiple classifiers
- comparing model performance

## Dataset

The notebook uses:

- `heart_disease_uci.csv`

A binary risk label is created from the original target column:

- `risk = 1` if heart disease is present
- `risk = 0` otherwise

## Tech Stack

- **Python**
- **NumPy**
- **Pandas**
- **Seaborn**
- **Matplotlib**
- **Plotly**
- **scikit-learn**
- **imbalanced-learn**
- **Pickle**
- **Jupyter Notebook / Google Colab**

## Data Preparation

The notebook includes several preprocessing steps:

- creation of a binary `risk` target
- imputation of missing numerical values using the mean
- imputation of missing categorical values using the mode
- removal of columns such as `dataset`, `id`, and `num`
- boolean mapping for selected features
- one-hot encoding for categorical variables including:
  - sex
  - chest pain type
  - resting ECG
  - slope
  - thal

## Models Evaluated

The notebook compares:

- **Logistic Regression**
- **Random Forest**
- **Support Vector Machine (SVM)**

## Results

Saved notebook outputs show:

- **Logistic Regression Accuracy:** 0.8043
- **Random Forest Accuracy:** 0.8188
- **SVM Accuracy:** 0.7355

Among the evaluated models, **Random Forest** achieved the best accuracy in the committed notebook output.

## Repository Contents

```text
Heart-disease-machine-learning.ipynb/
├── Final Result/
└── Heart_disease_machine_learning (1).ipynb
```

## How to Run

1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install numpy pandas seaborn matplotlib plotly scikit-learn imbalanced-learn
   ```
3. Ensure the dataset is available at the expected path.
4. Open the notebook:
   ```bash
   jupyter notebook "Heart_disease_machine_learning (1).ipynb"
   ```
5. Run the notebook step by step.

## Output and Deployment Note

The notebook also saves the Random Forest model as:

```text
model.pkl
```

This is a useful first step toward turning the notebook into a deployable prediction service.

## Future Improvements

- add feature importance visualization
- handle class imbalance more explicitly
- add ROC-AUC, PR-AUC, and calibration analysis
- package the trained model behind a simple API
- include a `requirements.txt` and cleaner project structure
- document the dataset source and licensing more clearly

## Why This Project Matters

This project demonstrates:

- applied machine learning in a healthcare setting
- multi-model comparison
- preprocessing of mixed-type clinical data
- practical EDA and evaluation workflow

## Author

**Jay Dhobale**
