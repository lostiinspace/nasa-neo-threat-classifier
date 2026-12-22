# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2026-12-22`
* **Training Catalog Size:** `4840` unique NEOs
* **Validation Macro F1:** `0.9927`
* **High-Threat (PHA/Sentry) Recall:** `0.9865`

### ☄️ Today's Close-Approach Predictions (2026-12-22)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2000 FX13) | 0.415 | 65,671,710 | **High (Flagged PHA)** | False |
| (2020 AZ1) | 0.021 | 8,575,668 | **Low (Routine)** | False |
| (2017 FZ2) | 0.021 | 42,183,950 | **Low (Routine)** | False |
| (2012 YK) | 0.108 | 73,161,165 | **Low (Routine)** | False |
