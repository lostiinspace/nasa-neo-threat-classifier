# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-14`
* **Training Catalog Size:** `3880` unique NEOs
* **Validation Macro F1:** `0.9866`
* **High-Threat (PHA/Sentry) Recall:** `0.9661`

### ☄️ Today's Close-Approach Predictions (2026-12-14)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| 88213 (2001 AF2) | 0.546 | 28,315,834 | **High (Flagged PHA)** | False |
| (2007 WB5) | 0.648 | 61,339,192 | **High (Flagged PHA)** | False |
| (2019 AN5) | 0.263 | 64,042,435 | **High (Flagged PHA)** | True |
| (2002 QQ40) | 0.218 | 66,351,590 | **High (Flagged PHA)** | True |
| (2012 MP) | 0.263 | 67,096,457 | **High (Flagged PHA)** | False |
| (2016 JH18) | 0.026 | 35,342,239 | **Low (Routine)** | False |
| (2002 XS90) | 0.118 | 35,657,513 | **Low (Routine)** | False |
| (2011 CQ1) | 0.002 | 45,224,824 | **Low (Routine)** | False |
| (2019 AL) | 0.156 | 50,036,451 | **Low (Routine)** | False |
