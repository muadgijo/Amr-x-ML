# Amr-x-ML
AMR-X: Antibiotic Resistance Prediction Pipeline

This repository contains a complete machine learning pipeline for predicting antimicrobial resistance (AMR) using microbiology susceptibility data.
The workflow includes:

Data upload and inspection

Transformation of wide-format microbiology tables into long-format ML data

Data cleaning and encoding

Organism name standardization

Train/validation/test splits

XGBoost model training with class imbalance handling

Optimal decision-threshold tuning

Inference with risk-zone stratification

Production-ready prediction function for backend integration

1. Project Overview

AMR-X predicts whether a given organism–antibiotic pair is likely to be resistant or non-resistant, based on historical susceptibility data.

Core attributes of the model:

Uses only scientifically valid predictors:
organism_code and antibiotic_code

Converts raw hospital-format susceptibility tables into ML-ready form

Provides a calibrated probability of resistance

Produces clinically interpretable risk zones

Designed for deployment in the AMR-X web platform

2. Pipeline Structure
Phase 0 — Dataset Upload and Inspection

Supports both Google Colab and local environments:

Detects execution environment automatically

Allows upload of custom CSV files

Displays dataset summary, column names, and sample rows

This design ensures full reproducibility for all team members.

Phase 1 — Transformation to Long Format

Most hospital microbiology datasets are “wide”, with one row per sample and many antibiotic columns.

This phase reshapes the data into a long format:

| organism | antibiotic | susceptibility |

Each original row expands into multiple rows (one per antibiotic), increasing the dataset to 71,865 observations.

Phase 2 — Data Cleaning and Encoding

This phase performs systematic preprocessing:

2.1 Susceptibility Cleaning

Converts susceptibility values to uppercase

Retains only the valid classes: S, I, R

Removes invalid or missing entries

2.2 Organism Cleanup

Strips whitespace

Removes invalid entries

2.3 Antibiotic Name Cleaning

Standardizes naming

Ensures uniformity across rows

2.4 Age/Gender Parsing

Extracts age and gender from strings such as “45/M”.

2.5 Label Encoding

Susceptibility is mapped as:

S → 1

I → 0

R → 2

2.6 Categorical Encoding

Organisms and antibiotics are converted into categorical codes used by the ML model.

2.7 Artifact Generation

Outputs:

AMR_X_ML_ready.csv

organism_map.csv

antibiotic_map.csv

2.9 Quality Checks

Includes:

Class imbalance evaluation

Pair frequency evaluation

Missing value inspection

Phase 2.5 — Organism Name Standardization (Critical Step)

Raw organism names often contain sample IDs, e.g.:

S597 Escherichia coli
S1284 E. coli


This phase:

Removes sample prefixes

Standardizes organism names (e.g., "E. coli" → "Escherichia coli")

Reduces organism categories from 4,427 to 9 true biological organisms

Re-encodes organism codes

Updates mapping files

This significantly improves scientific validity and model performance.

3. Phase 3 — Final Model Training
3.1 Data Splitting

The dataset is divided into three stratified subsets:

64% training

16% validation

20% testing

This ensures reliable generalization and unbiased performance evaluation.

3.2 Model Specification

The model is an XGBoost binary classifier with:

200 trees

Depth 6

Learning rate 0.1

Natural class balancing via scale_pos_weight

Log-loss evaluation metric

3.3 Threshold Tuning (Youden’s J Statistic)

Default threshold 0.5 is not optimal for imbalanced medical datasets.

The model computes an optimal threshold that balances:

Sensitivity (recall for resistant cases)

Specificity (recall for non-resistant cases)

Optimal threshold determined: 0.415

3.4 Model Performance

Validation Performance (threshold = 0.415):

Accuracy: 75.5%

Resistant recall: 73.4%

Test Set Performance:

Accuracy: 73.8%

Sensitivity: 70.6%

Specificity: 75.4%

Precision: 58.1%

Negative Predictive Value: 84.1%

ROC-AUC: 0.775

The model demonstrates moderate clinical performance.

3.5 Artifacts Produced

amr_model.pkl — trained XGBoost model

model_metadata.json — threshold, performance, dataset info

amr_confusion_matrix_final.png — visualization

4. Phase 4 — Inference with Clinical Risk Zones

The model outputs:

Binary prediction

Probability of resistance

Confidence score

Clinical risk category

Risk Zone Definitions
Risk Zone	Condition	Interpretation
Low Risk	P < 0.30	Antibiotic likely effective
Moderate Risk	0.30 ≤ P < 0.60	Use with caution
High Risk	P ≥ 0.60	High resistance probability

This stratification improves interpretability for clinicians and pharmacists.

Production-Ready Backend Function

A standalone Python module (amr_predict_production.py) is generated, containing:

Model loading

Mapping file loading

Prediction logic

Risk-zone classification

JSON-compatible output structure

This is directly usable inside a Flask or FastAPI backend.

5. Repository Structure
├── AMR_X_ML_ready.csv
├── AMR_Dataset_Cleaned_Preprocessed.csv
├── organism_map.csv
├── antibiotic_map.csv
├── amr_model.pkl
├── model_metadata.json
├── amr_predict_production.py
├── amr_confusion_matrix_final.png
├── notebook.ipynb
└── README.md

6. Advantages of This Pipeline

Fully reproducible end-to-end processing

Scientifically valid modeling choices

Handles class imbalance appropriately

Produces interpretable clinical outputs

Easily deployable in a web backend

Clean modular structure

7. Future Work

Potential extensions:

Incorporation of clinical metadata (comorbidities, infection history)

Spatiotemporal risk mapping across hospital wards or regions

Time-series resistance forecasting

Inclusion of additional organisms or antibiotics

Integration of Bayesian uncertainty estimation

8. License

Specify project license here (MIT, Apache 2.0, etc.)
