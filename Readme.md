Smoking Biosignal Classification
Project Overview

This project uses the Smoking Biosignal Dataset to develop a machine learning classification system that predicts whether a particular individual is a smoker or non-smoker based on biosignal and health-related features.

Multiple machine learning classification algorithms were implemented and evaluated to compare their predictive performance and determine which model performs best on the dataset.

Objective

The primary objectives of this project are to:

Analyze the Smoking Biosignal dataset.
Preprocess the available data for machine learning.
Train multiple classification models.
Evaluate and compare their performance.
Identify the model with the highest classification accuracy.
Tech Stack
Python
Pandas — Data manipulation and analysis
NumPy — Numerical computations
Plotly — Interactive data visualization
Scikit-learn — Machine learning algorithms and evaluation
Machine Learning Models
tensorflow

The following classification algorithms were implemented:

Logistic Regression
Decision Tree Classifier
Extra Trees Classifier
Random Forest Classifier
Artificial NeURAL Network


The models were evaluated based on their classification accuracy.

Rank	Model	Accuracy
1	Extra Trees Classifier	82.87%
2	Random Forest Classifier	82.00%
3	Decision Tree Classifier	77.00%
4	Logistic Regression	74.00%
5.   Artificial NN(32 epochs+ 0.2 val split)------------->    75.31%
6.   Artificial NN(50 epochs + 0.25 val split)------------> 74.87%
Accuracy Comparison

The Extra Trees Classifier achieved the highest accuracy of 82.87%, slightly outperforming the Random Forest Classifier at 82.00%.

The results indicate that the ensemble tree-based models performed better on this dataset than the individual Decision Tree and Logistic Regression models.

Model Evaluation

 The models were evaluated using:
Accuracy
Classification Reports
Precision
Recall
F1-score
Confusion Matrices
Accuracy Comparison

These metrics provide a more detailed understanding of how effectively each model distinguishes between smokers and non-smokers.

Conclusion

Among the models tested, the Extra Trees Classifier achieved the highest accuracy of 82.87%, followed closely by the Random Forest Classifier with 82.00%.

Author

Ashutosh Kar

Machine Learning / Data Science Project

