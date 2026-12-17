# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-17`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-17)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2004 LY5) | 0.198 | 65,857,362 | **High (Flagged PHA)** | True |
| (2005 YU128) | 0.038 | 11,034,225 | **Low (Routine)** | False |
| (2002 JR100) | 0.059 | 50,391,780 | **Low (Routine)** | False |
| (2011 YE29) | 0.052 | 65,231,172 | **Low (Routine)** | False |
| (2007 EF88) | 0.083 | 71,334,000 | **Low (Routine)** | False |
