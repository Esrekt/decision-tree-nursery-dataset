# Nursery Admission Classification with Decision Tree

This project applies a Decision Tree classifier to predict nursery school admission evaluations using the Nursery dataset.

## Project Overview

The dataset contains several categorical attributes describing family conditions, housing situation, financial status, and health factors. The goal is to classify the final evaluation of a nursery school application.

## Dataset Features

The dataset includes the following attributes:

- parents
- has_nurs
- form
- children
- housing
- finance
- social
- health

Target variable:

- final evaluation

## Data Preprocessing

Since all features are categorical, ordinal encoding was applied to convert categorical values into numerical format suitable for machine learning models.

## Model

A Decision Tree Classifier was used to perform multi-class classification. Different parameters such as:

- `max_depth`
- `criterion` (gini and entropy)

were tested to analyze model performance and avoid overfitting.

## Evaluation

The model performance was evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
