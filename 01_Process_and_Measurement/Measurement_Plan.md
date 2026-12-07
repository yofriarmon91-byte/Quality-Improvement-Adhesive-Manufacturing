
# MEASUREMENT PLAN
## Water-Based Polymer Adhesive Manufacturing

**Project:** Quality Improvement in Batch Adhesive Manufacturing  
**Document:** Measurement Plan  
**Version:** 0.1  
**Data classification:** Synthetic simulation design  
**Owner:** Quality Supervisor (simulated)

---

## 1. Purpose

This measurement plan defines how product quality, raw material characteristics, and manufacturing process variables will be measured and recorded.

The purpose is to ensure that the dataset used for statistical analysis represents measurable process behavior rather than inconsistent measurement practices.

No measurement specification in this document represents an actual Henkel product specification or internal test method.

## 2. Measurement Strategy

Measurements are divided into four categories:

1. Raw material characteristics.
2. Manufacturing process parameters.
3. In-process quality characteristics.
4. Finished-product quality characteristics.

The initial investigation focuses on finished-product viscosity as the primary response variable.

Other variables will be introduced progressively during subsequent project stages.

## 3. CTQ Measurement Matrix

| Variable | Category | Unit | Measurement method | Frequency |
|---|---|---|---|---|
| Final viscosity | Finished product | mPa.s | Rotational viscometer | Every batch |
| pH | Finished product | pH unit | Calibrated pH meter | Every batch |
| Solid content | Finished product | % | Gravimetric method | Every batch |
| Appearance | Finished product | Categorical | Visual inspection | Every batch |
| Bond strength | Functional performance | N or N/mm | Defined adhesion test | Selected batches |

The actual viscosity spindle, rotational speed, sample conditioning, and instrument configuration must be fixed in the detailed test procedure before generating the simulated dataset.

## 4. Raw Material Variables

| Variable | Unit | Purpose |
|---|---|---|
| Raw material lot ID | Text | Traceability |
| Supplier ID | Text | Supplier variation analysis |
| Incoming viscosity | mPa.s | Incoming material characterization |
| Incoming solid content | % | Composition consistency |
| Incoming pH | pH unit | Chemical condition |
| Material acceptance status | Pass/Fail | Incoming QC decision |

Additional raw material characteristics may be introduced when their technical relevance is established.

## 5. Manufacturing Process Variables

| Variable | Unit | Purpose |
|---|---|---|
| Mixing temperature | °C | Thermal process monitoring |
| Mixing time | min | Mixing duration |
| Mixing speed | rpm | Mixing intensity indicator |
| Batch size | kg | Production scale |
| Addition sequence | Categorical | Material charging sequence |
| Hold time | min | Time between process completion and testing |
| Equipment ID | Text | Equipment comparison |
| Shift | Categorical | Operational comparison |

These variables are candidate explanatory variables. Their causal influence must be evaluated rather than assumed.

## 6. Measurement Conditions

To improve measurement consistency:

- Samples must be collected using a defined sampling procedure.
- Sample identification must be linked to the batch ID.
- Sample conditioning temperature must be controlled.
- Instrument configuration must remain consistent.
- Calibration and verification records must be available.
- Measurement units and decimal precision must be standardized.
- Deviations from the test method must be recorded.
- Missing and invalid measurements must not be silently replaced.

For the synthetic study, the initial viscosity measurement protocol will assume a controlled sample temperature of 25 ± 0.5 °C.

This is a simulation assumption, not a Henkel testing specification.

## 7. Measurement System Analysis (MSA)

The measurement system will be evaluated before using the data for process capability and predictive modeling.

### 7.1 Continuous measurements

For viscosity and other continuous measurements, the proposed evaluation includes:

- Repeatability.
- Reproducibility.
- Resolution.
- Bias.
- Linearity, where relevant.
- Stability over time.

A crossed Gauge R&R design may be used when the same representative samples can be measured by multiple operators and repeated measurements are feasible.

### 7.2 Destructive or sample-consuming tests

For tests such as bond strength, a nested or alternative measurement study may be more appropriate depending on the test method.

### 7.3 Attribute measurements

Appearance inspection will require defined acceptance criteria and an agreement study between inspectors.

### 7.4 Acceptance criteria

MSA acceptance thresholds will be selected based on the measurement purpose, applicable quality standards, and project risk.

No MSA result is assumed before the study is conducted.

## 8. Data Integrity Rules

Every observation must contain:

- Unique Batch ID.
- Measurement timestamp.
- Variable name.
- Measured value.
- Unit.
- Equipment or instrument ID.
- Operator or inspector ID, where applicable.
- Test status.
- Deviation remarks, where applicable.

The following conditions must be investigated:

- Missing values.
- Duplicate batch records.
- Impossible or physically inconsistent values.
- Unit inconsistencies.
- Instrument calibration failures.
- Out-of-sequence measurements.
- Unexplained manual corrections.

Original observations must be preserved. Corrections must be traceable.

## 9. Data Structure

The project will use separate but linked datasets:

1. Batch master data.
2. Raw material inspection data.
3. Process parameter data.
4. Laboratory test results.
5. Quality disposition records.
6. Production and business impact records.

The Batch ID will be the primary linkage key.

This structure prevents uncontrolled duplication and allows the project to add new variables without redesigning the entire dataset.

## 10. Measurement Plan Approval

Before measurement data is used for process capability analysis, the Quality function must verify that:

- The test method is defined.
- Instrument verification is satisfactory.
- Sampling is representative.
- Measurement conditions are controlled.
- Data traceability is maintained.
- Measurement limitations are documented.

The simulated project will follow the same logic.

---

**Next deliverable:** Synthetic Dataset V1 and Data Quality Assessment.

**Disclaimer:** All process variables, measurement assumptions, and future datasets are independently designed for educational simulation. They do not represent actual Henkel specifications or production records.
