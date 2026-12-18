# Machine Learning Milestones

Three beginner-friendly, independently runnable Jupyter notebooks covering the core machine learning workflow. The examples use real datasets, simple Python and scikit-learn models, and documented evaluation results.

| Milestone | Notebook | Methods / dataset |
|---|---|---|
| 1. Regression | [01_regression.ipynb](01_regression.ipynb) | Linear Regression; Tips and Diabetes; MAE, MSE, RMSE, R² |
| 2. Classification | [02_classification.ipynb](02_classification.ipynb) | Logistic Regression, KNN, Decision Tree, Random Forest, SVM, Naive Bayes; Iris and Wine |
| 3. Unsupervised Learning | [03_unsupervised_learning.ipynb](03_unsupervised_learning.ipynb) | K-Means, hierarchical clustering, PCA; Wine and Iris |

## Running the notebooks

Clone the repository, install the libraries, then start Jupyter from the repository root:

```bash
git clone https://github.com/viktoryamargaryan/ML-Milestones.git
cd ML-Milestones
pip install -r requirements.txt
jupyter notebook
```

Open any notebook and use **Run All**. The outputs included in the notebooks are generated from actual runs.

## Data sources

- Tips: [previous Waiter Tips Prediction project](https://github.com/viktoryamargaryan/Waiter-Tips-Prediction-), 244 restaurant bills; the original CSV is included.
- Diabetes, Iris, Wine: real datasets packaged with [scikit-learn](https://scikit-learn.org/stable/datasets/toy_dataset.html). No external download is necessary.

## Notes

These notebooks are educational examples, prepared with AI assistance and intended for review, practice and independent explanation. Fixed random seeds make results reproducible. Numbers can vary slightly with library versions. Model scores are illustrative, not production guarantees.
