# AutoStatMed

A web app that runs automatic statistical analysis on clinical data. Upload a CSV or Excel file and it runs normality tests, two-group comparisons, correlation, chi-square, ANOVA, survival analysis, repeated measures and propensity scoring, then summarises the results as an academic-style paragraph (in Turkish).

## Structure

- `backend/`: analysis API built with FastAPI (`api.py`, `StatEngine.py`)
- `frontend/`: React + Vite interface

## Getting started

### Backend

```bash
cd backend
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend sends files to `http://127.0.0.1:8000/analyze`, so start the backend first.

## Expected columns

Each analysis runs only when its columns are present: `Yas` (age), `Cinsiyet` (sex), `Kan_Basinci` (blood pressure), `Kan_Grubu` (blood type), `Iyilesme_Durumu` (recovery status), `Takip_Suresi` (follow-up time), `Son_Durum` (outcome), `Ameliyat_Oncesi` / `Ameliyat_Sonrasi` (pre/post surgery score), `Tedavi_Grubu` (treatment group), `Kolesterol` (cholesterol). Analyses whose columns are missing are skipped.

## Tech stack

Python, FastAPI, pandas, SciPy, lifelines, scikit-learn, React, Vite, Recharts
