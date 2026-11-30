# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-11-30`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-11-30)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 504680 (2009 EO2) | 0.476 | 22,046,931 | **High (Flagged PHA)** | True |
| (2010 TC47) | 0.342 | 37,121,354 | **High (Flagged PHA)** | False |
| (2016 VR) | 0.024 | 17,697,438 | **Low (Routine)** | False |
| (2019 VH5) | 0.097 | 19,458,525 | **Low (Routine)** | False |
| (2016 WU7) | 0.039 | 27,683,932 | **Low (Routine)** | False |
| (2018 WA) | 0.018 | 46,089,322 | **Low (Routine)** | False |
| (2017 CX1) | 0.010 | 47,606,723 | **Low (Routine)** | False |
| (2012 WS3) | 0.027 | 52,481,021 | **Low (Routine)** | False |
| (2020 AG1) | 0.086 | 63,267,773 | **Low (Routine)** | False |
| (2018 VW6) | 0.167 | 72,926,847 | **Low (Routine)** | False |
