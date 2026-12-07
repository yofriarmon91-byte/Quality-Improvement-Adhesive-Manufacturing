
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
##  Measurement Procedure — Simulation Assumptions

**Important note:** The following test conditions are defined exclusively for this independent synthetic portfolio project. They are illustrative assumptions and do not represent Henkel's internal test procedures, product specifications, or validated laboratory methods.

### A. Viscosity Measurement

| Parameter | Simulation Setting |
|---|---|
| Instrument | Brookfield-type rotational viscometer |
| Viscometer configuration | RV |
| Spindle | RV No. 4 (initial assumption) |
| Rotational speed | 20 RPM |
| Sample temperature | 25 ± 0.5 °C |
| Sample volume | 500 mL |
| Conditioning time | 30 minutes |
| Reading time | After 60 seconds of rotation |
| Replicates | 3 measurements |
| Reporting unit | mPa·s |

**Measurement procedure:**
1. Collect a representative adhesive sample from the batch.
2. Transfer 500 mL into the designated measurement container.
3. Condition the sample at 25 ± 0.5 °C for 30 minutes.
4. Attach the specified spindle and set the viscometer to 20 RPM.
5. Ensure the spindle is correctly immersed and centered.
6. Record viscosity after 60 seconds of rotation.
7. Repeat the measurement three times using the defined sampling procedure.
8. Calculate the average and standard deviation.

The spindle and rotational speed are provisional simulation settings. In actual laboratory testing, the spindle-speed combination must be verified against the instrument's acceptable torque range. The instrument model, container geometry, spindle, RPM, and measurement time must be documented.

### B. Bond Strength Measurement

**Test method:** Single-lap shear test using rigid PVC adherends.

| Parameter | Simulation Setting |
|---|---|
| Test instrument | Universal Testing Machine (UTM) |
| Substrate | Rigid PVC |
| Specimen dimensions | 25 × 100 mm |
| Bond overlap | 25 × 12.5 mm |
| Curing time | 7 days |
| Curing temperature | 23 ± 2 °C |
| Relative humidity | 50 ± 5% RH |
| Crosshead speed | 5 mm/min |
| Replicates | 3 specimens per batch |
| Reporting unit | MPa |

**Measurement procedure:**
1. Prepare PVC adherends with consistent dimensions and surface preparation.
2. Apply adhesive using a consistent application procedure.
3. Assemble the specimens with a controlled overlap area.
4. Cure the bonded specimens for 7 days under the specified conditions.
5. Load each specimen in the UTM using a single-lap shear configuration.
6. Record the maximum load at failure.
7. Calculate apparent shear strength for each specimen.
8. Report the mean, standard deviation, and observed failure mode.

**Calculation:**

Apparent shear strength = Maximum failure load / Bond overlap area

\[
\tau = \frac{F_{\max}}{A}
\]

Where:
- τ = apparent shear strength (MPa)
- Fmax = maximum failure load (N)
- A = bonded overlap area (mm²)

The proposed test is an educational simulation protocol and must not be described as fully compliant with ASTM D3163 without verification of all applicable standard requirements.

### C. Measurement Data Recording

The following information must be retained for traceability:

- Batch ID
- Sample ID
- Test date
- Instrument identification
- Operator identification
- Test temperature
- Measurement settings
- Individual replicate results
- Average result
- Standard deviation
- Deviations or abnormal observations

All test results must be traceable to their original batch and measurement records.
