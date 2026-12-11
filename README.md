# MLCS Experiment 5 — Phishing URL Detection: Model Comparison

A comparative machine-learning experiment evaluating one unsupervised clustering approach and five supervised classifiers for phishing URL detection.

**Course:** Machine Learning for Cyber Security · KJSSE · AI & DS · Sem VI

## Objective

Compare selected machine-learning approaches on a prepared phishing-website dataset and examine their classification performance and visual outputs.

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

- **Source:** [Kaggle Phishing Website Dataset](https://www.kaggle.com/datasets/eswarchandt/phishing-website-detector)
- **Samples:** 5,849 after the cleaning step described for Experiment 4
- **Features:** 30 URL/website-related features
- **Labels:** 0 = phishing, 1 = legitimate
- **Input file expected by the script:** `phishing.csv`

Use the matching cleaned dataset from the experiment sequence; different dataset versions or preprocessing may produce different results.

## Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python Exp5_Phishing_ML_Comparison.py
```

Place `phishing.csv` beside the script before execution.

## Results reported by the original experiment

| Model | Accuracy | F1 | ROC-AUC |
|---|---:|---:|---:|
| Random Forest | 0.9462 | 0.9447 | 0.9875 |
| Gradient Boosting | 0.9444 | 0.9432 | 0.9884 |
| SVM | 0.9393 | 0.9383 | 0.9820 |
| Decision Tree | 0.9171 | 0.9135 | 0.9219 |
| Logistic Regression | 0.9128 | 0.9110 | 0.9741 |
| K-Means | — | — | Silhouette: 0.1088 |

These are the figures documented for this experiment. Reproduce the evaluation and inspect the split, class labels, and preprocessing before drawing conclusions or comparing with other work. K-Means is a clustering method, so supervised classification metrics are not directly interchangeable with its silhouette score.

## Visual outputs

The project documents seven generated visualisations: clustering/PCA and elbow analysis, cluster composition, accuracy/F1 comparison, ROC curves, confusion matrices, extended metric analysis, and Random Forest feature/learning curves. Check the generated files and script for the exact output names.

## Additional analysis

The original report includes a six-group phishing URL subtype analysis. Treat subgroup conclusions as specific to the dataset and grouping method used in this experiment.

## Limitations and responsible use

- A benchmark dataset does not represent all current phishing campaigns.
- High offline scores do not establish real-world detection performance.
- Avoid treating model confidence as proof that a URL is safe or malicious.
- Evaluate false positives and false negatives, and validate on temporally or externally separated data where possible.

---

MLCS academic experiment by [Smit Chavan](https://github.com/Smit2005chavan).
