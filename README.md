# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-19`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-19)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2015 MN116) | 0.483 | 36,839,185 | **High (Flagged PHA)** | False |
| (2018 FQ4) | 0.017 | 6,411,951 | **Moderate (Close Watch)** | False |
| (2016 XR1) | 0.062 | 34,002,035 | **Low (Routine)** | False |
| (2014 XU6) | 0.068 | 40,176,904 | **Low (Routine)** | False |
| (2019 YB4) | 0.019 | 57,332,699 | **Low (Routine)** | False |
| (2019 EO) | 0.099 | 63,237,854 | **Low (Routine)** | False |
| (2019 XH2) | 0.007 | 66,527,175 | **Low (Routine)** | False |
