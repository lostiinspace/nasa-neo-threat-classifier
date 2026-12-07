# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-07`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-07)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2008 JY30) | 0.720 | 26,504,644 | **High (Flagged PHA)** | False |
| (2020 KW7) | 0.432 | 29,285,680 | **High (Flagged PHA)** | False |
| 679757 (2020 KW7) | 0.432 | 29,285,698 | **High (Flagged PHA)** | False |
| (2005 WS3) | 0.244 | 60,568,231 | **High (Flagged PHA)** | False |
| (2019 VS5) | 0.098 | 10,320,978 | **Low (Routine)** | False |
