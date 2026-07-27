# Kush Taneja Mental Health Score Project

A FastAPI-powered ML dashboard that predicts a mental health score from student lifestyle and social media habits. The app serves a complete browser dashboard from the backend, so it can run locally or be deployed as a single web service.

## Features

- Interactive dashboard with form validation and live result rendering
- FastAPI prediction endpoint powered by a trained scikit-learn model
- Same-origin frontend and backend for easier deployment
- Ready for platforms like Render via `Procfile`

## Tech Stack

- FastAPI
- Uvicorn
- Pandas
- Scikit-learn
- HTML, CSS, JavaScript

## Run Locally

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Start the API server:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

3. Open the dashboard in your browser:

```text
http://127.0.0.1:8000/
```

## Deploy

This project is set up to deploy as a single FastAPI service.

- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- The dashboard is served from `/`
- Static assets are served by the same app
- The frontend uses the current site origin for API requests

## API Endpoints

- `GET /` - serves the dashboard
- `POST /predict` - returns a predicted mental health score

## Project Files

- `main.py` - FastAPI app and prediction logic
- `index.html` - dashboard markup
- `style.css` - dashboard styling
- `script.js` - frontend behavior and API calls
- `Mental_Health_Model.pkl` - trained model artifact
- `Student Social Media And Mental Health Impact.csv` - source dataset

## Notes

- The model file was trained with a different scikit-learn version, so you may see a warning when loading it. The app still runs.
- This project is for informational purposes only and is not a clinical assessment.
