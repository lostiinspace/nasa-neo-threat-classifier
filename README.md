# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-06`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-06)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2017 VZ13) | 0.011 | 40,223,012 | **Low (Routine)** | False |
| (2011 QE38) | 0.156 | 40,363,524 | **Low (Routine)** | False |
| (2014 WZ200) | 0.083 | 41,275,492 | **Low (Routine)** | False |
| (2013 XF4) | 0.027 | 47,603,090 | **Low (Routine)** | False |
