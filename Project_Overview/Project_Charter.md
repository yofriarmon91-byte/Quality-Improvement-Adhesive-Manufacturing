# Project Charter
## Multivariate Quality Monitoring and Process Fault Detection in Adhesive Manufacturing

**Project Type:** Quality Engineering / Statistical Process Monitoring / Process Analytics  
**Industry:** Water-Based Polymer Adhesive Manufacturing  
**Project Status:** Portfolio Development – Synthetic Data Simulation  
**Version:** 2.0

---

## 1. Project Background

Manufacturing quality is influenced by interactions among raw material properties, process parameters, equipment conditions, and environmental factors.

Conventional quality monitoring often relies on individual process variables and product characteristics using univariate Statistical Process Control (SPC).

Although univariate SPC is useful for detecting individual variable deviations, it may not adequately identify abnormal relationships among multiple variables.

A process can exhibit an abnormal multivariate condition even when individual variables remain within their respective control limits.

Examples include:

- A combination of mixing temperature and mixing speed that produces an abnormal process condition.
- A change in the correlation between mixing torque and process temperature.
- A raw material variation that interacts with mixing time and affects final viscosity.
- A shift in the overall process covariance structure without a clear individual variable excursion.

Therefore, this project proposes an integrated monitoring framework combining conventional SPC, Multivariate Statistical Process Control (MSPC), predictive modeling, and engineering validation.

The project uses a simulated water-based polymer adhesive manufacturing process. All process conditions, specifications, and datasets are educational assumptions and do not represent actual Henkel production data or any specific commercial adhesive formulation.

## 2. Problem Statement

A monitoring system based exclusively on individual variables may fail to identify:

1. Joint deviations involving multiple process variables.
2. Changes in correlations among process variables.
3. Interaction effects between raw material properties and operating conditions.
4. Abnormal multivariate patterns that remain individually within control limits.
5. Process deviations that precede measurable deterioration in final product quality.

The project will investigate whether an integrated multivariate monitoring framework can improve detection and diagnosis of simulated process abnormalities compared with univariate monitoring alone.

## 3. Project Objectives

The primary objective is to develop and evaluate an integrated process-quality monitoring framework.

Specific objectives:

1. Establish a univariate SPC baseline for selected process and product variables.
2. Investigate correlations, covariance structure, and interactions among process variables.
3. Develop PCA-based monitoring using Hotelling T² and Squared Prediction Error (SPE/Q).
4. Develop a PLS-based model to relate process conditions to product quality.
5. Compare linear and nonlinear predictive approaches, including PLS, Random Forest, and XGBoost.
6. Evaluate the detection performance of the monitoring framework under different simulated fault conditions.
7. Develop a structured diagnostic and engineering-validation workflow.
8. Translate analytical findings into practical quality-engineering decisions.

## 4. Project Scope

### Included

- Simulated water-based polymer adhesive manufacturing process.
- Raw material, process, in-process, and final product variables.
- Measurement-system considerations.
- Univariate SPC.
- Exploratory multivariate analysis.
- PCA-based MSPC.
- Hotelling T² and SPE/Q monitoring.
- PLS regression for process-to-quality prediction.
- Machine learning comparison.
- Fault detection and diagnostic contribution analysis.
- Engineering interpretation and validation recommendations.
- Control and monitoring recommendations.

### Excluded

- Actual Henkel confidential manufacturing data.
- Actual commercial adhesive formulation.
- Production-line implementation.
- Validated product specifications.
- Direct modification of manufacturing parameters.
- Claims of regulatory or customer qualification.
- Claims that statistical correlation proves physical causation.

## 5. Process Overview

The simulated process represents a generic water-based polymer adhesive manufacturing operation.

The simplified process flow is:

1. Raw material receiving and inspection.
2. Raw material preparation.
3. Batch charging.
4. Mixing and homogenization.
5. Process monitoring.
6. Final quality testing.
7. Batch quality evaluation.

The project will examine the relationships between raw material characteristics, process conditions, intermediate process behavior, and final product quality.

## 6. Critical Quality Attributes (CTQs)

| CTQ | Measurement | Purpose |
|---|---|---|
| Viscosity | mPa·s | Flow and application behavior |
| pH | pH unit | Chemical condition and stability |
| Solids content | % | Composition consistency |
| Bond strength | MPa | Adhesive performance |
| Appearance | Categorical | Visual product consistency |

These variables are selected for educational modeling purposes. Their actual criticality depends on the adhesive chemistry and intended application.

## 7. Analytical Framework

The project will use a layered monitoring architecture.

### Layer 1 – Measurement Integrity

- Measurement procedure review.
- Repeatability and reproducibility considerations.
- Data consistency and traceability.
- Identification of measurement noise and missing data.

### Layer 2 – Univariate Monitoring

- Individual control charts.
- Process distribution assessment.
- Individual CTQ monitoring.
- Identification of isolated variable deviations.

### Layer 3 – Multivariate Process Monitoring

- Correlation and covariance analysis.
- Principal Component Analysis (PCA).
- Hotelling T² monitoring.
- Squared Prediction Error (SPE/Q) monitoring.
- Contribution analysis for abnormal observations.

### Layer 4 – Predictive Quality Modeling

- Partial Least Squares Regression (PLSR).
- Random Forest Regression.
- XGBoost Regression.
- Model comparison and validation.

### Layer 5 – Engineering Validation

- Physical and chemical interpretation.
- Investigation of suspected process mechanisms.
- DOE recommendations for confirming interactions.
- Evaluation of corrective-action effectiveness.

## 8. Key Performance Indicators

The monitoring framework will be evaluated using:

**Detection performance**
- Detection rate.
- False alarm rate.
- Precision.
- Recall.
- F1-score.

**Predictive performance**
- RMSE.
- MAE.
- R².
- Cross-validation performance.
- Independent test performance.

**Monitoring performance**
- Hotelling T² signals.
- SPE/Q signals.
- Detection of correlation changes.
- Detection of joint deviations.
- Diagnostic contribution consistency.

These metrics will be evaluated against known simulated fault scenarios. Performance on synthetic data must not be interpreted as evidence of real production performance.

## 9. Project Deliverables

1. Project Charter.
2. Process and Measurement Plan.
3. Data Dictionary.
4. Process Mechanism Documentation.
5. Synthetic Manufacturing Dataset.
6. Baseline Univariate SPC Analysis.
7. Multivariate PCA Monitoring.
8. Hotelling T² and SPE/Q Evaluation.
9. PLS and Machine Learning Models.
10. Fault Detection and Diagnostic Report.
11. Engineering Validation Recommendations.
12. Final Quality Monitoring Framework.

## 10. Project Limitations

This project uses simulated data to demonstrate analytical methods.

The simulation includes predefined relationships and abnormal process scenarios. Consequently, the results demonstrate methodological capability rather than verified industrial performance.

The following limitations must be acknowledged:

- Simulated relationships may not fully represent actual adhesive chemistry.
- Statistical signals do not independently establish root causes.
- Contribution analysis identifies variables associated with a signal, not causal responsibility.
- Predictive performance depends on the simulated data-generating process.
- Real implementation requires actual measurement-system validation, process knowledge, and production data.

## 11. Expected Outcome

The expected outcome is an integrated monitoring framework that demonstrates how univariate and multivariate methods can complement each other.

The framework should identify abnormal process behavior, investigate relationships among variables, predict potential quality deterioration, and support engineering validation.

The final objective is not simply to produce a highly accurate prediction model, but to demonstrate a structured approach to manufacturing process-quality monitoring and technical decision-making.

---

**Project Owner:** Portfolio Developer  
**Document Version:** 2.0  
**Data Classification:** Synthetic / Educational
