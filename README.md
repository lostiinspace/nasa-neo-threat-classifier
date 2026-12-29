# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-29`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2026-12-29)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2004 EU22) | 0.071 | 43,967,185 | **Low (Routine)** | False |
| (2017 TH2) | 0.007 | 61,958,611 | **Low (Routine)** | False |
| (2019 KG2) | 0.028 | 71,401,543 | **Low (Routine)** | False |
