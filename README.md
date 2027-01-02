# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2027-01-02`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2027-01-02)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2018 PK24) | 0.186 | 46,896,185 | **High (Flagged PHA)** | True |
| 152561 (1991 RB) | 0.651 | 54,230,210 | **High (Flagged PHA)** | True |
| (2011 YG6) | 0.260 | 63,305,533 | **High (Flagged PHA)** | True |
| (2019 YP3) | 0.031 | 7,844,568 | **Low (Routine)** | False |
| (2018 LG4) | 0.017 | 48,409,782 | **Low (Routine)** | False |
| (2017 BH3) | 0.062 | 55,077,418 | **Low (Routine)** | False |
