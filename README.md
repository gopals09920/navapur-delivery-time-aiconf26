# Navapur Food Delivery Time — AI Confluence 2026 (IIT Guwahati)

Predict `delivery_minutes` for food delivery orders in Navapur using `train.csv` (77,382 rows) and `test.csv` (33,061 rows), evaluated by **RMSE**.

## Rules & Fair Play
- No external datasets, no manual test labeling, and no private sharing between teams.
- Only competition-provided columns are used; restaurant, rider, and customer IDs are not present in the data.

## Project Structure
- `train_and_predict.ipynb` — End-to-end reproducible training, CV, and inference pipeline
- `submissions/submission.csv` — Final prediction file (`id,delivery_minutes`)
- `requirements.txt` — Pinned Python dependencies

## Environment Setup & Reproduction
1. Create and activate the virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate