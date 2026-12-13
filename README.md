# Weather Classification with XGBoost

A Streamlit app and training pipeline for classifying weather observations as cloudy, rainy, snowy or sunny. The interface supports both individual predictions and CSV uploads and shows model scores and evaluation metrics.

[Coursework write-up](https://christian-ronaldho.vercel.app/proyek/klasifikasi-cuaca/)

## Results

The deployed-app artifact records **91.59% accuracy** and **0.916 macro F1** on a stratified 2,640-row test split from 13,200 records. See [the full report](models/metrics.json) for per-class precision, recall and F1. The portfolio write-up reports the team's separate classroom model comparison. This classifier uses weather observations as inputs. It is a coursework demo for exploring model predictions.

## Run locally

Use Python 3.11 as specified in `runtime.txt`.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Train and evaluate

```bash
python src/train_model.py
```

The training script uses the included tabular dataset, encodes categorical inputs in a scikit-learn pipeline and saves the model and metrics under `models/`. Pass `--help` for dataset, output and tuning options. Use `--model-out` and `--metrics-out` to keep a separate copy of a new run.

## Project credit

This was a Data Modelling team project. I helped prepare the weather records for the four-class model comparison.
