# Kush Taneja Mental Health Score Project

This project is a FastAPI-powered machine learning dashboard that predicts a mental health score from student lifestyle and social media habits. The backend serves the full dashboard, so the app runs locally and also deploys cleanly as a single web service.

Live demo: [Mental Health Signal — Student Wellness Analytics](https://mental-health-score-y0f3.onrender.com/)

## Features

- Interactive dashboard with validation and live result rendering
- FastAPI prediction endpoint powered by a trained scikit-learn model
- Same-origin frontend and backend for easier deployment
- Render-ready start command via `Procfile`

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

2. Start the app:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

3. Open the dashboard:

```text
http://127.0.0.1:8000/
```

## Deploy on Render

Use these settings when creating the web service:

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

The dashboard is served from `/`, static files are served by the same FastAPI app, and the frontend uses the current site origin for API requests.

## API Endpoints

- `GET /` serves the dashboard
- `POST /predict` returns a predicted mental health score
- `GET /favicon.ico` returns an empty response to avoid browser 404 noise

## Project Files

- `main.py` - FastAPI app, routes, and prediction logic
- `index.html` - dashboard markup
- `style.css` - dashboard styling
- `script.js` - frontend behavior and API calls
- `Procfile` - deployment start command
- `Mental_Health_Model.pkl` - trained model artifact
- `Student Social Media And Mental Health Impact.csv` - source dataset

## Notes

- The model was trained with a different scikit-learn version, so you may see a warning when loading it. The app still runs.
- This project is for informational purposes only and is not a clinical assessment.
