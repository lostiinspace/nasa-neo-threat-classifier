# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-28`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2026-12-28)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2019 UT9) | 0.839 | 39,377,797 | **High (Flagged PHA)** | False |
| (2015 PP291) | 0.945 | 55,820,658 | **High (Flagged PHA)** | False |
| (2015 XN) | 0.065 | 19,628,957 | **Low (Routine)** | False |
| (2020 AM) | 0.049 | 25,429,328 | **Low (Routine)** | False |
| (2018 YC2) | 0.124 | 25,486,312 | **Low (Routine)** | False |
| (2008 FS6) | 0.143 | 67,747,418 | **Low (Routine)** | False |
| (2009 SW171) | 0.026 | 73,327,704 | **Low (Routine)** | False |
