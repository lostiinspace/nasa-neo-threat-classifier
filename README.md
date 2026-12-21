# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-21`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-21)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2013 UX2) | 0.006 | 10,054,978 | **Low (Routine)** | False |
| (2018 RO5) | 0.032 | 32,062,667 | **Low (Routine)** | False |
| (2009 WQ6) | 0.006 | 35,477,010 | **Low (Routine)** | False |
| (2006 TL) | 0.071 | 54,375,014 | **Low (Routine)** | False |
| (2015 XG352) | 0.034 | 71,603,365 | **Low (Routine)** | False |
| (2019 MG2) | 0.161 | 71,610,954 | **Low (Routine)** | False |
| (2014 YC) | 0.151 | 71,951,907 | **Low (Routine)** | False |
