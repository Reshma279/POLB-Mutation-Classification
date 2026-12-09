# Project overview

**Title:** Machine Learning Based Classification of POLB Gene Mutations with SHAP-Based Interpretability

**Goal:** Compare supervised classifiers using 14 SNP-derived features and explore which features influence model predictions.

**Dataset supplied with the project:** 813 labeled records; 14 predictor columns and a `class` target.

**Workflow:** CSV validation → stratified train/test split → model training → held-out metrics → bootstrap resampling → optional SHAP explanations → predictions for an unlabeled demo CSV.

**Models:** Logistic Regression, Weighted Logistic Regression, Random Forest, Weighted Random Forest, MLP, SVM, and XGBoost (if the package is installed).

**Limitations:** This is an academic prototype. Model scores depend on the supplied dataset and split; bootstrap resampling of held-out predictions does not provide external validation. The output is not suitable for medical diagnosis or treatment decisions.
