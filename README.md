# Real-Time Soft Sensor for a Manufacturing Quality Metric

> A case study on replacing a 3×/day lab measurement with a real-time ML prediction
> running every 30 minutes inside a live plant operations system.
>
> *Industrial data is confidential — this write-up focuses on the problem, methodology,
> and system design. Process names are generalized and raw values are omitted.*

---

## 1. Problem

In a chemical manufacturing process, a key quality indicator could only be obtained
through **laboratory analysis, ~3 times per day**.

This created an operational gap:

- Operators had to **wait hours** before learning whether product quality had drifted.
- By the time a lab result came back, the process may already have produced off-spec material.

**Goal:** Predict the laboratory quality value in **near real time (every 30 minutes)**
from sensor signals already available in the plant — turning a slow, discrete measurement
into a continuous monitoring signal.

---

## 2. System Overview

Real-time sensor data (DCS/historian)
│
▼
Time-series preprocessing  ──►  align process time-lag, handle missing/drift
│
▼
Feature engineering        ──►  rolling stats, lags, thermodynamic-derived features
│
▼
Base prediction model      ──►  predicts the quality metric
│
▼
Residual-correction model  ──►  learns the base model's error, refines the output
│
▼
State classification       ──►  Normal / Warning
│
▼
Operations system (RTIS)   ──►  real-time display + alerting for operators


---

## 3. Data

| | |
|---|---|
| **Inputs** | Real-time process sensors (temperature, pressure, flow, and related signals) |
| **Target** | Laboratory-measured quality metric (~3 samples/day) |
| **Structure** | Time-series sensor data fused with discrete structured lab records |

**Key challenges**

- **Sparse labels** — the target was measured only a few times per day, against continuous sensor input.
- **Process time-lag** — a change upstream shows up in the lab metric only after a physical delay; inputs and target had to be time-aligned, not naively joined.
- **Sensor noise, drift, and missing values** typical of long-running industrial equipment.

---

## 4. Feature Engineering

This was where most of the accuracy came from — raw sensor values alone were not enough.

- **Lag features** reflecting the physical time delay between process conditions and the measured outcome
- **Rolling statistics** (mean, standard deviation) to capture short-term process behavior
- **Rate-of-change** features
- **Thermodynamic-derived features** — domain-knowledge formulas applied to raw signals to express the physics of the process rather than leaving the model to infer it

---

## 5. Modeling

A two-stage design:

1. **Base model** — predicts the quality metric from the engineered features.
2. **Residual-correction model** — trained on the *errors* of the base model, then added back
   to correct systematic bias. This consistently improved accuracy over the base model alone.

Hyperparameters were tuned with **Optuna**. A **custom metric** was used so the model was
evaluated not just on average error, but specifically on its accuracy in the
**low-quality / off-spec region**, which is where wrong predictions are most costly.

---

## 6. Evaluation

On held-out validation data the model reached **R² ≈ 0.60–0.89** across production lines,
with low mean absolute error — accurate enough to be trusted as a continuous monitoring signal
between lab samples.

*(Absolute error values are in process-specific units and are omitted here.)*

---

## 7. Deployment

The model didn't stop at a notebook — it runs in production:

- Serialized model (`.joblib`) with a **real-time inference script**
- **Integrated into the live operations system (RTIS)** for predictions every 30 minutes
- **Normal / Warning state classification** surfaced to operators for fast decisions
- Later **refactored into a reusable inference + experiment-automation framework** and
  **extended to additional production lines**

---

## 8. Impact

| Before | After |
|---|---|
| Quality known ~3×/day (lab) | Quality predicted every 30 min |
| Hours of delay before detecting drift | Continuous, real-time monitoring |
| Reactive | Early warning before off-spec product |

The result: operators detect quality issues far sooner, and the framework now runs across
multiple lines.

---

## 9. Reflections / What I'd Do Next

- The biggest lever was **domain-driven feature engineering and correct time-alignment**, not model choice.
- The **residual-correction** step was a simple, high-value addition.
- Next steps I'd explore: drift monitoring on the inputs, automated retraining triggers,
  and uncertainty estimates alongside each prediction.

---

*Owned end-to-end — from problem framing through deployment and monitoring.*
*Stack: Python, scikit-learn, Optuna, Pandas, NumPy.*


