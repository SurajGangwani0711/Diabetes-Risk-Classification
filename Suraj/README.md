# KNN and Naive Bayes Classifiers

Notebook: [`knn_naive_bayes.ipynb`](knn_naive_bayes.ipynb)

This notebook trains K-Nearest Neighbors and three Naive Bayes variants to predict
`Diabetes_binary` (0 = no diabetes, 1 = prediabetes or diabetes) on the balanced
BRFSS 2015 dataset (70,692 rows, 21 features).

## Approach

1. **Data quality check.** There are no missing values and 2.31% duplicate rows.
2. **Preprocessing.** All features are scaled to [0, 1] with `MinMaxScaler`, then split 70/30 into train and test (`random_state=10`).
3. **Feature selection.** Low-information columns are dropped (`CholCheck`, `AnyHealthcare`, `HvyAlcoholConsump`), and the rest are ranked with a chi-square test (`SelectKBest`, k = 15). The strongest features are `HighBP`, `DiffWalk`, `HighChol`, `HeartDiseaseorAttack`, `GenHlth` and `PhysHlth`. The final feature set also drops `Sex`, `Fruits` and `Veggies`.
4. **KNN.** k is swept from 1 to 14 on all features and on the selected features. The best k is checked against other random splits.
5. **Naive Bayes.** Gaussian, Bernoulli and Multinomial NB are compared on the selected features.

## Results (30% hold-out, 21,208 rows)

| Model | Features | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| KNN, k = 13 | selected | **72.34%** | – | – | – |
| KNN, k = 14 | all | 71.98% | 0.716 | 0.735 | 0.725 |
| Gaussian NB | selected | 71.76% | 0.725 | 0.707 | 0.716 |
| Bernoulli NB | selected | 71.02% | 0.707 | 0.725 | 0.716 |
| Multinomial NB | selected | 69.12% | 0.724 | 0.624 | 0.671 |

**Takeaways**

- KNN improves steadily up to k ≈ 13, and odd values of k beat even ones because they avoid ties. Feature selection adds about 0.3 percentage points.
- Gaussian NB is the best Naive Bayes variant and is within about 0.6 percentage points of KNN, at a small fraction of KNN's inference cost.
- Multinomial NB trades recall for precision. It misses more true diabetes cases, which is the costlier error for a screening model.

## Run

```bash
pip install -r ../requirements.txt
jupyter notebook knn_naive_bayes.ipynb
```

The notebook reads `../dataset/diabetes_binary_5050split_health_indicators_BRFSS2015.csv`.
