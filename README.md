# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-11-29`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-11-29)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2018 VY5) | 0.215 | 45,000,054 | **High (Flagged PHA)** | False |
| (2016 CE30) | 0.194 | 48,520,536 | **High (Flagged PHA)** | False |
| (2019 WU1) | 0.023 | 23,795,825 | **Low (Routine)** | False |
| (2015 HZ116) | 0.057 | 34,230,527 | **Low (Routine)** | False |
| (2018 PN22) | 0.014 | 64,692,880 | **Low (Routine)** | False |
| (2014 WZ365) | 0.027 | 68,783,501 | **Low (Routine)** | False |
