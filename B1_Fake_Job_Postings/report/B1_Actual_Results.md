# B1 — Detecting Fraudulent Job Postings: Verified Results

**Student:** Syed Muhammad Umer  
**Roll No.:** 70177813  
**Program:** BS Robotics & Artificial Intelligence  
**Seed:** 42

## Dataset

- Supplied file: `fake_job_postings(1).csv`
- Rows after deduplication: 17,880
- Fraudulent postings: 866 (4.84%)
- Legitimate postings: 17,014
- Stratified split: 12,516 train / 2,682 validation / 2,682 test

Text fields (title, company profile, description, requirements, benefits) were concatenated. Text length and word count were added. Numeric imputation/scaling, categorical one-hot encoding, and TF-IDF vocabulary were fitted on the training partition only.

## Test-set model comparison

Thresholds were selected by maximizing fraud-class F1 on validation data, then applied unchanged to test data.

| Model | Threshold | Accuracy | Fraud precision | Fraud recall | Fraud F1 | PR-AUC | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Linear SVM | 0.041482 (decision score) | 0.988441 | 0.883721 | 0.876923 | 0.880309 | 0.9439 | 0.9880 |
| Logistic Regression | 0.730804 | 0.984713 | 0.873950 | 0.800000 | 0.835341 | 0.9257 | 0.9890 |
| Random Forest | 0.378400 | 0.980611 | 0.842105 | 0.738462 | 0.786885 | 0.8784 | 0.9881 |

Best model: **Linear SVM**.

Linear SVM confusion matrix (rows = actual [legitimate, fraudulent], columns = predicted [legitimate, fraudulent]):

```text
[[2537, 15],
 [  16,114]]
```

## Feature-set ablation

Logistic Regression, same held-out test partition; each threshold independently selected on validation data.

| Feature set | Accuracy | Fraud precision | Fraud recall | Fraud F1 | PR-AUC | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Structured only | 0.9243 | 0.3460 | 0.6308 | 0.4469 | 0.4790 | 0.9098 |
| Text only | 0.9858 | 0.8651 | 0.8385 | 0.8516 | 0.9205 | 0.9902 |
| Combined | 0.9847 | 0.8739 | 0.8000 | 0.8353 | 0.9257 | 0.9890 |

## Interpretation and caveats

The Linear SVM gave the strongest fraud F1 in the three-model comparison. Text-only features substantially outperformed structured-only metadata in the Logistic Regression ablation. The combined representation slightly improved precision and PR-AUC over text-only but had lower recall and F1 in this run.

The Linear SVM threshold is a decision-function score, not a probability. The dataset is imbalanced, so accuracy alone is not an adequate measure. The result is a single stratified random split and should not be interpreted as proof of real-world fraud detection performance.

## Reproducibility

Install the packages in the repository's `requirements.txt`, place the supplied CSV at `data/fake_job_postings.csv`, and run the B1 notebook from top to bottom with a fresh kernel. Do not commit the dataset.