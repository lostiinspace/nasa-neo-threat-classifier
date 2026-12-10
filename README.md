# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-10`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-10)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 871399 (2017 RD15) | 0.515 | 21,652,179 | **High (Flagged PHA)** | False |
| (2017 RD15) | 0.515 | 21,652,202 | **High (Flagged PHA)** | False |
| (2017 UR4) | 0.326 | 60,837,436 | **High (Flagged PHA)** | True |
| (2018 XW2) | 0.035 | 31,702,092 | **Low (Routine)** | False |
| (2016 RJ20) | 0.080 | 33,217,524 | **Low (Routine)** | False |
| (2017 WY14) | 0.153 | 68,691,882 | **Low (Routine)** | False |
