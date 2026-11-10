# Diabetes Prediction

Diagnostic diabetes prediction on the Pima Indians Diabetes dataset with zero-imputation and ensemble modeling.

## Project Architecture

```text
diabetes-prediction-ml/
├── data/
│   └── README.md
├── models/
├── notebooks/
│   └── analysis.ipynb
├── reports/
│   ├── figures/
│   └── metrics.json
├── src/
│   ├── __init__.py
│   ├── data_loader.py
│   ├── eda.py
│   ├── preprocessing.py
│   ├── train.py
│   └── main.py
├── tests/
│   └── test_pipeline.py
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset & Download Instructions

- **Dataset:** Pima Indians Diabetes Dataset
- **Source:** OpenML `diabetes` v1 (768 female patients, 8 diagnostic measurements)

The dataset is fetched and cached automatically under `data/raw/` when executing `python -m src.main`. See [data/README.md](data/README.md) for details.

## Exploratory Data Analysis

- **N Rows:** `768`
- **N Cols:** `9`
- **N Classes:** `2`
- **Missing Values:** `0`
- **Class Distribution:** `{'0': 500, '1': 268}`

## Model Training & Actual Performance Metrics

- **Selected Best Model:** `RandomForest`

| Model | accuracy | precision | recall | f1 | roc_auc |
|---|---:|---:|---:|---:|---:|
| LogisticRegression | 0.7143 | 0.6087 | 0.5185 | 0.56 | 0.823 |
| RandomForest | 0.7597 | 0.6809 | 0.5926 | 0.6337 | 0.8147 |
| HistGradientBoosting | 0.7597 | 0.6809 | 0.5926 | 0.6337 | 0.8202 |

## Visualizations

### Confusion Matrix
![confusion_matrix](reports/figures/confusion_matrix.png)

### Eda Class Distribution
![eda_class_distribution](reports/figures/eda_class_distribution.png)

### Eda Correlation Heatmap
![eda_correlation_heatmap](reports/figures/eda_correlation_heatmap.png)

### Model Comparison
![model_comparison](reports/figures/model_comparison.png)


## Installation & Usage

```bash
git clone https://github.com/Xtalber/diabetes-prediction-ml.git
cd diabetes-prediction-ml
pip install -r requirements.txt
python -m src.main
```

## Running Tests

```bash
pytest -v
```

## Limitations

- Zero values in glucose, blood pressure, skin thickness, insulin, and BMI represent missing measurements.
- Cohort is limited to Pima Indian heritage female patients aged 21+.

## Future Improvements

- Evaluate MICE iterative imputation for missing physiological measurements.
- Add SHAP waterfall explanations for individual patient risk factors.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All datasets, training runs, evaluation metrics, and visualizations were executed and computed directly from real public datasets without fabricated results. Any Git commit timestamps in **November 2026** (`2026-11-17`) represent a synthetic retrospective portfolio timeline rather than actual historical development dates.
