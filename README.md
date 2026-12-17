# NexDefend
### Network Threat Detection & Response Platform

**An explainable, organization-controlled research platform for network threat detection.**

## Overview

NexDefend is a machine learning-based Network Intrusion Detection System (NIDS). It classifies known network attack patterns, scores anomalous activity, explains model predictions, and presents analysis in a Streamlit security dashboard. The repository is a local application and Docker execution foundation; on-premises enterprise deployment is a goal, not a current production claim.

## Capabilities and architecture

- **Supervised detection:** XGBoost is the recommended classifier; MLP and 1D-CNN are comparison baselines.
- **Anomaly signals:** Autoencoder, VAE, One-Class SVM, Isolation Forest, and Local Outlier Factor.
- **Explainability and assessment:** SHAP insights and threat scoring support analyst review.
- **Response preview:** Firewall actions are generated in dry-run mode; the application does not apply host firewall changes.
- **Dashboard:** Explore predictions, events, model insights, and response previews.
- **Pipeline:** CICIDS2017 flow data → validation and preprocessing → features → supervised and anomaly models → threat assessment → explanation, dashboard, and response preview.

## Evaluation overview

Generated results use CICIDS2017. The primary random split uses 200,000 sampled rows, with 191,268 remaining after exact deduplication. The table reports all-class Macro-F1 and bootstrap 95% confidence intervals for random and chronological (`time_block`) held-out tests; `by_day` is the closed-set open-day reference. Reliable Macro-F1 excludes classes with test support below 30.

| Model | Imbalance | Random Macro-F1 (95% CI) | Time-block Macro-F1 (95% CI) | By-day Macro-F1 |
|---|---|---|---|---:|
| **XGBoost** | `class_weight` | **0.9661** `[0.9310, 0.9829]` | **0.8646** `[0.8460, 0.8763]` | 0.0716 |
| **1D-CNN** | `smote` | 0.8447 `[0.7649, 0.8819]` | 0.3073 `[0.3019, 0.3359]` | 0.0696 |
| **MLP** | `smote` | 0.7934 `[0.7544, 0.8176]` | 0.2770 `[0.2756, 0.3011]` | 0.0716 |

Reliable Macro-F1 (random split, XGBoost / 1D-CNN / MLP): `0.9931` / `0.9562` / `0.9286`. On the time-block test, the active profile has attack recall `0.9796` and benign FPR `0.0144`. Evaluation is dataset- and split-dependent and does not guarantee performance on live traffic. See [detailed results](NexDefend/docs/results_details.md) and [evaluation caveats](NexDefend/docs/evaluation_caveats.md).

### XGBoost deployment profiles

Validation selected `class_weight` using time-block validation only (`used_test_data = False`). `none` is available as an alternate profile. Each row gives the selection comparison, time-block test Macro-F1 (with CI when reported), benign FPR, overall attack recall, and focus mean recall.

| Profile | Artifact | Selection validation Macro-F1 | Time-block test Macro-F1 (95% CI) | Benign FPR | Attack recall | Focus mean recall |
|---|---|---|---:|---:|---:|---:|
| **`class_weight`** (active) | `models/xgb_model.json` | time_block `0.8754` vs `0.8534` | **0.8646** `[0.8460, 0.8763]` | `0.0144` | `0.9796` | `0.7968` |
| **`none`** | `models/xgb_model_none.json` | random `0.9518` vs `0.9446` | 0.7571 | `0.0002` | `0.9607` | `0.4547` |

The `class_weight` profile catches more attacks under chronological drift at a higher benign false-positive rate. Choose according to operational tolerance; `Bot` recall remains `0.000` in this test, and low-support classes make some results uncertain.

## Evaluation methodology and limitations

Evaluation covers random stratified, chronological time-block, and cross-day open-set protocols, plus bootstrap intervals, validation-only profile selection, anomaly baselines, and explainability. Preprocessing fits the scaler on training data and checks split overlap. The cross-day test includes attack families absent from training; the XGBoost `1 - P(Benign)` detector recalls `28.29%` of unseen attacks (`F1 = 0.4407`), so missed novel attacks remain a material limitation. Tiny test supports, dataset-specific patterns, and drift limit generalization claims. See [evaluation caveats](NexDefend/docs/evaluation_caveats.md) and [full experimental results](NexDefend/docs/results_details.md).

## Setup

Requirements: Python 3.13 and Git LFS for model artifacts; Docker is optional. Put the CICIDS2017 CSV files in `NexDefend/data/raw/`.

```bash
git clone <repository-url>
cd NexDefend/NexDefend
uv venv --python 3.13 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
python scripts/train.py --run-eval
streamlit run app.py
```

Open `http://localhost:8501`. See [dataset setup](NexDefend/data/README.md) for data details.

## Project structure

```text
NexDefend/{app.py,configs/,dashboard/,data/,docs/,models/,reports/,scripts/,src/,tests/}
```

## Safety and security

NexDefend is under active development; evaluate it in a controlled environment before operational use. Response actions are dry-run previews. Use trusted artifacts and datasets. **models/MANIFEST.json protects against corrupted or accidentally swapped artifacts.** Integrity checks cannot protect against an attacker who can alter both an artifact and its manifest. Production use needs further security testing, access controls, and operational hardening. The automated full-artifact suite reports `51` tests passed. The test report also documents an LFS stub-artifact simulation with one skipped artifact smoke test.

## Documentation

[Architecture](NexDefend/docs/architecture.md) · [Detailed evaluation](NexDefend/docs/results_details.md) · [Evaluation caveats](NexDefend/docs/evaluation_caveats.md) · [Dataset setup](NexDefend/data/README.md) · [Project documentation](NexDefend/docs/DEPI_Project_Documentation.md)

## License

MIT; see [LICENSE](LICENSE).
