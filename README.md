````markdown
# Home Credit Default Risk — Credit Default Prediction

> This work was completed to satisfy the requirements of the **GCI World 2026 (Global Consumer Intelligence)** competition.

A tabular machine learning pipeline built in `MODEL_FILE.ipynb` to predict the probability that a loan applicant will default (`TARGET = 1`) based on demographic, financial, employment, and credit bureau records. Adapted from the 2018 Kaggle *Home Credit Default Risk* dataset for the **GCI Global 2026 In-Class Competition** (October 2 – November 20, 2026) and evaluated using **ROC-AUC** on Omnicampus.

---

## Project Overview

- **Objective:** Predict each customer's probability of loan default (`0` = no payment difficulties, `1` = payment difficulties / default).
- **Evaluation Metric:** Area Under the Receiver Operating Characteristic Curve (**ROC-AUC**).
- **Final Approach:** Domain-driven feature engineering (expanding 32 raw features to 75 features) paired with Optuna-tuned **LightGBM** and **CatBoost** classifiers combined in a weighted probability blend (**82% LightGBM / 18% CatBoost**), achieving a **0.7610** validation ROC-AUC.

---

## Dataset

The competition uses a subset of the original Home Credit Default Risk tables stored under `./input/`:

| File | Shape | Description |
| --- | --- | --- |
| `input/train.csv` | 171,202 rows × 34 columns | Training data containing `SK_ID_CURR`, 32 raw features, and the binary `TARGET` column |
| `input/test.csv` | 61,500 rows × 33 columns | Unlabeled test set evaluated on the Omnicampus Public and Private Leaderboards |
| `input/sample_submission.csv` | 61,500 rows × 2 columns | Required submission template (`SK_ID_CURR`, `TARGET`) |
| `HomeCredit_columns_description.xlsx` | — | Data dictionary describing each column |

---

## Repository Structure

```text
.
├── README.md
├── MODEL_FILE.ipynb                      # End-to-end EDA, preprocessing, feature engineering, tuning, and inference
├── HomeCredit_columns_description.xlsx   # Feature descriptions
├── input/                                # Dataset for Training and Testing
└── output/
    └── submission.csv                    # Generated test Default Probabilities 