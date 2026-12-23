# AI-Powered Thalassemia Screening

A machine learning-based screening-support system designed to identify thalassemia-positive cases from routine hematological data, **prioritizing clinical safety by minimizing false negatives**. The final model integrates clinical feature engineering, cost-sensitive XGBoost, probability calibration, and explainable AI to support referral-oriented screening.

> [!IMPORTANT]
> The patient dataset used to develop and evaluate this model is confidential and is not publicly available due to privacy restrictions. This repository contains the source code, methodology, notebooks, and analysis results only.

**Key Achievements:**
- **95.76% Sensitivity** – identifies 113 out of 118 thalassemia-positive cases.
- **98.75% Negative Predictive Value (NPV)** – high reliability of low-risk predictions on the held-out test set.
- **4.24% False Negative Rate** – only 5 positive cases missed out of 118.
- **Cost-Sensitive XGBoost** – optimized to prioritize missed-case reduction.
- **Clinically Informed Feature Engineering** – incorporates five established hematological discriminant indices and three interaction features.
- **SHAP & LIME Explainability** – provides global and local prediction explanations.

**Publication:** Research presented at the IEEE International Conference on Open Source Systems and Technologies (ICOSST 2026).

---

## Overview

This project develops a machine learning-based clinical decision support tool for thalassemia screening using routine Complete Blood Count (CBC) parameters.

Unlike conventional classifiers that primarily optimize overall accuracy, the final model explicitly prioritizes reducing false negatives. Missing a thalassemia-positive case can delay confirmatory testing and genetic counselling, whereas a false positive generally results in additional laboratory investigation.

The final approach combines raw hematological variables with established clinical discriminant indices, cost-sensitive gradient boosting, probability calibration, and explainable AI.

The system is designed to support screening and referral decisions, not to provide a definitive diagnosis.

---

## Final Model: False-Negative-Priority Screening

The final published model introduces several methodological improvements over the earlier experimental implementations.

### 1. Clinical Feature Engineering

The model uses a 16-feature input set comprising eight raw hematological variables and eight engineered features.

**Five established clinical indices:**
- Mentzer Index
- Shine and Lal Index
- Green and King Index
- England–Fraser Index
- Ricerca Index

**Three additional interaction features:**
- MCH/MCV Ratio
- RBC × MCV Product
- MCHC Deviation

These features incorporate domain knowledge about relationships between red blood cell count, volume, hemoglobin concentration, and red cell distribution.

### 2. Cost-Sensitive XGBoost

The final classifier uses XGBoost with class weighting through `scale_pos_weight` to penalize missed thalassemia-positive cases.

Hyperparameter optimization was performed using Optuna with:
- 150 optimization trials.
- Five-fold stratified cross-validation.
- F2-score as the optimization objective, assigning greater importance to recall.

### 3. Probability Calibration and Threshold Selection

Isotonic calibration was applied to correct probability overconfidence.

The final decision threshold of **0.0790** was selected using out-of-fold calibrated probabilities from the training data, avoiding threshold selection on the held-out test set.

### 4. Explainability

The final pipeline incorporates:
- **SHAP:** Global feature importance and feature interaction analysis.
- **LIME:** Local explanations for individual predictions.
- **False-negative analysis:** Examination of missed positive cases to understand model limitations.

### 5. Validation Strategy

The model was evaluated using:
- Repeated 5×5 stratified cross-validation.
- Leakage-aware preprocessing.
- Out-of-fold threshold selection.
- Independent held-out test evaluation.

CTGAN-based minority oversampling was explored during development but was not used in the final reported classifier.

---

## Final Model Results

The final model was developed and evaluated using **3,413 hematologist-labelled clinical records**.

| Dataset Split | Normal | Thalassemia | Total |
|---|---:|---:|---:|
| Training | 2,256 | 474 | 2,730 |
| Held-out Test | 565 | 118 | 683 |
| **Overall** | **2,821** | **592** | **3,413** |

### Held-Out Test Performance

| Metric | Result |
|---|---:|
| Sensitivity | **0.9576** |
| Specificity | 0.7009 |
| Precision (PPV) | 0.4007 |
| Negative Predictive Value | **0.9875** |
| Accuracy | 0.7452 |
| F1-Score | 0.5650 |
| F2-Score | 0.7493 |
| ROC-AUC | **0.9368** |
| PR-AUC | 0.8224 |
| Brier Score | 0.0646 |
| False Positive Rate | 0.2991 |
| False Negative Rate | **0.0424** |
| Decision Threshold | 0.0790 |

### Repeated 5×5 Cross-Validation

The model achieved the following mean performance across 25 validation folds:

| Metric | Mean |
|---|---:|
| Sensitivity | 0.8764 |
| Specificity | 0.7704 |
| NPV | 0.9682 |
| F2-Score | 0.7353 |
| ROC-AUC | 0.9290 |
| PR-AUC | 0.8054 |
| Brier Score | 0.0672 |

### Clinical Interpretation

The final operating point intentionally accepts additional false-positive referrals to reduce missed thalassemia-positive cases.

On the held-out test set, the model identified 113 of 118 positive cases, missing only five. Its high NPV supports its potential utility as a screening-support tool, although predictive values depend on the population being evaluated.

A positive prediction indicates the need for further clinical assessment and confirmatory testing, such as HPLC or hemoglobin analysis. It does not constitute a diagnosis.

---

## Reproducing the Results

> [!IMPORTANT]
> **To reproduce the results reported in the IEEE ICOSST 2026 paper, use `notebook/Thalassemia-Model-Final.ipynb` exclusively.**
>
> This notebook contains the final published methodology, model development, calibration, threshold selection, validation, and evaluation pipeline. The other notebooks are retained for reference and document earlier development and experimentation stages.

### 1. Prerequisites

Install the required dependencies:

```bash
pip install -r requirements.txt
```

A compatible Python environment and the required machine learning libraries are necessary.

### 2. Dataset Access

The original patient dataset is confidential and cannot be distributed publicly.

Reproducing the reported numerical results therefore requires authorized access to the original dataset and the corresponding preprocessing pipeline.

### 3. Run the Final Notebook

Clone the repository:

```bash
git clone https://github.com/its-aleezA/fn-priority-thalassemia-screening.git
cd fn-priority-thalassemia-screening
```

Launch Jupyter:

```bash
jupyter notebook
```

Open:

```text
notebook/Thalassemia-Model-Final.ipynb
```

Run the notebook sequentially to reproduce the final model development and evaluation workflow.

---

## Project Structure

```text
fn-priority-thalassemia-screening/
│
├── notebook/
│   ├── [Earlier experimental notebooks]
│   └── Thalassemia-Model-Final.ipynb
│
├── docs/
│   ├── Thalassaemia-Model-Report.md
│   └── Thalassaemia-Model-Report.pdf
│
├── results/
│   └── [Figures and evaluation outputs]
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Research Publication

**False-Negative-Priority Thalassemia Screening Using Cost-Sensitive XGBoost and Calibrated Clinical Indices**

**Authors:** Aleeza Rizwan, Rohan Arshad, Muhammad Usman Akram, and Joddat Fatima.

Published at the **IEEE International Conference on Open Source Systems and Technologies (ICOSST 2026)**.

[IEEE Xplore / Published Paper – ADD PAPER URL]

The paper presents the complete methodology, clinical feature engineering, model optimization, calibration strategy, validation experiments, explainability analysis, and clinical interpretation of the final screening pipeline.

---

## Further Reading

For a more detailed discussion of the original project methodology and analysis, refer to:

- **[Comprehensive Project Report (Web Version)](docs/Thalassaemia-Model-Report.md)**
- **[Download Report as PDF](docs/Thalassaemia-Model-Report.pdf)**

For the final published methodology and results, refer to the IEEE ICOSST 2026 paper linked above.

---

## Authors & Acknowledgements

- **Aleeza Rizwan** | [GitHub](https://github.com/its-aleezA) | ex-Research Intern @ BRISC
- **Rohan Arshad** | [GitHub](https://github.com/Rohan-Arshad) | ex-Research Intern @ BRISC

**Co-authors:**
- Muhammad Usman Akram
- Joddat Fatima

**Supervisor:** Dr. Usman Akram

The authors acknowledge the support of BIOMISA Lab, College of E&ME, NUST, for providing research guidance and computational support.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

> [!WARNING]
> **For research purposes only.** This model is a retrospective screening-support system and is not intended for direct clinical use, diagnosis, or treatment decisions. External validation on independent clinical datasets and expert oversight are required before any clinical deployment.
