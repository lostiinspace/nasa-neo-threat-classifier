# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-24`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-24)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 33342 (1998 WT24) | 1.070 | 15,143,237 | **High (Flagged PHA)** | True |
| (2016 BU) | 0.020 | 19,110,801 | **Low (Routine)** | False |
| (2017 WJ16) | 0.055 | 21,248,432 | **Low (Routine)** | False |
| (2015 BF511) | 0.042 | 59,118,345 | **Low (Routine)** | False |
| (2015 YA1) | 0.054 | 72,074,363 | **Low (Routine)** | False |
