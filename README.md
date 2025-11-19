# Interpretable NLP: Applying SHAP to Transformer Model Predictions

## Project overview

This project implements token-level interpretability for a pretrained transformer text classifier using SHAP (Shapley Additive exPlanations). The process includes model loading, prediction, selection of high-confidence cases, SHAP explanation generation, and textual analysis comparing correct and incorrect predictions.

## Deliverables

- `main.py`: Full Python implementation to run the pipeline and save outputs.
- `dataset_cleaned_for_model.csv`: Cleaned dataset produced by the script (generated after running).
- `token_explanations.csv`: Token-level explanations for the selected samples (JSON-encoded top-5 token lists per sample).
- `analysis_report.md`: Text-based analysis report summarizing top tokens and per-sample explanations.

## Repository structure# nlp_predictions
