# Racial and Gender Bias in Algorithmic Decision-Making: A Multi-Dataset Fairness Audit

This repository contains an ethics-focused machine learning assignment for M515, analyzing fairness and bias in two high-stakes domains:

- COMPAS Recidivism (race fairness)
- German Credit (gender fairness)

The project trains baseline classifiers and applies fairness mitigation using Fairlearn's `ThresholdOptimizer` under Equalized Odds constraints.

## Author

- Name: Leo Pavan Kumar Thirumala Reddy
- GH Number: GH1041199
- Module: M515 Ethical Issues for AI
- Institution: Gisma University of Applied Sciences

## Repository Structure

- `M515_Assignment_COMPAS_Enhanced.ipynb`: Main notebook with full analysis, modeling, fairness metrics, and visualizations.
- `M515_Assignment_COMPAS_Enhanced_Full.html`: Exported HTML version of the notebook.
- `COMPAS_Problem_Statement.html`: Problem statement document.
- `datasets/compas-scores-two-years.csv`: COMPAS source dataset.
- `datasets/german-credit.csv`: German Credit dataset in CSV format with headers.
- `requirements.txt`: Python dependencies.

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Notebook

Open and run:

- `M515_Assignment_COMPAS_Enhanced.ipynb`

If needed, launch Jupyter:

```bash
jupyter notebook
```

## Key Methods Used

- Models: Logistic Regression, Decision Tree, Random Forest
- Fairness metrics: Demographic Parity Difference (DPD), Equalized Odds Difference (EOD)
- Mitigation: Fairlearn `ThresholdOptimizer` (post-processing)

## Notes

- The notebook includes cross-dataset comparison and visual fairness-accuracy trade-off analysis.
- Generated result files may include:
  - `compas_fairness_results.csv` (created when running the notebook end-to-end)
