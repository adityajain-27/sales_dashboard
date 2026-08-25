# PulseBoard

A daily sales performance dashboard. Flask serves both the JSON API and the
frontend (HTML/CSS/JS), backed by Supabase for data.

## Features

- KPI cards — today, this month, same day last month, last month total
- Daily sales-rep leaderboard
- Top products this month
- Daywise revenue/sales line charts (Chart.js)
- Isometric 3D month-wise revenue bars

## Stack

- **Backend:** Flask, served with Gunicorn
- **Data:** Supabase (via a Postgres RPC function, `get_dashboard_data`)
- **Frontend:** vanilla HTML/CSS/JS, Chart.js — rendered by Flask from
  `templates/` and `static/`, no separate frontend deploy needed

## Project structure

```
.
├── app.py              # Flask app: serves the UI + /getData API
├── requirements.txt
├── .env.example
├── templates/
│   └── index.html
└── static/
    ├── css/style.css
    └── js/script.js
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your Supabase details:

```
supabase_url=<your Supabase RPC endpoint for get_dashboard_data>
apikey=<your Supabase API key>
allowed_origin=*
```

## Run locally

```bash
python app.py
```

or with Gunicorn (production-style):

```bash
gunicorn app:app --bind 0.0.0.0:5000
```

Then open http://localhost:5000.

## API

| Route | Method | Description |
|---|---|---|
| `/` | GET | Serves the dashboard UI |
| `/health` | GET | Health check |
| `/getData/<report_date>` | GET | Dashboard data for a given date (`YYYY-MM-DD`), proxied from Supabase |

## Deployment

Single service, e.g. on Render:

- **Start command:** `gunicorn app:app --bind 0.0.0.0:$PORT`
- **Env vars:** `supabase_url`, `apikey`, `allowed_origin`
