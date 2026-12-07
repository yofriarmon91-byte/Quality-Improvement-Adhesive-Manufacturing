# Data Dictionary — Water-Based Polymer Adhesive Manufacturing

## 1. Purpose

This document defines the variables, units, data types, and measurement roles used in the synthetic manufacturing dataset.

The initial dataset contains 120 simulated production batches. The primary objective is to establish a structured dataset for baseline quality analysis and process variation investigation.

All data are synthetic and do not represent actual Henkel production records or product specifications.

## 2. Dataset Structure — Version 1

| Variable | Data Type | Unit | Description | Role |
|---|---|---|---|---|
| Batch_ID | String | - | Unique production batch identifier | Identifier |
| Production_Date | Date | - | Simulated production date | Time sequence |
| Batch_Size | Float | kg | Total batch production quantity | Process input |
| Mixing_Temperature | Float | °C | Mixing temperature | Process input |
| Mixing_Time | Float | min | Total mixing duration | Process input |
| Mixing_Speed | Float | RPM | Agitator rotational speed | Process input |
| Viscosity_Rep1 | Float | mPa·s | First viscosity measurement | Measurement |
| Viscosity_Rep2 | Float | mPa·s | Second viscosity measurement | Measurement |
| Viscosity_Rep3 | Float | mPa·s | Third viscosity measurement | Measurement |
| Viscosity_Mean | Float | mPa·s | Mean viscosity of three measurements | Primary CTQ |
| Viscosity_SD | Float | mPa·s | Standard deviation of three measurements | Measurement variation |

## 3. Variable Classification

### Process Inputs
- Batch_Size
- Mixing_Temperature
- Mixing_Time
- Mixing_Speed

### Quality Output
- Viscosity_Mean

### Measurement Records
- Viscosity_Rep1
- Viscosity_Rep2
- Viscosity_Rep3
- Viscosity_SD

### Identifier and Time Variables
- Batch_ID
- Production_Date

## 4. Data Integrity Rules

1. Each batch must have a unique Batch_ID.
2. No missing values are permitted in the primary process variables or primary CTQ.
3. All viscosity measurements must be positive.
4. Viscosity_Mean must equal the arithmetic mean of the three replicate measurements.
5. Viscosity_SD must be calculated from the three individual measurements using sample standard deviation.
6. Production dates must follow the defined batch sequence.
7. Units must remain consistent throughout the dataset.
8. No duplicate batch records are permitted.

## 5. Statistical Analysis Considerations

- Each production batch represents one observational unit.
- Three viscosity measurements represent repeated measurements of the same batch sample.
- The mean viscosity represents the batch-level quality result.
- Initial process monitoring will use an Individuals-Moving Range (I-MR) chart.
- Process capability indices will only be interpreted after evaluating process stability and defining explicit simulation specification limits.
- Measurement variation must be distinguished from actual batch-to-batch process variation.

## 6. Dataset Versioning

| Version | Description |
|---|---|
| V1 | Initial process variables and viscosity output |
| V2 | Addition of raw material characteristics |
| V3 | Addition of operational and equipment-related variables |

## 7. Disclaimer

This dataset is designed for educational and technical portfolio purposes. All values, process conditions, and relationships will be simulated. No actual company production data, proprietary formulations, or verified industrial specifications are used.
