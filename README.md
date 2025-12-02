# Machine Learning Case Study Analysis: Predicting Hospital Readmissions Using the MIMIC-III Dataset

This repository contains my graduate-level case study analyzing an end-to-end machine learning workflow for **30-day hospital readmission prediction** using the **MIMIC-III** clinical dataset and the **RETAIN** model for interpretable deep learning in healthcare.

The goal of this project is **not** to re-implement the full production system, but to:
- Document the **full ML lifecycle** from a published case study.
- Critically evaluate the **data, model, validation, ethics, and deployment** choices.
- Reflect on how the project aligns with **modern ML / MLOps best practices**.
- Capture **lessons learned** for future real-world healthcare ML projects.

> ⚠️ Note: The clinical dataset (MIMIC-III) is not included in this repository due to access and privacy requirements. Interested users must request access directly from PhysioNet.

---

## 1. Project Overview

Unplanned hospital readmissions are a major challenge for healthcare systems, affecting:
- **Patient outcomes** (higher risk and complications),
- **Hospital performance** (quality metrics, penalties),
- **Costs** (readmissions are expensive).

This repository reviews and reflects on a published ML solution that:
- Uses **longitudinal ICU data** from MIMIC-III,
- Compares several models (Logistic Regression, Random Forest, Gradient Boosting, LSTM),
- Highlights **RETAIN**, an interpretable reverse-time attention model for EHR data,
- Evaluates performance and addresses ethical considerations such as **fairness** and **privacy**.

The full written report is available in:

- [`report/ML_Case_Study_Hospital_Readmissions.pdf`](report/ML_Case_Study_Hospital_Readmissions.pdf)

---

## 2. Contents of This Repository

- `report/`
  - **Final case-study paper** summarizing:
    - Data preprocessing and feature engineering  
    - Model selection and justification  
    - Validation strategy & metrics  
    - Ethical safeguards (privacy, bias, interpretability)  
    - Post-deployment & monitoring plan  
    - Critical reflection vs. current best practices
- `references/`
  - Original **RETAIN** paper (NIPS 2016) in PDF.
  - Space for additional papers or notes.
- `notebooks/`
  - Placeholder for future **exploratory data analysis** or **modeling prototypes** (no PHI).
- `src/`
  - Placeholder for future Python scripts (preprocessing pipelines, model training code, etc.).

---

## 3. Key Technical Themes

### 3.1 Data Preprocessing

The case study highlights the challenges of working with ICU EHR data:

- Noisy, sparse, heterogeneous time-series.
- Steps include:
  - Handling missingness (median imputation, forward-fill for vitals, removing highly-missing features),
  - One-hot encoding of categorical variables (diagnoses, admission type, demographics),
  - Normalization/min–max scaling for continuous features,
  - Aggregation of vitals into clinically meaningful **time windows** (e.g., first 24 hours),
  - Simple oversampling for **class imbalance** in readmission labels.

The report also critiques this pipeline and suggests enhancements like **SMOTE**, **class-weighted loss**, and more robust imputation.

### 3.2 Model Choice

Models compared include:

- Logistic Regression (baseline),
- Random Forest,
- Gradient Boosting Machines,
- Recurrent Neural Networks with **LSTM**,
- RETAIN (reverse-time attention model for interpretable EHR predictions).

The analysis emphasizes:
- Starting with **simple baselines**,
- Only adding deep models when justified by temporal structure,
- Balancing **accuracy** and **interpretability**, especially in clinical settings.

---

## 4. Validation, Metrics, and MLOps Perspective

The case study uses:

- Train/validation/test split (70/10/20),
- **5-fold cross-validation** on the training set,
- **Early stopping** for deep models,
- Metrics: **AUC-ROC**, Precision, Recall, F1-score.

From an MLOps viewpoint, the report discusses:

- The need for **drift monitoring** beyond static validation,
- Planning for **annual retraining** and performance checks,
- Importance of **continuous fairness monitoring** across demographic groups.

---

## 5. Ethical and Governance Considerations

Key ethical safeguards discussed in the report:

- HIPAA-compliant **de-identification** of patient data,
- Basic fairness checks (performance across age, gender, insurance groups),
- Use of **SHAP** values to improve interpretability and clinician trust,
- Limitations: lack of long-term fairness tracking, counterfactual fairness tests, and clinician-in-the-loop evaluation.

The reflection section connects these to modern **responsible AI** practices.

---

## 6. How to Use This Repository

This repo is intended as a **portfolio artifact** and a **learning resource**:

- For **students & practitioners**:
  - Read the `report/` to see how to structure a **case-study analysis** of an ML system.
  - Use the outline as a template for your own ML project documentation.
- For **future development**:
  - Add Jupyter notebooks in `notebooks/` with:
    - Toy experiments,
    - Synthetic or public non-PHI datasets mimicking the pipeline.
  - Implement modular code in `src/` (e.g., `preprocessing.py`, `models.py`, `evaluation.py`).

> Note: Real MIMIC-III data must be requested directly from PhysioNet and must **never** be uploaded to GitHub.

---

## 7. References

The analysis is based on the following key sources:

- Choi, E., Bahadori, M. T., Sun, J., Kulas, J., Schuetz, A., & Stewart, W. F. (2016). **RETAIN: An interpretable predictive model for healthcare using reverse time attention mechanisms.** *Advances in Neural Information Processing Systems (NeurIPS)*, 3504–3512.  
- Johnson, A. E. W., Pollard, T. J., Shen, L., Lehman, L. H., Feng, M., Ghassemi, M., Moody, B., Szolovits, P., Celi, L. A., & Mark, R. G. (2016). **MIMIC-III, a freely accessible critical care database.** *Scientific Data, 3*(160035).

For more details, see the full report in `report/`.

---
