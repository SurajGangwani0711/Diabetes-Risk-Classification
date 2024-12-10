# Diabetes Risk Classification

This project compares classification algorithms that predict diabetes or prediabetes risk from CDC BRFSS 2015 health survey data. It was built as a team project for CS 513, Knowledge Discovery and Data Mining.

## Problem

Diabetes affects millions of people and leads to heart disease, vision loss and kidney failure. Catching it early improves outcomes and lowers the cost of care. The goal is to classify survey respondents into two groups:

- **0**: no diabetes
- **1**: prediabetes or diabetes

These are screening models: they flag people who should be tested.

## Dataset

[Diabetes Health Indicators (BRFSS 2015)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), using the file `diabetes_binary_5050split_health_indicators_BRFSS2015.csv`:

- 70,692 survey responses, split 50/50 between the two classes
- 21 features covering health behaviors and conditions (blood pressure, cholesterol, BMI, physical activity, general health, age, income and others)
- Target variable: `Diabetes_binary`

A copy is in [`dataset/`](dataset/).

## Models

Each team member explored a different set of algorithms in their own folder:

| Folder | Models |
|---|---|
| [`Suraj/`](Suraj/) | K-Nearest Neighbors (k sweep, chi-square feature selection) and Gaussian, Bernoulli and Multinomial Naive Bayes. See the [write-up](Suraj/README.md). |
| [`Komal/`](Komal/) | Logistic Regression, KNN, Random Forest, XGBoost |
| [`Lilli/`](Lilli/) | Decision Tree (CART), Random Forest |
| [`Milan/`](Milan/) | Logistic Regression, ANN, C5.0 (entropy), and a comparison across algorithms |

The final slides are in [`Diabetes_Classification_Presentation.pptx`](Diabetes_Classification_Presentation.pptx).

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open any notebook. If a notebook can't find the CSV, point its path at `dataset/`.
