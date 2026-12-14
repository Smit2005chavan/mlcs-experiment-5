# Phishing Detection Model Benchmark

**MLCS Experiment 05** · Machine Learning for Cyber Security

A comparative machine-learning experiment evaluating one unsupervised clustering approach and five supervised classifiers for phishing URL detection.

**Course:** Machine Learning for Cyber Security · KJSSE · AI & DS · Sem VI

## Objective

Compare selected machine-learning approaches on a phishing-website dataset and examine their classification performance and visual outputs.

## Models

| Learning type | Model |
|---|---|
| Unsupervised | K-Means clustering (k = 6) |
| Supervised | Random Forest |
| Supervised | Gradient Boosting |
| Supervised | Logistic Regression |
| Supervised | Decision Tree |
| Supervised | Support Vector Machine |

## Dataset

The script currently loads `phishing.csv`, removes the optional `Index` column and duplicate rows, and expects a `class` column with `-1` for phishing and `1` for legitimate records. The code header describes the Kaggle phishing dataset as approximately 11,054 samples. Use the dataset version that matches this schema.

## Run

Install the libraries used by the script:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Place `phishing.csv` beside the script and run the actual repository file:

```bash
python python_code_MLCS_Exp.5
```

The source file has no `.py` suffix; it contains Python code.

## Results documented for the experiment

| Model | Accuracy | F1 | ROC-AUC |
|---|---:|---:|---:|
| Random Forest | 0.9462 | 0.9447 | 0.9875 |
| Gradient Boosting | 0.9444 | 0.9432 | 0.9884 |
| SVM | 0.9393 | 0.9383 | 0.9820 |
| Decision Tree | 0.9171 | 0.9135 | 0.9219 |
| Logistic Regression | 0.9128 | 0.9110 | 0.9741 |
| K-Means | — | — | Silhouette: 0.1088 |

These figures are preserved from the original experiment documentation. Re-run the script and inspect the actual split and output before treating them as reproduced results. K-Means is a clustering method, so its silhouette score is not directly comparable to supervised classification metrics.

## Visual outputs

The script is designed to save seven visualisations: clustering/PCA and elbow analysis, cluster composition, accuracy/F1 comparison, ROC curves, confusion matrices, extended metric analysis, and Random Forest feature/learning curves.

## Limitations and responsible use

- Offline benchmark performance does not establish real-world detection performance.
- Check for duplicate or overlapping records across train and test splits.
- Evaluate false positives and false negatives, and validate on independently sourced data.
- Treat predictions as risk signals, not definitive proof that a URL is malicious.


## Related phishing-detection work

These repositories document related parts of the phishing and malicious-URL research work. They are separate academic experiments, not a claim of one shared production pipeline or identical datasets.

- [Phishing Dataset Preparation & Validation — Experiment 02](https://github.com/Smit2005chavan/mlcs-experiment-2)
- [Phishing URL Feature Engineering & Analysis — Experiment 04](https://github.com/Smit2005chavan/mlcs-experiment-4)
- [Phishing Detection Model Benchmark — Experiment 05](https://github.com/Smit2005chavan/mlcs-experiment-5)
- [Malicious URL Detection Pipeline — Experiment 07](https://github.com/Smit2005chavan/mlcs-experiment-7)
- [Phishing Website Detection — ML System Design](https://github.com/Smit2005chavan/phishing-detection-ml)

---

MLCS academic experiment by [Smit Chavan](https://github.com/Smit2005chavan).
