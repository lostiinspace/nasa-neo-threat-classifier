# 🛰️ Automated NASA Near-Earth Object (NEO) Threat Classifier

An end-to-end machine learning pipeline ingesting live orbital and physical telemetry from **NASA's NeoWs API** to classify Near-Earth Objects into four risk tiers. Automated via **GitHub Actions** for daily live flyby scoring and weekly model retraining.

### 📊 Latest Model Snapshot
* **Last Daily Scan (UTC):** `2027-01-01`
* **Training Catalog Size:** `5826` unique NEOs
* **Validation Macro F1:** `0.982`
* **High-Threat (PHA/Sentry) Recall:** `0.94`

### ☄️ Today's Close-Approach Predictions (2027-01-01)
| Asteroid | Est. Diameter (km) | Min Miss Distance (km) | Predicted Threat Tier | Actual NASA PHA |
| :--- | :---: | :---: | :--- | :---: |
| (2004 XO29) | 0.275 | 28,424,827 | **High (Flagged PHA)** | False |
| 163454 (2002 RN129) | 0.648 | 51,061,712 | **High (Flagged PHA)** | False |
| 613397 (2006 FE) | 0.375 | 55,690,930 | **High (Flagged PHA)** | False |
| (2006 FE) | 0.371 | 55,690,932 | **High (Flagged PHA)** | False |
| (2019 WR6) | 0.215 | 66,951,903 | **High (Flagged PHA)** | False |
| (2015 XV169) | 0.271 | 68,203,279 | **High (Flagged PHA)** | False |
| (2008 BX2) | 0.082 | 16,596,667 | **Low (Routine)** | False |
| (2013 FZ7) | 0.113 | 34,546,825 | **Low (Routine)** | False |
| (2007 YN56) | 0.108 | 47,442,277 | **Low (Routine)** | False |
| (2017 EH1) | 0.095 | 54,551,668 | **Low (Routine)** | False |
