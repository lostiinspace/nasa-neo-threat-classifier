# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-15`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-15)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2019 UJ15) | 0.541 | 11,464,973 | **High (Flagged PHA)** | False |
| 481457 (2006 XD2) | 0.258 | 25,866,618 | **High (Flagged PHA)** | True |
| (2011 YL63) | 0.283 | 35,212,300 | **High (Flagged PHA)** | False |
| (2008 WQ2) | 0.059 | 51,227,509 | **Low (Routine)** | False |
