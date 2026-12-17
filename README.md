
# Diabetes Classification: Random Forest vs XGBoost

## 1. Project Overview

This project builds and evaluates binary classification models
to predict diabetes using patient data from an Excel workbook.

Models:
- Random Forest
- XGBoost

The pipeline includes:
- Excel data loading
- Automatic header detection
- Data cleaning and standardisation
- Missing-value handling
- Exploratory data inspection
- Stratified train/test splitting
- Hyperparameter tuning using cross-validation
- Model comparison
- Overfitting checks
- XGBoost early stopping
- Random Forest tree-count validation
- Confusion matrices
- ROC curves
- Classification reports
- Feature importance
- Optional SHAP explanations
- Data-driven model analysis

## 2. Requirements

Recommended Python version: Python 3.11 or a compatible
version supported by the pinned packages.

Install the dependencies:

    pip install -r requirements.txt

## 3. Input File

Place the original workbook in the project directory:

    MLNN_assignment_data_2026A.xlsx

The script detects the header row automatically.

Expected fields:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age
- Outcome

The target is converted to binary:
- 0 = Non-diabetic
- 1 = Diabetic

## 4. Run the Project

Run the entire pipeline with:

    python diabetes_pipeline.py

To specify a different workbook:

    python diabetes_pipeline.py --input path/to/data.xlsx

The random seed is fixed at 42 for reproducibility.

## 5. Experimental Design

Train/test splits:
- 80:20
- 70:30

Missing-value strategies:
- Median imputation
- Median imputation with missing indicators
- Native missing-value handling

Models:
- Random Forest
- XGBoost

Cross-validation:
- 5-fold StratifiedKFold
- Hyperparameter tuning uses Average Precision.

XGBoost:
- Log-loss monitoring
- Early stopping based on validation loss

Random Forest:
- Validation Average Precision against number of trees

## 6. Evaluation Metrics

The pipeline reports:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision

Recall for the diabetic class is especially important
because false negatives may represent missed diabetic cases.

## 7. Output Files

### results/cleaned_data.csv

Cleaned dataset with impossible-value review flags.

### results/data_inspection.txt

Dataset inspection and cleaning summary.

### results/model_comparison.csv

Untuned and tuned model comparison, including:
- Training scores
- Validation scores
- Test scores
- Cross-validation score
- Best parameters

### results/plots/

Training and validation diagnostic plots:
- XGBoost training and validation loss
- Random Forest validation score versus number of trees

### results/final_evaluation/figures/

- Confusion matrices
- ROC curves
- Classification report figures

### results/final_evaluation/feature_importance/

Feature importance plots and CSV files for both models.

### results/final_evaluation/shap/

SHAP summary and feature importance plots when SHAP is available.

### results/final_evaluation/best_model_final_metrics.csv

Final held-out test metrics and error counts.

### results/final_evaluation/data_driven_analysis.txt

Automatically generated analysis based on actual model results.

## 8. Reproducibility

The random seed is fixed at 42.

Stratified splitting and stratified cross-validation preserve
class proportions as far as possible.

The held-out test data must not be used for hyperparameter
selection or early stopping.

## 9. Important Medical Limitation

This is an educational machine-learning project.

The model is not a medical diagnostic device and must not
be used to diagnose or rule out diabetes.

Clinical validation, independent testing, calibration,
threshold selection and professional review would be
required before any real-world use.
