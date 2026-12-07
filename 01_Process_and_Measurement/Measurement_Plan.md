# Measurement Plan
## Multivariate Quality Monitoring and Process Fault Detection in Adhesive Manufacturing

**Document Version:** 2.0  
**Project:** Multivariate Quality Monitoring and Process Fault Detection  
**Process:** Simulated Water-Based Polymer Adhesive Manufacturing  
**Data Classification:** Synthetic / Educational

---

## 1. Purpose

This Measurement Plan defines the variables, measurement methods, sampling strategy, data integrity requirements, and measurement-system considerations for the project.

The purpose is to establish a consistent dataset suitable for:

- Univariate Statistical Process Control (SPC).
- Multivariate Statistical Process Control (MSPC).
- Principal Component Analysis (PCA).
- Hotelling T² and Squared Prediction Error (SPE/Q).
- Partial Least Squares Regression (PLSR).
- Random Forest and XGBoost modeling.
- Fault detection and engineering validation.

The measurement architecture must capture not only individual variable values but also relationships among raw material, process conditions, intermediate process behavior, and final product quality.

All measurement conditions and numerical values in this document are educational simulation assumptions. They are not validated specifications or actual Henkel manufacturing procedures.

## 2. Measurement Strategy

The project uses five measurement categories.

| Measurement Category | Purpose |
|---|---|
| Raw Material | Capture incoming material variability |
| Process | Record operating conditions |
| In-Process | Capture process behavior during manufacturing |
| Final Quality | Evaluate finished product characteristics |
| Operational | Maintain traceability and chronological sequence |

The measurement strategy follows a process-oriented approach.

Each observation must be traceable to its batch, production sequence, measurement time, and relevant equipment.

## 3. Critical Quality Attributes (CTQs)

The following variables are selected as simulated product-quality responses.

| CTQ | Unit | Measurement Method | Role |
|---|---|---|---|
| Final Viscosity | mPa·s | Rotational viscometer | Rheological quality |
| Final pH | pH | Calibrated pH meter | Chemical condition |
| Final Solids | % | Gravimetric method | Composition |
| Bond Strength | MPa | Universal Testing Machine | Adhesive performance |
| Appearance | Category | Visual inspection | Physical appearance |

The criticality and acceptance criteria of these attributes depend on the actual adhesive formulation and intended application
