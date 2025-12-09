# AMR-X: Antibiotic Resistance Prediction System  
### Machine Learning Pipeline for Clinical Decision Support

This repository contains the full data preparation, modeling, validation, and inference pipeline for **AMR-X**, a machine-learning–driven system designed to predict antibiotic resistance patterns using microbiology susceptibility data.

The goal of AMR-X is to support clinicians, pharmacists, and surveillance programs by providing probabilistic resistance estimates, risk classifications, and organism–antibiotic response insights.

---

## 1. Overview

AMR-X predicts whether a microorganism will be resistant or non-resistant to a specific antibiotic using:

- Organism identity  
- Antibiotic identity  
- Historical susceptibility results  

The model uses **XGBoost**, trained through a structured ML pipeline including:

1. Data ingestion  
2. Cleaning and transformation (long-format conversion of AST results)  
3. Organism name standardization  
4. Categorical encoding  
5. Class imbalance handling  
6. Train/validation/test split  
7. Threshold optimization (Youden’s J)  
8. Final model evaluation and deployment preparation  

---

## 2. Repository Structure

```
AMR-X/
│
├── Phase_0_2_Preprocessing.ipynb      # Data preparation, cleaning, encoding
├── Phase_3_Model_Training.ipynb       # ML training with validation/test split
├── Phase_4_Inference.ipynb            # Production inference and risk analysis
│
├── amr_model.pkl                      # Trained XGBoost model
├── model_metadata.json                # Metadata for inference
├── organism_map.csv                   # Organism→code mapping
├── antibiotic_map.csv                 # Antibiotic→code mapping
├── amr_predict_production.py          # Backend-ready prediction function
│
└── README.md                          # Project documentation
```

---

## 3. Dataset Description

The original dataset contains:

- Microbiological isolates  
- Antibiotic susceptibility results (S/I/R)  
- Patient metadata (age, gender, comorbidities)  

### After preprocessing:

- 67,929 rows (each representing a unique organism–antibiotic test)  
- 9 standardized organism classes  
- 15 antibiotic agents  
- Binary classification target:
  - 0 = Non-Resistant (S/I)  
  - 1 = Resistant (R)  

Intermediate isolates were grouped with Susceptible to ensure model stability.

---

## 4. Preprocessing Pipeline (Phase 0–2)

### Key steps:

1. **CSV ingestion (local or Colab upload)**  
2. **Transformation to long-format**  
   Converts wide S/I/R columns into a tidy structure.  
3. **Susceptibility cleaning**  
   Standardizes heterogeneous labels (S, R, s, r, Intermediate, etc.)  
4. **Organism name standardization (critical step)**  
   Removes sample identifiers (e.g., “S597 Escherichia coli” → “Escherichia coli”).  
5. **Categorical encoding** for organisms and antibiotics.  
6. **Quality checks**  
   Includes class imbalance, rare pairs, and missing values.  
7. **Saving outputs**  
   - `AMR_X_ML_ready.csv`  
   - `organism_map.csv`  
   - `antibiotic_map.csv`  

The preprocessing phase ensures that the dataset becomes scientifically valid and suitable for ML training.

---

## 5. Model Training Pipeline (Phase 3)

### Model architecture:
- **XGBoost binary classifier**
- Features:
  - `organism_code`
  - `antibiotic_code`

### Split:
- 64% training  
- 16% validation (for threshold tuning)  
- 20% test (final evaluation)

### Threshold Optimization:
- Uses **Youden’s J statistic** to maximize:
  
  Sensitivity + Specificity − 1

Final optimal threshold: **0.415**

---

## 6. Model Performance

### Test Set Results

- Accuracy: **73.8%**  
- Sensitivity (Resistant recall): **70.6%**  
- Specificity: **75.4%**  
- Precision (PPV): **58.1%**  
- Negative Predictive Value: **84.1%**  
- ROC-AUC: **0.775**

The model is suitable for **decision support**, not standalone clinical diagnosis.

---

## 7. Risk Zone Classification (Phase 4)

Predicted resistant probabilities are mapped into three clinical risk zones:

| Risk Zone       | Probability Range | Interpretation |
|-----------------|------------------|----------------|
| Low Risk        | P < 0.30         | Antibiotic likely effective |
| Moderate Risk   | 0.30 ≤ P < 0.60  | Mixed susceptibility; caution advised |
| High Risk       | P ≥ 0.60         | Likely resistant; avoid as first-line |

Results include:

- Prediction label  
- Probability of resistance  
- Risk zone  
- Interpretation message  
- Model confidence  

This module supports clinical UI/UX integration.

---

## 8. Deployment (Production Function)

The repository includes:

`amr_predict_production.py`

This file loads:

- The trained model (`amr_model.pkl`)  
- Threshold (`model_metadata.json`)  
- Organism/antibiotic mapping tables  

It exposes:

```
predict_amr(organism, antibiotic)
```

Which returns a JSON-friendly dictionary for backend/REST API usage.

---

## 9. Limitations

- Model depends entirely on historical AST data distribution.  
- Rare organism–antibiotic pairs may reduce accuracy.  
- Cannot generalize to organisms or antibiotics not present in the training set.  
- Does not incorporate genomic features or patient-specific clinical variables.  

---

## 10. Future Work

- Integration of genomic markers for AMR prediction  
- Time-aware resistance trend modeling  
- Explainability enhancements (SHAP)  
- Integration with a clinical dashboard  
- Geospatial AMR heat-mapping for Kerala districts  

---

## 11. Citation

If using AMR-X for research or academic work, please cite this repository:

```
AMR-X: Machine Learning–based Antibiotic Resistance Prediction System.
Developed 2025.
```

---

## 12. License

This project is released for academic and research purposes.  
Commercial usage requires permission from the author.

