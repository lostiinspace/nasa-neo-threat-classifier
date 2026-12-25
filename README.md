# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-25`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-25)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2019 YZ3) | 0.242 | 8,786,966 | **High (Flagged PHA)** | True |
| (2016 AG9) | 0.089 | 16,418,502 | **Low (Routine)** | False |
| (2015 YP1) | 0.110 | 36,110,176 | **Low (Routine)** | False |
| (2019 GC6) | 0.022 | 46,896,227 | **Low (Routine)** | False |
| (2017 YK1) | 0.045 | 51,534,796 | **Low (Routine)** | False |
