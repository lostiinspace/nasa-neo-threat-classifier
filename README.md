# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-31`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2026-12-31)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2016 AO9) | 0.149 | 35,820,112 | **Low (Routine)** | False |
| (2015 NG13) | 0.045 | 47,426,684 | **Low (Routine)** | False |
| (2017 DB) | 0.017 | 53,699,516 | **Low (Routine)** | False |
| (2014 UN114) | 0.054 | 68,514,610 | **Low (Routine)** | False |
