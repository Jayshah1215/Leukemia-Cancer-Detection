# Leukemia Cancer Detection

A Flask web app that lets doctors manage patients and predict leukemia type from Complete Blood Count (CBC) results, using a LightGBM model.

Originally built by [ApexaJ](https://github.com/ApexaJ/Lukemia_Cancer_Detection).

## Features
- Doctor registration and login
- Add patients and upload CBC results as Excel files
- Leukemia type prediction with a trained LightGBM model
- Dashboard with patient search and filters
- Analytics page

## Project structure
```
.
├── app.py              # Flask app and routes
├── db.py               # MySQL connection pool and queries
├── prediction.py       # Prediction logic
├── filter.py           # Jinja template filters
├── model1.py           # Trains the model from CBC.csv and saves the .pkl files
├── model_checker.py    # Checks the saved model files load correctly
├── CBC.csv             # Training dataset
├── model.pkl           # Trained LightGBM model
├── scaler.pkl          # Feature scaler
├── encoder.pkl         # Label encoder
├── templates/          # HTML templates
└── static/
    ├── css/
    ├── js/
    └── uploads/        # Uploaded Excel files (not committed)
```

## Getting started
1. Install Python 3.9+ and MySQL.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set your MySQL username and password in `db_config` in `db.py`. The app uses the `medicare_db` database.
4. Run the app:
   ```bash
   python app.py
   ```
5. Open http://127.0.0.1:5000

## Retraining the model
```bash
python model1.py
```
This rebuilds `model.pkl`, `scaler.pkl` and `encoder.pkl` from `CBC.csv`.
