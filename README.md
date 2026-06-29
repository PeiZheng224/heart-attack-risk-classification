# Heart Attack Risk Classification with Decision Trees

**Author:** Pei Zheng

## Project Summary
This project develops a decision tree classification workflow for predicting heart attack risk from patient health, lifestyle, and demographic indicators. The analysis emphasizes data cleaning, categorical encoding, model evaluation, hyperparameter tuning, and the limitations of accuracy in imbalanced healthcare classification settings.

## Business / Analytical Objective
Classify patient heart attack risk while evaluating overfitting, generalization, and class-level performance.

## Dataset
Synthetic Heart Attack Prediction dataset with 8,763 patient records and health/lifestyle features. The CSV file is included in this repository for reproducibility.

## Methods Used
- Data cleaning and blood pressure parsing
- One-hot encoding
- Decision tree classification
- Train/test validation
- Hyperparameter tuning
- Confusion matrix and classification report analysis

## Skills Demonstrated
- Healthcare classification
- Decision trees
- Categorical feature encoding
- Model tuning
- Classification metrics
- Error analysis

## Key Conclusions
- The default decision tree overfit the training data, reaching 1.000 training accuracy but only about 0.533 test accuracy.
- A tuned tree generalized better, reaching about 0.641 test accuracy.
- The classification report showed weak recall for the positive risk class, making this a useful example of why healthcare ML requires class-level evaluation beyond overall accuracy.

## Repository Contents
- `heart_attack_risk_decision_tree.ipynb`: cleaned portfolio notebook with the full analysis workflow.
- `heart_attack_prediction_dataset.csv`: dataset used by the notebook.

## Tools and Libraries
Python, pandas, NumPy, matplotlib, scikit-learn, and Jupyter Notebook.

## How to Run
1. Clone the repository.
2. Open the notebook in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
3. Run the cells from top to bottom.

