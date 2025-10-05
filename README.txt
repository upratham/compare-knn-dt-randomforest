Classification Models Comparison — KNN, Decision Tree, Random Forest
====================================================================

Overview
--------
This project demonstrates three supervised machine learning classifiers:
1) K-Nearest Neighbors (KNN)
2) Decision Tree
3) Random Forest

The goal is to train, evaluate, and compare these models on a small, 
categorical dataset (balloons.csv). The notebook walks through loading data,
preprocessing/encoding, training the three models, and reporting metrics such as
accuracy, confusion matrix, and the classification report.

Repository Structure
--------------------
- balloons.csv                  : Dataset used for training/testing
- Classifier_Comparison.ipynb   : Main notebook with KNN, DT, and RF
- requirements.txt              : Python dependencies
- readme.txt                    : This file

Getting Started
---------------
1) Create and activate a virtual environment (recommended).
2) Install dependencies:
   pip install -r requirements.txt

3) Launch the notebook:
   jupyter notebook Classifier_Comparison.ipynb

Dataset
-------
balloons.csv is a small dataset with categorical features and a target label.
It is suitable for demonstrating fundamental classification techniques and
model comparison workflows.

Algorithms
----------
- K-Nearest Neighbors (KNN): instance-based, simple and effective for small datasets.
- Decision Tree (DT): interpretable tree-based model; can overfit without pruning.
- Random Forest (RF): ensemble of decision trees; typically generalizes better.


Future Improvements
-------------------
- Add SVM/Logistic Regression for a broader comparison.
- Perform hyperparameter tuning (GridSearchCV/RandomizedSearchCV).
- Use cross-validation for more robust estimates.
- Add feature importance and error analysis.

License
-------
This project is provided under the MIT License (or your preferred license).

Acknowledgements
----------------
Thanks to the scikit-learn and Jupyter communities.
