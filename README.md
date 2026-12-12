# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-12`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-12)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2013 VQ4) | 0.181 | 41,358,982 | **High (Flagged PHA)** | False |
| (2016 JH17) | 0.371 | 65,285,060 | **High (Flagged PHA)** | False |
| (2010 VQ) | 0.012 | 1,752,568 | **Moderate (Close Watch)** | False |
