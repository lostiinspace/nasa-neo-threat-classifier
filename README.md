# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-03`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-03)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2012 XM145) | 0.358 | 9,633,247 | **High (Flagged PHA)** | False |
| (2013 XB10) | 0.459 | 22,316,219 | **High (Flagged PHA)** | False |
| (2007 YH) | 0.394 | 62,437,391 | **High (Flagged PHA)** | False |
| (2018 JO1) | 0.043 | 30,949,553 | **Low (Routine)** | False |
| (2013 EM89) | 0.027 | 37,943,090 | **Low (Routine)** | False |
| (2008 LG2) | 0.037 | 49,301,730 | **Low (Routine)** | False |
| (2019 WO4) | 0.080 | 55,460,283 | **Low (Routine)** | False |
| (2018 VB1) | 0.079 | 72,603,474 | **Low (Routine)** | False |
