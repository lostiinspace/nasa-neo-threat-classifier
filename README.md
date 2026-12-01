# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-01`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-01)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 480883 (2001 YE4) | 0.284 | 10,693,016 | **High (Flagged PHA)** | True |
| (2002 JQ9) | 0.610 | 41,304,041 | **High (Flagged PHA)** | True |
| (2015 XY261) | 0.016 | 32,686,282 | **Low (Routine)** | False |
| (2012 XG) | 0.071 | 33,068,927 | **Low (Routine)** | False |
