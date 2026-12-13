# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-13`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-13)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2013 JK14) | 0.040 | 54,089,452 | **Low (Routine)** | False |
| (2019 NP5) | 0.013 | 60,859,914 | **Low (Routine)** | False |
| (2019 CG4) | 0.007 | 63,577,198 | **Low (Routine)** | False |
