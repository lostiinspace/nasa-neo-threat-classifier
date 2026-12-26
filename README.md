# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-26`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-26)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2009 DT10) | 0.116 | 29,079,940 | **Low (Routine)** | False |
| (2018 YV) | 0.143 | 35,246,839 | **Low (Routine)** | False |
| (2013 UG1) | 0.130 | 42,285,725 | **Low (Routine)** | False |
| (2016 QZ1) | 0.118 | 43,190,178 | **Low (Routine)** | False |
| (2015 YT) | 0.029 | 68,597,378 | **Low (Routine)** | False |
