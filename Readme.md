# Smoking Biosignal Classification

## Project Overview

This project develops a machine learning classification system to predict whether an individual is a smoker or non-smoker based on biosignal and health data. Multiple classification algorithms were implemented, evaluated, and compared to identify the best-performing model on the Smoking Biosignal Dataset.

## Objectives

- Analyze and understand the Smoking Biosignal dataset
- Preprocess data for machine learning pipelines
- Train and implement multiple classification models
- Evaluate model performance using comprehensive metrics
- Identify the optimal model for smoking classification

## Tech Stack

- **Python** — Programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical computations
- **Scikit-learn** — Machine learning algorithms and evaluation
- **TensorFlow** — Deep learning framework
- **Plotly** — Interactive data visualization

## Machine Learning Models

The following classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree Classifier
- Extra Trees Classifier
- Random Forest Classifier
- Artificial Neural Network (ANN)

## Results

### Model Performance Ranking

| Rank | Model | Accuracy |
|------|-------|----------|
| 1 | Extra Trees Classifier | 82.87% |
| 2 | Random Forest Classifier | 82.00% |
| 3 | Decision Tree Classifier | 77.00% |
| 4 | Artificial NN (50 epochs, 0.25 val split) | 74.87% |
| 5 | Artificial NN (32 epochs, 0.2 val split) | 75.31% |
| 6 | Logistic Regression | 74.00% |

### Key Findings

The **Extra Trees Classifier** achieved the highest accuracy of **82.87%**, slightly outperforming the Random Forest Classifier at 82.00%. Ensemble tree-based models demonstrated superior performance compared to individual Decision Tree and Logistic Regression models.

## Model Evaluation Metrics

Models were comprehensively evaluated using:

- **Accuracy** — Overall correctness of predictions
- **Precision** — True positive rate among predicted positives
- **Recall** — True positive rate among actual positives
- **F1-Score** — Harmonic mean of precision and recall
- **Classification Reports** — Detailed per-class metrics
- **Confusion Matrices** — Visualization of prediction performance

## Conclusion

Among all tested models, the **Extra Trees Classifier** emerged as the best performer with 82.87% accuracy, making it the recommended model for smoking classification tasks on this dataset.

---

**Author:** Ashutosh Kar  
**Type:** Machine Learning / Data Science Project
