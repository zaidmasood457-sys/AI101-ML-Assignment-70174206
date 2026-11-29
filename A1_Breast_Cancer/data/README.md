# A1 data — Breast Cancer Wisconsin (Diagnostic)

No download is needed: the notebook loads the data with

```python
from sklearn.datasets import load_breast_cancer
raw = load_breast_cancer(as_frame=True)
```

This is the same data as UCI ML Repository id 17 (569 samples × 30 features, 212 malignant / 357 benign),
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic — licence CC BY 4.0.
Note: scikit-learn codes 0 = malignant, 1 = benign; the notebook re-codes the target so that malignant = 1.
