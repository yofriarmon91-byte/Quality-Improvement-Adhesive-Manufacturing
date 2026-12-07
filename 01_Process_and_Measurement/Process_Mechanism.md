# Process Mechanism
## Multivariate Quality Monitoring and Process Fault Detection in Water-Based Polymer Adhesive Manufacturing

**Version:** 2.0  
**Process Type:** Simulated Water-Based Polymer Adhesive Manufacturing  
**Purpose:** Establish engineering hypotheses for synthetic data generation and multivariate analysis.

---

## 1. Process Description

The simulated manufacturing process represents a generic water-based polymer adhesive production system.

The process consists of raw material preparation, batch charging, mixing, homogenization, intermediate process monitoring, and final quality evaluation.

The primary objective is to investigate how variations in material characteristics and operating conditions may interact to influence product quality.

The model does not represent a specific commercial adhesive formulation.

## 2. Main Process Variables and Their Potential Mechanisms

### 2.1 Raw Material Viscosity

Incoming polymer viscosity may influence the initial rheological behavior of the batch.

Potential consequences:

- Different initial resistance to mixing.
- Changes in mixing torque.
- Different homogenization behavior.
- Changes in final viscosity.

A raw material viscosity shift may therefore affect several process variables simultaneously.

### 2.2 Raw Material Solids Content

Solids content represents the proportion of non-volatile material in the incoming material.

Potential consequences:

- Changes in effective polymer concentration.
- Changes in viscosity.
- Changes in water balance.
- Changes in final solids content.

The actual relationship depends on polymer chemistry and formulation.

### 2.3 Mixing Temperature

Temperature may influence:

- Polymer dispersion behavior.
- Liquid viscosity.
- Mass-transfer behavior.
- Additive dissolution.
- Rheological response.

Temperature effects are not necessarily linear. The response may depend on polymer chemistry and other operating conditions.

### 2.4 Mixing Speed

Mixing speed influences the mechanical energy transferred to the batch.

Potential consequences:

- Changes in mixing intensity.
- Changes in dispersion and homogenization.
- Changes in torque demand.
- Changes in temperature generation.
- Potential air incorporation or foam formation.

The effect of mixing speed depends on equipment geometry, impeller design, batch size, and material rheology.

### 2.5 Mixing Time

Mixing time determines the duration of mechanical processing.

Potential consequences:

- Insufficient homogenization at short durations.
- Improved uniformity within an appropriate operating window.
- Possible overheating or unnecessary energy input during excessive processing.

The relationship between mixing time and quality may be nonlinear.

### 2.6 Batch Size

Batch size affects the relationship between material volume and available mixing capacity.

Potential consequences:

- Changes in mixing efficiency.
- Changes in heat-transfer behavior.
- Changes in agitator loading.
- Changes in process uniformity.

The same RPM may not produce the same mixing condition at different batch sizes.

### 2.7 Mixing Torque

Mixing torque is an indirect indicator of mechanical resistance during mixing.

It may respond to:

- Material viscosity.
- Batch size.
- Temperature.
- Mixing speed.
- Material structure.

Torque is particularly useful because it can reflect the combined effect of multiple process conditions.

However, torque is not a direct measurement of final product quality.

## 3. Potential Process Relationships

The following relationships are hypotheses to guide simulation design.

| Relationship | Potential Engineering Explanation |
|---|---|
| RM_Viscosity → Mixing_Torque | Higher incoming viscosity may increase mechanical resistance |
| Mixing_Temperature → Process_Viscosity | Temperature may change rheological behavior |
| Mixing_Speed → Mixing_Torque | Agitator speed affects mechanical loading |
| Mixing_Time × Mixing_Speed → Process_Viscosity | Combined mechanical exposure may affect homogenization |
| RM_Solids → Final_Solids | Incoming material composition influences final composition |
| RM_Viscosity × Mixing_Temperature → Final_Viscosity | Material and temperature effects may interact |
| Batch_Size × Mixing_Speed → Mixing_Torque | Equipment loading depends on operating conditions |

These relationships should be tested and interpreted rather than assumed to be universally true.

## 4. Multivariate Quality Variation

A major focus of this project is the difference between individual variable deviation and system-level process deviation.

### 4.1 Individual Variable Deviation

Example:

Mixing temperature increases significantly while other process variables remain relatively stable.

This type of deviation may be detected using conventional univariate SPC.

### 4.2 Correlated Process Deviation

Example:

Mixing temperature, mixing torque, and process viscosity shift together.

Each variable may remain within its individual control limits, but their combined pattern may become abnormal.

This is a key use case for multivariate monitoring.

### 4.3 Correlation Breakdown

Example:

Under normal conditions, mixing temperature and mixing torque follow a relatively stable relationship.

A change in material properties or equipment behavior may alter this relationship.

The individual measurements may remain within their historical ranges, but the covariance structure changes.

PCA-based monitoring may detect this as a change in the modeled multivariate structure.

### 4.4 Interaction Failure

Example:

Mixing speed has a different effect on process behavior depending on incoming material viscosity.

The effect of one variable depends on the level of another variable.

A simple univariate chart cannot directly evaluate this interaction.

Regression models with interaction terms, DOE, or nonlinear models may help investigate the relationship.

### 4.5 Residual Anomaly

Example:

A new process behavior appears that is not adequately represented by the historical PCA model.

The observation may have a large SPE/Q statistic even if its projection onto the retained principal components appears relatively normal.

This represents an abnormal pattern outside the modeled PCA subspace.

## 5. Simulation Reference Conditions

The following values are simulation reference conditions, not validated operating limits or actual production specifications.

| Variable | Reference | Simulation Range |
|---|---:|---:|
| Batch_Size | 1,000 kg | 800–1,200 kg |
| Mixing_Temperature | 31 °C | 28–34 °C |
| Mixing_Time | 50 min | 35–65 min |
| Mixing_Speed | 300 RPM | 250–350 RPM |
| Hold_Time | 30 min | 10–60 min |
| RM_Viscosity | 2,000 mPa·s | 1,600–2,400 mPa·s |
| RM_Solids | 50% | 47–53% |
| RM_pH | 7.0 | 6.5–7.5 |

The final quality responses will be generated from the simulated process relationships.

No reference value in this table should be interpreted as a product specification.

## 6. Conceptual Mathematical Model

A simplified final viscosity response can be represented as:

\[
Y_{\text{viscosity}} =
\beta_0+
\beta_1X_1+
\beta_2X_2+
\beta_3X_3+
\beta_4X_4+
\beta_5X_1X_2+
\beta_6X_2X_3+
\beta_7X_1^2+
\beta_8X_2^2+
\epsilon
\]

Where:

- \(Y_{\text{viscosity}}\): simulated final viscosity.
- \(X_1\): mixing temperature.
- \(X_2\): mixing time.
- \(X_3\): mixing speed.
- \(X_4\): incoming material viscosity.
- \(\beta\): model coefficients.
- \(\epsilon\): random process and measurement error.

The interaction terms represent combined effects between variables.

The quadratic terms represent possible nonlinear behavior.

The equation is a simulation structure, not a validated physical law for adhesive manufacturing.

Other quality responses, such as final solids, pH, and bond strength, require their own response mechanisms and noise assumptions.

## 7. Fault Scenario Design

The synthetic dataset will include several predefined fault scenarios.

### Scenario 1 – Individual Drift

One process variable gradually moves away from its normal operating condition.

Expected detection:

- Univariate SPC.
- PCA-based monitoring, depending on the variable and model structure.

### Scenario 2 – Correlated Drift

Several process variables shift together while remaining individually within their historical control limits.

Expected detection:

- PCA score behavior.
- Hotelling T².
- Multivariate contribution analysis.

### Scenario 3 – Correlation Breakdown

The normal relationship between two or more variables changes.

Expected detection:

- PCA-based monitoring.
- SPE/Q, depending on how the change affects the modeled subspace.
- Covariance and correlation comparison.

### Scenario 4 – Interaction Failure

The relationship between process variables and quality responses changes.

Expected detection:

- PLS prediction residuals.
- Regression interaction analysis.
- Random Forest or XGBoost comparison.

### Scenario 5 – Residual Anomaly

An abnormal observation occurs outside the structure represented by the retained PCA components.

Expected detection:

- SPE/Q.

### Scenario 6 – Raw Material Shift

Incoming material characteristics change and influence multiple downstream process variables.

Expected detection:

- Raw material monitoring.
- Multivariate process monitoring.
- PLS prediction residuals.

Fault scenarios must be designed so that some abnormalities are difficult to detect using individual charts alone.

The simulation must not make every fault artificially obvious to the multivariate model.

## 8. Statistical Monitoring Principles

### 8.1 Univariate SPC

Univariate control charts monitor individual variables.

They remain important for:

- Individual variable excursions.
- CTQ monitoring.
- Simple operational interpretation.
- Diagnostic follow-up.

### 8.2 PCA

PCA identifies major directions of variation in a multivariable dataset.

It transforms correlated variables into a smaller number of orthogonal principal components.

The PCA model will be fitted using normal baseline observations only.

### 8.3 Hotelling T²

Hotelling T² measures the distance of an observation from the center of the modeled PCA score space, accounting for variation along the retained components.

A high T² indicates unusual variation within the retained model space.

### 8.4 Squared Prediction Error (SPE/Q)

SPE/Q measures the residual variation not represented by the retained PCA components.

A high SPE/Q indicates that the observation contains behavior not adequately described by the PCA model.

### 8.5 PLS Regression

PLS relates process variables (X) to product quality responses (Y).

It will be used to estimate final quality behavior from raw material, process, and in-process variables.

PLS prediction residuals will be evaluated as an additional indicator of unexpected quality behavior.

PLS is a predictive modeling method; it is not automatically a process control chart.

### 8.6 Machine Learning

Random Forest and XGBoost will be evaluated as nonlinear predictive alternatives.

Their role is to compare predictive performance and identify possible nonlinear patterns.

They do not independently prove causal relationships.

## 9. Engineering Validation

Statistical signals must be investigated using process and chemical/physical knowledge.

The recommended investigation sequence is:

1. Confirm data integrity.
2. Verify measurement-system reliability.
3. Identify the abnormal observation and relevant variables.
4. Examine process history and raw material information.
5. Evaluate potential physical or chemical mechanisms.
6. Formulate testable hypotheses.
7. Use DOE or controlled experiments to confirm suspected interactions.
8. Evaluate corrective-action effectiveness using independent observations.

Contribution plots should be interpreted as diagnostic aids, not proof of root cause or individual departmental responsibility.

## 10. Limitations and Assumptions

- The process is simulated.
- Reference values are educational assumptions.
- The mathematical model is not a validated adhesive chemistry model.
- Simulated correlations do not establish real-world causation.
- PCA control limits require appropriate baseline estimation and assumptions.
- Fault detection performance must be evaluated on data not used to fit the model.
- Real production deployment requires process-specific data, measurement validation, and engineering review.

---

**Document Version:** 2.0  
**Process Classification:** Simulated Water-Based Polymer Adhesive Manufacturing  
**Primary Purpose:** Engineering Hypothesis Development and Multivariate Monitoring Design
