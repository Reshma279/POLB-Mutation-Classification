# POLB Mutation Classification with Explainable Machine Learning

A research/portfolio project that compares machine-learning classifiers on SNP-derived features for classifying POLB gene mutation records. It combines model evaluation, bootstrap resampling, and SHAP-based feature-importance analysis.

> **Important:** This is an academic prototype, not a medical device or clinical diagnostic tool. Predictions must not be used to diagnose cancer, make treatment decisions, or replace expert genetic interpretation.

## Project highlights

- Uses a tabular dataset with **813 records**, **14 input features**, and a binary target column named `class`.
- Compares Logistic Regression, Weighted Logistic Regression, Random Forest, Weighted Random Forest, MLP, SVM, and (when installed) XGBoost.
- Uses a stratified 80/20 train/test split with a fixed random seed.
- Reports accuracy, precision, recall, specificity, F1-score, and ROC-AUC on the held-out test set.
- Runs bootstrap resampling over held-out predictions to summarize metric stability.
- Saves a fitted model artifact and optionally generates a SHAP feature-importance plot.
- Includes a small unlabeled CSV for demonstrating the prediction workflow.

## Repository structure

```text
POLB-Mutation-Classification/
├── data/
│   ├── Datanew_feat_select.csv
│   └── unknown_snps_demo.csv
├── notebooks/
├── results/                 # generated outputs appear here
├── src/
│   ├── train_evaluate.py
│   └── predict_unknown.py
├── .gitignore
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or newer recommended
- pip
- Internet access for installing dependencies

## Setup

### Windows (PowerShell or Command Prompt)

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run model training and evaluation

Run these commands from the repository's root folder:

```bash
python src/train_evaluate.py
```

This writes:
- `results/model_comparison.csv` — model metrics on the held-out test set and bootstrap averages.
- `models/best_model.joblib` — the best model selected by held-out F1-score.
- `results/shap_feature_importance.png` — SHAP bar plot, if SHAP explanation succeeds.

To skip SHAP (faster, useful if optional SHAP dependencies have issues):

```bash
python src/train_evaluate.py --skip-shap
```

Optional bootstrap settings:

```bash
python src/train_evaluate.py --bootstrap-iterations 100 --bootstrap-sample-size 30
```

## Predict the demo records

Train the model first, then run:

```bash
python src/predict_unknown.py
```

Predictions are written to `results/unknown_snp_predictions.csv`. The input file must contain exactly the same 14 feature columns as the training dataset, though column order does not matter.

## Feature and target data

The training CSV includes the following feature columns:

`PP`, `SIFTR`, `Polyphen2R`, `Poly1hen2P`, `PROVEANR`, `PROVEANP`, `CADDS`, `CADDR`, `CADDP`, `fathmmS`, `fathmmR`, `fathmmP`, `phyloP`, `phyloPR`

The target column is `class`. This repository preserves the feature names from the supplied project dataset. Consult the original project report for the dataset's biological interpretation and provenance.

## Method overview

1. Load and validate the labeled CSV.
2. Split data using stratified sampling.
3. Fit models on the training split; scale features within pipelines for scale-sensitive classifiers.
4. Evaluate predictions on the held-out test split.
5. Bootstrap the held-out predictions to summarize metric variability.
6. Select the model with the highest held-out F1-score and save it.
7. Optionally compute SHAP explanations for the selected model.
8. Apply the saved model to the unlabeled demo CSV.

## Reproducibility and interpretation notes

- Random seeds are fixed for the split and model definitions.
- Bootstrap metrics summarize resampling of the same held-out predictions; they are not a substitute for external validation.
- Model selection uses the same held-out test set reported for performance, so the displayed best-model score may be optimistic after selection. A future improvement would use cross-validation or a separate validation set for model selection and reserve a final untouched test set.
- The `class_1_probability` output is a model score, not a calibrated clinical probability.
- No claim of clinical validity or generalization to real-world patients is made.

## Skills demonstrated

Python, pandas, NumPy, scikit-learn, XGBoost, model evaluation, stratified sampling, bootstrap resampling, SHAP explainability, CSV data processing, and reproducible ML workflows.

## Suggested resume bullet

**POLB Mutation Classification with Explainable ML** — Built a Python machine-learning workflow to compare seven classifiers on SNP-derived POLB mutation features; evaluated performance using precision, recall, specificity, F1-score and bootstrap resampling, with SHAP-based feature-importance analysis.

Only include tools/features you can explain and demonstrate during an interview.

## Data and attribution

The dataset files were supplied as part of the project materials. Before making this repository public, confirm that you have permission to redistribute both CSV files and add the dataset's original source/citation or license if required. The accompanying project report should not be uploaded publicly unless you have permission to share it and have removed any personal or institutional details that should remain private.
