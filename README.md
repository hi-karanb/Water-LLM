# Water LLM - End-to-End Water Quality Intelligence Pipeline

An end-to-end notebook-based project for water quality monitoring, prediction, pollution propagation, risk scoring, and LLM-style executive reporting.

The project combines:
- data cleaning and feature preparation,
- machine learning for pollutant prediction,
- graph/network-based propagation logic,
- risk scoring and alert generation,
- EPANET-based hydraulic simulation, and
- human-readable final reports and dashboards.

---

## Project Goals

- Predict pollution/sediment levels at monitoring stations.
- Model downstream pollution spread across connected water nodes.
- Convert model outputs into actionable risk categories and alerts.
- Generate executive summaries for operational decision-making.
- Provide visual artifacts for quick interpretation.

---

## Project Structure

### Core Notebooks (Chronological Pipeline)

1. `step3_data_cleaning.ipynb`  
   Clean base water quality data from `resultphyschem.csv` -> `water_quality_clean.csv`.

2. `step3b_multiparameter_cleaning.ipynb`  
   Multi-parameter cleaning workflow for expanded water quality variables.

3. `step4_timeseries_preparation.ipynb` and `step4_fixed_multiparameter.ipynb`  
   Time-series feature engineering (lags, rolling stats, temporal fields) -> prepared datasets.

4. `step5_baseline_prediction.ipynb` and `step5b_multiparameter_prediction.ipynb`  
   Baseline ML training and comparison (Linear/RF and multi-model workflows).

5. `step5_graph_construction.ipynb` / `step7_graph_construction.ipynb` / `step7b_graph_temperature.ipynb`  
   Build network/adjacency structure and station metadata.

6. `step6_pollution_spread.ipynb`  
   Simulate pollutant propagation and generate spread/alert summaries.

7. `step7_ml_graph_integration.ipynb`  
   Integrate ML predictions with graph logic for downstream-aware forecasting.

8. `step8_risk_scoring.ipynb`  
   Compute risk scores, categories, and risk heatmap outputs.

9. `step9_llm_explainability.ipynb`  
   Generate explanation-focused summaries and station-level narratives.

10. `step10_final_pipeline.ipynb`  
    Produces final integrated outputs: model comparison, station risk, alerts, final report, and dashboard.

11. `step10_epanet_pipeline.ipynb`  
    EPANET-specific end-to-end pipeline using hydraulic network logic.

### EPANET Folder

- `Epanet/step6_epanet_integration.ipynb`  
  Standalone EPANET simulation and scenario analysis.

### Key Data / Artifacts

- Raw input: `resultphyschem.csv`
- Intermediate prepared data:
  - `water_quality_clean.csv`
  - `water_quality_prepared.csv`
  - `temperature_clean.csv`
  - `temperature_prepared.csv`
- Graph/network files:
  - `adjacency_matrix.csv`
  - `station_info.csv`
  - `river_network.json`
  - `temperature_network.json`
  - `lake_network.json`

---

## Environment Setup

### 1) Create and activate a virtual environment

```bash
python -m venv .venv
```

On Windows (PowerShell):
```bash
.venv\Scripts\Activate.ps1
```

On Windows (Git Bash):
```bash
source .venv/Scripts/activate
```

### 2) Install dependencies

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn networkx xgboost wntr ipython
```

### 3) Launch Jupyter

```bash
jupyter notebook
```

---

## How to Run the Project (Start to Finish)

Run notebooks in this sequence for a full reproducible flow:

1. `step3_data_cleaning.ipynb`
2. `step3b_multiparameter_cleaning.ipynb`
3. `step4_timeseries_preparation.ipynb` (or `step4_fixed_multiparameter.ipynb`)
4. `step5_baseline_prediction.ipynb`
5. `step5b_multiparameter_prediction.ipynb`
6. `step5_graph_construction.ipynb` (or `step7_graph_construction.ipynb`)
7. `step6_pollution_spread.ipynb`
8. `step7_ml_graph_integration.ipynb`
9. `step8_risk_scoring.ipynb`
10. `step9_llm_explainability.ipynb`
11. `step10_final_pipeline.ipynb`

Optional EPANET track:
- `Epanet/step6_epanet_integration.ipynb`
- `step10_epanet_pipeline.ipynb`

---

## Generated Outputs

The project currently generates multiple outputs, including:

### Final Integrated Outputs

- `final_predictions.csv`
- `final_station_risk.csv`
- `final_model_comparison.csv`
- `final_alerts.txt`
- `final_executive_summary.txt`
- `final_report.json`
- `final_dashboard.png`
- `confusion_matrix.png`

### LLM/Explainability Outputs

- `llm_summary.csv`
- `llm_outputs.json`
- `llm_station_explanations.txt`
- `llm_executive_report.txt`

### Graph + Risk Outputs

- `ml_graph_integrated_predictions.csv`
- `ml_model_comparison.csv`
- `ml_graph_alerts.csv`
- `station_risk_scores.csv`
- `risk_alerts_summary.csv`
- `risk_heatmap.png`
- `ml_graph_integration_results.png`
- `pollution_spread_results.png`

### EPANET Outputs

- `epanet_pollution_results.csv`
- `epanet_pollution_timeseries.csv`
- `epanet_model_comparison.csv`
- `epanet_alerts.txt`
- `epanet_executive_summary.txt`
- `epanet_final_report.json`
- `epanet_pollution_spread.png`
- `pollution_timeseries.png`

---

## Snapshot of Your Current Final Output

From your generated `final_report.json` and summary files:

- Best model: **XGBoost** (`R2 = 0.5503`, `RMSE = 19.113`)
- Safety threshold: **50.0 mg/L**
- Risk distribution (final pipeline):
  - **CRITICAL:** 3 stations
  - **HIGH:** 2 stations
  - **MEDIUM:** 1 station
  - **LOW:** 0 stations

### Dashboard Generated

`final_dashboard.png` has been generated and summarizes:
- risk category distribution,
- average risk score by station,
- pollution levels vs threshold,
- model performance comparison.

![Final Dashboard](final_dashboard.png)

---

## Typical Use Cases

- Early warning for downstream contamination risk.
- Comparing ML models for pollutant prediction quality.
- Station prioritization for mitigation and treatment deployment.
- Executive reporting for operations and policy stakeholders.

---

## Notes

- Some notebooks may install missing packages inline (example: `xgboost`).
- Run cells in order inside each notebook to avoid dependency/state errors.
- Keep generated CSV/JSON/TXT outputs for downstream reporting and audit trails.

---

## License

No license file is currently included. Add a `LICENSE` file if you plan to open-source or distribute this project.
