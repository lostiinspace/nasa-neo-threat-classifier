# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-23`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-23)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 208023 (1999 AQ10) | 0.337 | 29,642,573 | **High (Flagged PHA)** | True |
| (2016 LC2) | 0.189 | 35,156,885 | **High (Flagged PHA)** | False |
| (2003 YR1) | 0.156 | 14,178,409 | **Low (Routine)** | False |
| (2013 DU) | 0.072 | 33,116,483 | **Low (Routine)** | False |
| (2018 YA3) | 0.117 | 53,657,896 | **Low (Routine)** | False |
| (2019 WD) | 0.024 | 54,766,874 | **Low (Routine)** | False |
| (2014 MR67) | 0.118 | 55,888,050 | **Low (Routine)** | False |
| (2016 SH35) | 0.045 | 73,128,324 | **Low (Routine)** | False |
