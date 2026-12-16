# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-16`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-16)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2010 XB24) | 0.193 | 63,716,997 | **High (Flagged PHA)** | True |
| (2012 TQ256) | 0.210 | 67,507,890 | **High (Flagged PHA)** | False |
| (2017 YG1) | 0.136 | 38,373,732 | **Low (Routine)** | False |
| (2015 TQ237) | 0.094 | 68,975,524 | **Low (Routine)** | False |
