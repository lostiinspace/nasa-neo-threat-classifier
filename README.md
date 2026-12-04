# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-04`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-04)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2006 VG13) | 0.220 | 12,286,643 | **High (Flagged PHA)** | True |
| (2015 TM178) | 0.226 | 48,479,110 | **High (Flagged PHA)** | False |
| (2015 BW510) | 0.291 | 58,393,413 | **High (Flagged PHA)** | False |
| (2016 JN17) | 0.332 | 65,187,404 | **High (Flagged PHA)** | False |
| (2019 XF2) | 0.016 | 1,189,881 | **Moderate (Close Watch)** | False |
| (2013 BW15) | 0.036 | 8,346,883 | **Low (Routine)** | False |
| (2018 WE2) | 0.029 | 15,321,785 | **Low (Routine)** | False |
| (2018 WE1) | 0.026 | 31,466,153 | **Low (Routine)** | False |
| (2008 NP3) | 0.117 | 45,005,340 | **Low (Routine)** | False |
| (2016 NR) | 0.075 | 45,738,384 | **Low (Routine)** | False |
