# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-09`
* **Training Catalog Size:** `2920` unique NEOs
* **Validation Macro F1:** `0.9909`
* **High-Threat (PHA/Sentry) Recall:** `1.0`

### ☄️ Today's Close-Approach Predictions (2026-12-09)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 494690 (2004 JQ1) | 0.411 | 9,040,540 | **High (Flagged PHA)** | True |
| (2008 YN2) | 0.024 | 16,765,576 | **Low (Routine)** | False |
| (2019 XQ1) | 0.037 | 24,368,708 | **Low (Routine)** | False |
| 528807 (2009 BL71) | 0.166 | 56,124,961 | **Low (Routine)** | False |
