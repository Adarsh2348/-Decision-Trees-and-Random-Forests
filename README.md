# Heart Disease Prediction Using Machine Learning

## 1. Project Overview

This project focuses on predicting the presence of heart disease using Machine Learning classification algorithms.

The main objective is to build, train, evaluate, and compare Decision Tree and Random Forest classifiers to identify patterns associated with heart disease.

## 2. Project Objectives

- Understand and preprocess the heart disease dataset.
- Perform Exploratory Data Analysis (EDA).
- Build a Decision Tree Classifier.
- Analyze and control overfitting.
- Build a Random Forest Classifier.
- Perform Feature Importance Analysis.
- Evaluate models using 5-Fold Cross-Validation.
- Perform Hyperparameter Tuning using GridSearchCV.
- Compare the performance of optimized models.

## 3. Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 4. Machine Learning Algorithms

### Decision Tree Classifier

A supervised Machine Learning algorithm that makes predictions using a tree-like structure of conditions and decisions.

### Random Forest Classifier

An ensemble learning algorithm that combines multiple Decision Trees to improve predictive performance.

## 5. Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- 5-Fold Cross-Validation

## 6. Final Model Comparison

| Evaluation Metric | Tuned Decision Tree | Tuned Random Forest |
|---|---:|---:|
| Accuracy | 77.05% | 77.05% |
| Precision | 74.36% | 78.79% |
| Recall | 87.88% | 78.79% |
| F1-score | 80.56% | 78.79% |

### Observations

- Both models achieved the same testing accuracy.
- Random Forest achieved higher precision.
- Decision Tree achieved higher recall.
- Decision Tree achieved a higher F1-score.

Based on the test results, the Tuned Decision Tree performed better in terms of recall and F1-score.

## 7. Hyperparameter Tuning

GridSearchCV was used to identify suitable hyperparameters for both Decision Tree and Random Forest classifiers.

5-Fold Stratified Cross-Validation was used during model selection.

## 8. Feature Importance

Feature importance analysis was performed to identify which input features contributed most to the predictions made by the trained models.

## 9. Model Saving

The optimized models were saved using Joblib.

Saved models:

- decision_tree_model.pkl
- random_forest_model.pkl

The saved models were loaded and tested to verify that their predictions matched the original models.

## 10. Project Structure

```text
Heart-Disease-Prediction/
│
├── outputs/
│   ├── decision_tree.png
│   ├── tree_depth_comparison.png
│   ├── model_accuracy_comparison.png
│   ├── feature_importance.png
│   ├── feature_importance.csv
│   ├── cross_validation_comparison.png
│   ├── hyperparameter_tuning_results.csv
│   ├── final_model_comparison.png
│   ├── final_model_results.csv
│   ├── tuned_decision_tree.png
│   ├── tuned_dt_feature_importance.png
│   ├── decision_tree_model.pkl
│   └── random_forest_model.pkl
│
├── Task_5.ipynb
└── README.md
```

## 11. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open the project notebook.
5. Execute the notebook cells sequentially.

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib
```

## 12. Conclusion

This project demonstrates the implementation and evaluation of Decision Tree and Random Forest classification algorithms for heart disease prediction.

Both models achieved 77.05% testing accuracy.

The Tuned Decision Tree achieved a higher recall of 87.88% and an F1-score of 80.56%, while the Tuned Random Forest achieved higher precision of 78.79%.

The project provided practical experience in data preprocessing, model training, visualization, cross-validation, hyperparameter tuning, model evaluation, and model deployment preparation.

**Note:** This project is intended for educational purposes and is not a clinically validated medical diagnostic system.