# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-08`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-08)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2016 NV) | 0.459 | 5,478,003 | **High (Flagged PHA)** | True |
| (2018 XU3) | 0.034 | 10,408,809 | **Low (Routine)** | False |
| (2019 WQ4) | 0.106 | 43,999,378 | **Low (Routine)** | False |
| (2016 DB) | 0.009 | 47,170,305 | **Low (Routine)** | False |
| (2015 NZ22) | 0.133 | 54,473,894 | **Low (Routine)** | False |
| (2015 VC105) | 0.039 | 65,442,715 | **Low (Routine)** | False |
