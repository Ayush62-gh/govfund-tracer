# GovFund Tracer

A paused team hackathon prototype that merges MPLADS work records and flags statistical outliers, possible duplicates, delays, and guideline breaches for human review.

## Problem (SIH PS26102)

Smart India Hackathon problem statement PS26102 addresses monitoring fund utilization under the Members of Parliament Local Area Development Scheme (MPLADS). Sanctioned works, completed works, and MP allocation limits are published in separate exports, making it difficult to track merged records and spot anomalies across thousands of projects. GovFund Tracer combines those records into one SQLite database and computes explainable risk indicators (0-100) to prioritize records for manual audit review.

## Working Features

- **CSV ingestion and record merging (`backend/ingest.py`):** Cleans raw sanctioned, completed, and MP allocation CSVs, merges matching works into `backend/db/govfund.db` (9,624 work rows and 543 limit rows), separates conflicting matches, and generates `backend/db/merge_report.txt`.
- **Offline risk scoring pipeline (`ml/train_and_predict.py`):** Runs five detectors on `govfund.db`, writes `risk_score`, `flags`, `explanation`, and a heuristic `confidence` score back to SQLite, and exports sample validation files (`ml/sample_output_validation.json` and `.csv`).
- **Read-only REST API (`backend/main.py`):** Serves paginated and filtered records, per-work risk payloads, summary totals, and allocation limits via `/works`, `/works/{work_id}`, `/works/{work_id}/risk`, `/summary`, and `/allocated-limits`.
- **Live Risk Score JSON Explorer (`frontend/`):** Queries `/works?limit=500` from the backend, filters by risk tier, flag, state, and category, inspects individual records, and exports filtered JSON.
- **Client-side report exports:** Generates CSV/JSON downloads and printable summaries from loaded work records on the Reports page.
- **Note on sample-data views:** Alerts triage, analytics charts, geographic heatmaps, duplicate-pair comparison cards, and the admin panel currently use sample data from `frontend/src/data/mockData.js`.

## Architecture

```mermaid
flowchart LR
    CSV["Raw MPLADS CSVs (data/raw/)"] --> Ingest["Ingestion & Merge (backend/ingest.py)"]
    Ingest --> DB[("SQLite DB (backend/db/govfund.db)")]
    DB --> ML["Offline Risk Engine (ml/train_and_predict.py)"]
    ML --> DB
    DB --> API["FastAPI REST API (backend/main.py)"]
    API --> Explorer["React Risk Explorer (frontend/)"]
    Sample["Sample Data (mockData.js)"] --> Views["Alerts, Charts & Admin Views"]
```

## How Risk Scoring Works

Five independent modules in `ml/detectors/` evaluate every record in `govfund.db`, and `ml/risk_aggregator.py` combines their outputs into a composite score from `0` to `100` (capped at `100.0`):

1. **Possible Duplicate Work (`duplicate_detector.py`, up to 40 pts):** Computes TF-IDF (1-2 grams) cosine similarity within each `(state, category)` group and triggers `FLAG_POSSIBLE_DUPLICATE` when similarity exceeds `0.85`.
2. **Cost Anomaly (`cost_anomaly_detector.py`, up to 40 pts):** Combines grouped IQR (`Q3 + 1.5 * IQR` for groups with at least 10 works) and `IsolationForest(contamination=0.05)` on `[sanction_amount, days_to_sanction]`, plus a disbursement-vs-sanction check (`ratio > 1.5` and difference `> INR 50,000`). Triggers `FLAG_COST_ANOMALY_COMBINED`, `FLAG_COST_IQR_OUTLIER`, `FLAG_COST_IFOREST_OUTLIER`, or `FLAG_COST_OVERRUN`.
3. **Split Sanction and Guidelines (`split_sanction_detector.py`, up to 35 pts):** Deterministic rules checking Trust/Society cumulative grants against a INR 50 Lakh cap (`>= 90%`), annual out-of-constituency sanctions above INR 25 Lakh, and 3+ sanctions under INR 5 Lakh (INR 3.5L-4.99L) to the same agency within 14 days.
4. **Time Lag and Stagnation (`time_lag_detector.py`, up to 20 pts):** Deterministic rules checking sanction delay `> 365` days, uncompleted works `> 730` days after sanction (against reference date `2026-09-01`), or completion dates earlier than sanction dates.
5. **Fund Mismatch (`fund_mismatch_detector.py`, up to 35 pts):** Checks `max/min > 1.5` and absolute difference `> INR 50,000` between sanctioned and disbursed amounts (currently 0 hits in `govfund.db` because `ingest.py` separates those pairs before merging).

**Confidence score:** Stored in `works.confidence` as a heuristic indicator-agreement proxy (`0.55` to `0.95` based on how many detectors fired), not a statistical probability.

## Tech Stack

- **Backend API:** Python, FastAPI (`>=0.110.0`), Uvicorn (`>=0.28.0`), pandas (`>=2.0.0`), httpx (`>=0.27.0`), SQLite (`sqlite3`)
- **ML and Scoring:** pandas (`>=2.0.0`), NumPy (`>=1.24.0`), scikit-learn (`>=1.3.0`), RapidFuzz (`>=3.0.0` listed in `ml/requirements.txt`)
- **Frontend:** React (`^19.3.0`), Vite (`^8.3.0`), React Router (`^7.18.4`), Tailwind CSS (`^3.4.17`), Recharts (`^3.10.1`), Lucide React (`^1.48.0`), TypeScript (`~6.0.2`), PostCSS, Autoprefixer, clsx, tailwind-merge, canvas-confetti, prop-types

## Local Setup

A pre-scored SQLite database (`backend/db/govfund.db`) is already committed in the repository, so the API and frontend can run immediately without raw CSVs.

### 1. Install Python dependencies and run the API
```bash
pip install -r backend/requirements.txt
pip install -r ml/requirements.txt
cd backend
python main.py
```
The API listens on `http://localhost:8000` (interactive docs at `http://localhost:8000/docs`). To run the API endpoint tests:
```bash
cd backend
python test_api.py
```

### 2. Optional: Regenerate the database and risk scores from raw CSVs
Raw CSV files are gitignored and not included in the repository. To rebuild `backend/db/govfund.db` from MPLADS exports, place `Allocated Limit for Honble MPs.csv`, `Works Sanctioned.csv`, and `Works Completed.csv` inside `data/raw/`, then run from the repository root:
```bash
python backend/ingest.py
python ml/train_and_predict.py
```

### 3. Run the frontend
```bash
cd frontend
npm install
npm run dev
```
The Vite dev server starts on `http://localhost:3000` and connects to the backend at `http://127.0.0.1:8000`.

## Known Limitations

- **No labelled ground truth:** Precision, recall, and F1 scores are unknown because no verified fraud/anomaly labels exist for the dataset.
- **Template false positives:** Standard project descriptions recur across different villages. Only 5 duplicate candidate pairs were manually checked, and 3 of those 5 looked like false positives caused by generic scheme templates (`ml/VALIDATION_REPORT.md`).
- **Sparse groups and fixed cutoffs:** Cost IQR skips `(state, category)` groups with fewer than 10 records, and `time_lag_detector.py` compares open works against a hardcoded `2026-09-01` reference date.
- **Frontend-backend alignment gaps:** The UI fetches `/works?limit=500` (out of 9,624 rows), checks legacy flag names (`cost_outlier`, `possible_duplicate`, `delayed`, `fund_mismatch`) instead of `FLAG_*` keys on KPI summary tiles, and uses different tier cutoffs (`>= 71` / `40-70`) than `ml/` (`>= 66` / `31-65.9`).
- **Sample-data views:** Alerts, charts, predictive insights, and admin views are not wired to live backend data.

## Review Disclaimer

A flag, risk tier, or elevated score means only that a work record **needs human review**. Automated indicators highlight statistical outliers, text similarities, or rule thresholds and are **not** evidence of fraud or wrongdoing.

## Project Status and Team

GovFund Tracer was built as a team hackathon prototype for SIH PS26102 and is currently paused. The team collaborated across data ingestion, heuristic/ML risk scoring, the FastAPI service, and the React dashboard interface.
