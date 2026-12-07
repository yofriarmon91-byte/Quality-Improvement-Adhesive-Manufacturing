# Data Dictionary
## Multivariate Quality Monitoring and Process Fault Detection

**Version:** 2.0  
**Dataset Type:** Synthetic Manufacturing Data  
**Target Dataset Size:** 1,000 batch observations  
**Data Frequency:** One record per production batch, with selected within-batch measurements

---

## 1. Dataset Structure

The dataset is divided into five variable groups:

1. Raw Material Variables.
2. Process Variables.
3. In-Process Variables.
4. Final Product Quality Variables.
5. Operational and Fault-Identification Variables.

The distinction between these groups is important because the analytical framework will evaluate different relationships.

For example:

- Raw material and process variables describe manufacturing inputs.
- In-process variables describe process behavior.
- Final quality variables describe product responses.
- Fault labels describe known simulated abnormal scenarios.

## 2. Raw Material Variables

| Variable | Unit | Data Type | Description |
|---|---|---|---|
| RM_Viscosity | mPa·s | Continuous | Incoming polymer/raw material viscosity |
| RM_Solids | % | Continuous | Incoming raw material solids content |
| RM_pH | pH | Continuous | Incoming raw material pH |
| RM_Lot | Category | Categorical | Raw material lot identification |

These variables represent incoming material variability.

The model should evaluate whether changes in incoming material characteristics influence process behavior and final product quality.

## 3. Process Variables

| Variable | Unit | Data Type | Description |
|---|---|---|---|
| Batch_Size | kg | Continuous | Total batch size |
| Mixing_Temperature | °C | Continuous | Main mixing temperature |
| Mixing_Time | min | Continuous | Total mixing duration |
| Mixing_Speed | RPM | Continuous | Agitator operating speed |
| Hold_Time | min | Continuous | Time between mixing completion and final testing |
| Equipment_ID | Category | Categorical | Equipment identification |
| Shift | Category | Categorical | Production shift |

These variables describe the principal manufacturing conditions.

The model will investigate their individual and combined effects.

## 4. In-Process Variables

| Variable | Unit | Data Type | Description |
|---|---|---|---|
| Process_Temperature_Trend | °C | Continuous | Temperature change during mixing |
| Mixing_Torque | % or Nm | Continuous | Agitator torque or normalized torque indicator |
| InProcess_pH | pH | Continuous | pH measured during processing |
| Process_Viscosity | mPa·s | Continuous | Intermediate viscosity measurement |

**Important:** Mixing torque must be treated consistently. If measured as a percentage of rated torque, use `%`; if measured as physical torque, use `Nm`. Do not mix these units in the same field.

## 5. Final Product Quality Variables

| Variable | Unit | Data Type | Description |
|---|---|---|---|
| Final_Viscosity | mPa·s | Continuous | Final product viscosity |
| Final_pH | pH | Continuous | Final product pH |
| Final_Solids | % | Continuous | Final product solids content |
| Bond_Strength | MPa | Continuous | Simulated adhesive bond-strength response |
| Appearance | Category | Categorical | Visual quality classification |

Appearance categories:

- Normal
- Slight_Deviation
- Abnormal

The appearance classification is simulated and should not be interpreted as an actual customer acceptance specification.

## 6. Monitoring and Fault Identification Variables

| Variable | Unit | Data Type | Description |
|---|---|---|---|
| Batch_ID | Text | Identifier | Unique batch identifier |
| Production_Date | Date | Date | Simulated production date |
| Production_Sequence | Integer | Sequential | Chronological batch order |
| Fault_Type | Category | Categorical | Known simulated fault scenario |
| Fault_Flag | 0/1 | Binary | Indicates whether a simulated fault was introduced |
| Quality_Deviation_Flag | 0/1 | Binary | Indicates predefined simulated quality deterioration |

### Fault_Type Categories

- Normal
- Individual_Drift
- Correlated_Drift
- Correlation_Breakdown
- Interaction_Failure
- Residual_Anomaly
- Raw_Material_Shift

The labels are used only for evaluating detection performance in the simulation.

They must not be used as model input features when evaluating whether the model can independently detect faults.

## 7. Measurement Replicates

Selected final quality measurements should include replicate values.

| Variable | Unit | Description |
|---|---|---|
| Viscosity_Rep1 | mPa·s | First viscosity measurement |
| Viscosity_Rep2 | mPa·s | Second viscosity measurement |
| Viscosity_Rep3 | mPa·s | Third viscosity measurement |
| Viscosity_Mean | mPa·s | Mean of three measurements |
| Viscosity_SD | mPa·s | Standard deviation of three measurements |

The mean is used as the primary viscosity response, while the standard deviation provides information about measurement repeatability.

Replicates should not be treated as independent production batches.

## 8. Analytical Variable Classification

### A. PCA / MSPC Input Variables

The initial PCA monitoring model should focus on process and in-process behavior.

Candidate variables:

- RM_Viscosity
- RM_Solids
- RM_pH
- Mixing_Temperature
- Mixing_Time
- Mixing_Speed
- Batch_Size
- Hold_Time
- Process_Temperature_Trend
- Mixing_Torque
- InProcess_pH
- Process_Viscosity

The initial PCA model will monitor the multivariate behavior of these variables.

Final product quality variables should initially be evaluated separately to avoid confusing process-state monitoring with product-response monitoring.

### B. PLSR Input Variables (X)

Candidate X variables:

- Raw material properties.
- Process parameters.
- In-process measurements.

### C. PLSR Response Variables (Y)

Candidate Y variables:

- Final_Viscosity
- Final_pH
- Final_Solids
- Bond_Strength

PLSR may be developed as separate models or a multi-response model, depending on the validation results and variable behavior.

### D. Machine Learning Inputs

Random Forest and XGBoost will use the same eligible process input variables as the PLSR comparison.

Categorical variables require appropriate encoding.

### E. Variables Excluded from Model Inputs

The following variables should not be used as predictors:

- Batch_ID
- Production_Date
- Production_Sequence
- Fault_Type
- Fault_Flag
- Quality_Deviation_Flag

These fields are identifiers, chronology, or evaluation labels.

Using them as predictors could introduce data leakage or allow a model to recognize the simulation scenario rather than learn process behavior.

## 9. Data Integrity Rules

1. Each Batch_ID must be unique.
2. Production_Sequence must be chronological.
3. Units must remain consistent.
4. Missing values must be documented.
5. Measurement replicates must be retained.
6. Fault labels must be generated independently of the model.
7. Training and test data must be separated chronologically.
8. Scaling and preprocessing parameters must be fitted using training data only.
9. Test data must not influence PCA component selection, model tuning, or control-limit estimation.
10. Any simulated abnormal scenario must be documented.

## 10. Dataset Design

Target dataset size: 1,000 batches.

Proposed chronological division:

| Dataset | Number of Batches | Purpose |
|---|---:|---|
| Training / Baseline | 600 | Establish normal process structure and fit models |
| Validation | 200 | Select model settings and evaluate preliminary performance |
| Independent Test | 200 | Evaluate final detection and prediction performance |

The normal baseline portion must be sufficiently representative of the simulated normal operating condition.

Fault scenarios should be distributed across validation and test periods. The training dataset may include a limited number of documented fault examples for supervised experiments, but PCA baseline estimation must use only observations designated as normal.

This division is an initial design, not a guarantee of statistical sufficiency. Performance estimates will depend on the number, severity, and diversity of fault scenarios.

---

**Document Version:** 2.0  
**Data Type:** Synthetic / Educational  
**Primary Use:** Statistical Process Monitoring and Predictive Quality Modeling
