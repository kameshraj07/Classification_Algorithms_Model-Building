
# Crowdfunding Success Prediction Using Classification Algorithms

## 📌 Project Overview

This project focuses on predicting crowdfunding campaign success using Machine Learning Classification Algorithms.

The objective is to analyze crowdfunding campaign data and build classification models to predict whether a campaign will be successful or unsuccessful.

The target variable used in this project is **`IsSuccessful`**.

The project covers data exploration, preprocessing, feature selection, model training, cross-validation, hyperparameter tuning, and model evaluation.

## 📂 Dataset

- **Dataset:** crowdfunding.csv
- **Source:** [Crowdfunding Dataset]
- **Target Variable:** `IsSuccessful`

### Dataset Preprocessing

The following preprocessing steps are performed:

- Remove the `Unnamed: 0` column if present.
- Handle missing values.
- Replace infinite values with missing values.
- Encode categorical variables.
- Select numerical features for classification.
- Remove records with missing target values.
- Apply feature selection using SelectKBest.

## 🎯 Project Objectives

1. Explore and understand the crowdfunding dataset.
2. Perform data cleaning and preprocessing.
3. Handle missing values and categorical variables.
4. Perform feature selection using SelectKBest.
5. Split the dataset into training and testing sets.
6. Build multiple classification models.
7. Apply cross-validation to evaluate model stability.
8. Perform hyperparameter tuning using GridSearchCV.
9. Evaluate model performance using classification metrics.
10. Compare models and identify the best-performing algorithm.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## 🤖 Machine Learning Algorithms

Five classification algorithms are implemented:

1. **Random Forest Classifier**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree Classifier**
4. **Gaussian Naive Bayes**
5. **Support Vector Machine (SVM)**

## 🔄 Project Workflow

### 1. Data Exploration
- Load the crowdfunding dataset.
- Check dataset shape and structure.
- Identify numerical and categorical columns.
- Analyze missing values and data types.

### 2. Data Preprocessing
- Remove unnecessary columns.
- Handle missing and infinite values.
- Encode categorical variables.
- Prepare numerical features.
- Encode the target variable.

### 3. Feature Selection
- Apply SelectKBest.
- Use mutual_info_classif to identify informative features.
- Select the most relevant features for model training.

### 4. Model Training
- Split the dataset into training and testing sets.
- Train five classification algorithms.
- Compare training and testing performance.

### 5. Cross-Validation
- Apply StratifiedKFold with 5 splits.
- Evaluate model stability.
- Calculate weighted F1-scores across validation folds.

### 6. Hyperparameter Tuning
- Implement GridSearchCV.
- Test different hyperparameter combinations.
- Identify the best parameters for each classification model.

### 7. Model Evaluation
Evaluate the trained models using:

- Accuracy Score
- Precision Score
- Recall Score
- F1-Score
- Confusion Matrix
- Classification Report

### 8. Model Comparison
- Compare all five classification algorithms.
- Analyze cross-validation and test performance.
- Identify the best-performing model based on weighted F1-score.

## 📊 Evaluation Metrics

The following metrics are used to evaluate model performance:

| Metric | Description |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures the correctness of positive predictions |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |
| Confusion Matrix | Shows correct and incorrect predictions |

## 📁 Project Structure

```text
Crowdfunding-Classification/
│
├── Assignment_ClassificationAlgorithm.ipynb
│
├── crowdfunding.csv
│
├── Crowdfunding_Models/
│   ├── random_forest.pkl
│   ├── knn.pkl
│   ├── decision_tree.pkl
│   ├── naive_bayes.pkl
│   ├── svm.pkl
│   ├── best_model.pkl
│   ├── model_comparison.csv
│   └── hyperparameter_tuning.csv
│
├── README.md
│
└── requirements.txt
```

## ⚙️ Installation & Requirements

Install the required Python libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter joblib
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the project in Google Colab, Jupyter Notebook, or VS Code.
3. Load the crowdfunding dataset.
4. Install the required Python libraries.
5. Run the notebook cells sequentially.
6. Review the model training and cross-validation results.
7. Compare the evaluation metrics.
8. Identify the best-performing classification model.

## 🏆 Final Conclusion

This project demonstrates the application of multiple Machine Learning classification algorithms to predict crowdfunding campaign success.

Five classification models are trained and evaluated using cross-validation and hyperparameter tuning.

The performance of each model is compared using accuracy, precision, recall, and weighted F1-score.

Based on the actual evaluation results, the model achieving the highest test weighted F1-score is selected as the best-performing model.

The project provides practical experience in data preprocessing, feature selection, classification, model optimization, and performance evaluation.

## 📚 Learning Outcomes

Through this project, I gained practical knowledge of:

- Data cleaning and preprocessing.
- Feature selection techniques.
- Machine Learning classification algorithms.
- Cross-validation and model stability.
- Hyperparameter tuning using GridSearchCV.
- Model evaluation and comparison.
- Selecting the best-performing classification model.

## 👨‍💻 Author

**Kamesh Raj**

Data Science Learner

---

⭐ Thank you for visiting my project repository!
