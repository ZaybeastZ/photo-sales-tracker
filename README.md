# Photo Sales & Earnings Tracker

A simple full‑stack app to track photography clients, sessions, photo sales, and earnings.

- Backend: **Flask + SQLite + SQLAlchemy** (`/backend`)
- Frontend: **React (Vite) + Recharts + Axios** (`/frontend`)
- Features: add clients/sessions/sales, daily & monthly summaries, CSV export, charts

## Quick Start

### 1) Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py  # runs on http://127.0.0.1:5000
```

### 2) Frontend
```bash
cd ../frontend
npm install
npm run dev  # open the URL Vite prints (default http://localhost:5173)
```

Make sure the backend is running on port **5000** (default). The frontend talks to it at `http://127.0.0.1:5000/api` (see `src/api.js`).

## Deploy
Local demo is enough for your GitHub. For production, consider Docker or deploying backend to a small VPS and frontend as static files.
