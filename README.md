# Phishing URL Detector

A simple demo app that checks a URL for signs of phishing. It uses a FastAPI backend and a Streamlit web interface to show a risk score and URL features.


## Requirements

- Python 3.10 or newer

## Run the app

Install the project dependencies from the project folder:

```bash
pip install -e .
```

Start the API in one terminal:

```bash
uvicorn main:app --reload
```

Start the web app in a second terminal:

```bash
streamlit run frontend/app.py
```

Open the address shown by Streamlit in your browser. The API runs at `http://localhost:8000`.

## API

- `GET /health` — check the API and model status
- `POST /predict` — check one URL
- `POST /predict/batch` — check multiple URLs

Interactive API documentation is available at `http://localhost:8000/docs`.