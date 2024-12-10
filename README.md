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

### Download

- **Kaggle:** https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset. Download the zip and use `diabetes_binary_5050split_health_indicators_BRFSS2015.csv`.
- **Original source:** the [CDC BRFSS 2015 survey](https://www.kaggle.com/datasets/cdc/behavioral-risk-factor-surveillance-system), which has the raw 400k+ responses before cleaning and balancing.
- **This repo:** a copy is already in [`dataset/`](dataset/), so no download is needed to run the notebooks.

## Models

Each team member explored a different set of algorithms in their own folder:

| Folder | Models |
|---|---|
| [`Suraj/`](Suraj/) | K-Nearest Neighbors (k sweep, chi-square feature selection) and Gaussian, Bernoulli and Multinomial Naive Bayes. See the [write-up](Suraj/README.md). |
| [`Komal/`](Komal/) | Logistic Regression, SVM (linear), KNN, Random Forest, XGBoost |
| [`Lilli/`](Lilli/) | Decision Tree (CART), Random Forest |
| [`Milan/`](Milan/) | Logistic Regression, ANN, C5.0 (entropy), and a comparison across algorithms |

## Results

Best test-set result for each model (mostly a 70/30 split, about 21,200 test rows):

| Model | Accuracy | Recall (diabetic) | F1 (diabetic) | Notebook |
|---|---|---|---|---|
| ANN (1 hidden layer) | **75.98%** | **0.81** | **0.77** | `Milan/` |
| Random Forest | 75.55% | 0.79 | 0.77 | `Lilli/` |
| Logistic Regression | 75.54% | 0.78 | 0.76 | `Milan/` |
| Decision Tree (CART) | 73.97% | 0.76 | 0.75 | `Lilli/` |
| C5.0 (entropy) | 73.92% | 0.79 | 0.75 | `Milan/` |
| SVM (linear) | 73.85%* | 0.74 | 0.72 | `Komal/` |
| XGBoost | 72.85%* | 0.73 | 0.71 | `Komal/` |
| KNN (k = 13, chi-square features) | 72.34% | – | – | `Suraj/` |
| Gaussian Naive Bayes | 71.76% | 0.71 | 0.72 | `Suraj/` |

\* Evaluated on a different hold-out split (10,033 rows). The AUC is about 0.81 for both SVM and Logistic Regression.

### What we found

- **About 76% accuracy is the ceiling** for these 21 survey features. The ANN, Random Forest and Logistic Regression all land within half a percentage point of each other.
- **The ANN catches the most at-risk people.** It has the highest recall (0.81), which matters most for screening because a missed diabetic is worse than a false alarm.
- **Simple models hold up well.** Logistic Regression matches Random Forest and is far easier to interpret. Gaussian Naive Bayes reaches about 72% at a tiny fraction of the cost.
- **The strongest risk indicators** (by chi-square score) are high blood pressure, difficulty walking, high cholesterol, heart disease history, general health rating and physical health days.

The final slides are in [`Diabetes_Classification_Presentation.pptx`](Diabetes_Classification_Presentation.pptx).

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open any notebook. If a notebook can't find the CSV, point its path at `dataset/`.
