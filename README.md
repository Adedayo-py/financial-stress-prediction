# financial-stress-prediction
# Financial Stress Prediction Using Machine Learning

## Project Overview

Can mobile money transaction data help identify customers who may experience financial hardship?

This project investigates the use of machine learning to predict whether a customer is likely to experience financial stress within the next 30 days, using six months of historical mobile money transaction data.

The goal is to identify behavioural and financial patterns that could help financial institutions recognise potential financial difficulties early and provide timely support.

## Problem Statement

Financial pressure may become visible through changes in customers' transaction behaviour and account balances before formal default occurs.

The objective is to build a classification model that predicts the target variable:

`liquidity_stress_next_30d`

## Dataset

The training dataset contains 40,000 customer records and information covering:

- Customer profiles, including age, gender, region and customer segment.
- Mobile money transaction activities across six observation periods.
- Transaction volumes, total values, highest amounts and unique transaction entities.
- Average daily account balances.
- The target variable indicating future liquidity stress.

The dataset was supplied for the project. Raw data files are not included in this public repository.

## Methodology

The project followed these major stages:

1. **Business Understanding:** Defined the prediction problem and evaluation objectives.
2. **Data Inspection and Cleaning:** Examined data types, missing values, duplicate records and identifier uniqueness.
3. **Exploratory Data Analysis:** Investigated customer profiles, transaction behaviours, account balances and target distribution.
4. **Feature Engineering:** Created transaction summary features and balance statistics to capture broader customer behaviour.
5. **Preprocessing:** Applied standardisation to numerical variables for Logistic Regression and one-hot encoding to categorical variables.
6. **Model Development:** Trained and compared multiple classification models.
7. **Model Evaluation:** Assessed performance using Log Loss, ROC-AUC, precision, recall and F1-score.
8. **Feature Importance:** Examined influential variables using Random Forest and Gradient Boosting.

## Models Evaluated

The following models and configurations were compared:

- Logistic Regression
- Balanced Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Adjusted Gradient Boosting

## Model Performance

Models were evaluated on the same stratified validation set containing 8,000 records.

| Model | Log Loss | ROC-AUC | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|---:|
| Gradient Boosting | **0.3492** | **0.8101** | 0.7889 | 0.0592 | 0.1101 |
| Random Forest | 0.3569 | 0.7852 | 0.9615 | 0.0625 | 0.1174 |
| Logistic Regression | 0.3745 | 0.7574 | 0.5389 | 0.0750 | 0.1317 |
| Adjusted Gradient Boosting | 0.3843 | 0.7379 | 0.3333 | 0.0017 | 0.0033 |
| Decision Tree | 0.5536 | 0.6869 | 0.5134 | 0.2233 | 0.3113 |
| Balanced Logistic Regression | 0.5879 | 0.7653 | 0.2912 | 0.6983 | 0.4110 |

Gradient Boosting was selected as the final model candidate because it achieved the lowest Log Loss and highest ROC-AUC.

These are the two primary evaluation metrics for the project, weighted at 60% and 40%, respectively.

## Interpreting the Model Performance

The evaluation results highlight the importance of considering multiple performance metrics when selecting a classification model, particularly when working with imbalanced datasets.

- **Log Loss:** Measures the accuracy of predicted probabilities, with lower values indicating better performance.
- **ROC-AUC:** Measures the model's ability to distinguish between the financially stressed and non-stressed classes. Higher values indicate better discrimination.
- **Precision:** Represents the proportion of customers predicted to experience financial stress who actually belong to the stressed class.
- **Recall:** Measures the proportion of actual financially stressed customers correctly identified by the model.
- **F1-score:** Provides a balance between precision and recall.

Although Gradient Boosting achieved the best Log Loss and ROC-AUC scores, its recall at the default classification threshold was relatively low. This indicates that it failed to identify a substantial proportion of customers experiencing financial stress.

In contrast, Balanced Logistic Regression achieved considerably higher recall, demonstrating the trade-off between identifying more financially stressed customers and maintaining prediction precision.

These results highlight why model selection should consider the project's primary evaluation objectives as well as the practical implications of false negatives and false positives.

## Key Findings

Feature importance analysis from both tree-based models consistently highlighted:

- Monthly average account balances.
- Deposit transaction values and volumes.
- Received transaction values.
- Balance statistics such as standard deviation and range.
- Withdrawal activity and transaction values.

These findings suggest that account balances and incoming transaction patterns contain useful predictive information about future financial stress.

## Classification Threshold Analysis

The default classification threshold of 0.5 resulted in low recall for the financially stressed class.

An exploratory threshold analysis identified approximately 0.201 as a threshold that improved the stressed-class F1-score to approximately 0.485, with precision of 0.419 and recall of 0.575.

This threshold was selected using the validation data and should undergo independent evaluation before deployment.

## Limitations

- The target classes are imbalanced, with approximately 15% of records belonging to the financially stressed class.
- Evaluation was based on a single stratified train-validation split.
- GridSearchCV experiments were attempted but could not be completed within the available computing resources.
- Feature importance does not establish causal relationships.
- The supplied test dataset was not used to generate predictions in this project version.
- Further validation is required before real-world deployment.

## Conclusion

This project demonstrates the potential of machine learning to identify early indicators of financial stress using mobile money transaction data.

Gradient Boosting achieved the strongest performance on the primary evaluation metrics, recording a validation Log Loss of 0.3492 and ROC-AUC of 0.8101.

The results provide a foundation for developing data-driven early-warning systems that could help financial institutions identify customers who may need timely financial support.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Git and GitHub

## Repository Contents

`financial_stress_prediction.ipynb` — Complete notebook containing the data analysis, feature engineering, model development, evaluation and findings.

---

**Project Focus:** Machine Learning | Predictive Analytics | Financial Inclusion
