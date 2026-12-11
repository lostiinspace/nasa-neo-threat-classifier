# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-11`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-11)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2017 YA7) | 0.296 | 74,235,718 | **High (Flagged PHA)** | False |
| (2014 QF33) | 0.078 | 26,848,347 | **Low (Routine)** | False |
| (2017 HL1) | 0.019 | 27,004,413 | **Low (Routine)** | False |
| (2018 WS) | 0.022 | 47,425,742 | **Low (Routine)** | False |
| (2018 TP2) | 0.122 | 48,656,279 | **Low (Routine)** | False |
| (2000 CK59) | 0.065 | 54,434,421 | **Low (Routine)** | False |
