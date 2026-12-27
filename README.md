# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-27`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2026-12-27)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 393569 (2003 JC13) | 0.375 | 25,100,799 | **High (Flagged PHA)** | False |
| (2010 BB3) | 0.385 | 57,827,837 | **High (Flagged PHA)** | False |
| (2020 AF2) | 0.049 | 17,224,365 | **Low (Routine)** | False |
| (2012 UE34) | 0.094 | 37,067,825 | **Low (Routine)** | False |
| (2019 AX11) | 0.043 | 37,321,321 | **Low (Routine)** | False |
| (2015 UG51) | 0.030 | 48,744,694 | **Low (Routine)** | False |
