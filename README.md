# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-18`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-18)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2018 LG16) | 0.422 | 19,931,999 | **High (Flagged PHA)** | True |
| (2015 BF4) | 0.342 | 35,364,910 | **High (Flagged PHA)** | False |
| (2015 YG) | 0.095 | 19,028,881 | **Low (Routine)** | False |
| (2017 XQ60) | 0.054 | 20,725,243 | **Low (Routine)** | False |
| (2017 NR6) | 0.158 | 37,341,420 | **Low (Routine)** | False |
| (2016 JX24) | 0.036 | 44,199,682 | **Low (Routine)** | False |
| (2012 AW) | 0.170 | 63,346,274 | **Low (Routine)** | False |
