# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-05`
* **Training Catalog Size:** `1980` unique NEOs
* **Validation Macro F1:** `1.0`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-05)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2010 LU108) | 0.440 | 26,961,738 | **High (Flagged PHA)** | False |
| (2008 WL) | 0.197 | 28,476,657 | **High (Flagged PHA)** | False |
| (2011 BM45) | 0.206 | 69,096,570 | **High (Flagged PHA)** | True |
| (2015 FD) | 0.021 | 47,008,503 | **Low (Routine)** | False |
