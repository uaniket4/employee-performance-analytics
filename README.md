# Employee Performance Analytics (SQL + Python)

This repository analyzes employee performance and departmental productivity using SQLite for KPI aggregation and Python for analytics and visualization. It produces CSV summaries and charts for easy sharing with HR and leadership.

Contents

- `data/` — source CSV (`employees.csv`)
- `src/` — scripts: `create_db.py`, `analyze_performance.py`, `utils.py`, `queries.sql`
- `outputs/` — generated CSVs and charts

Quick start

1. Create a virtual environment and activate it:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Load data into SQLite:

```bash
python src/create_db.py --csv data/employees.csv --db hr.db
```

4. Run the analysis (CSV reports + charts will be written to `outputs/`):

```bash
python src/analyze_performance.py --db hr.db --sql src/queries.sql --outdir outputs
```

Repository notes

- The SQL in `src/queries.sql` builds views and selects the three analysis tables used by the Python script.
- Visualization helpers live in `src/utils.py` and output PNGs into `outputs/charts/`.

If you want me to push this project to a new remote repository, provide the Git remote URL (HTTPS or SSH) and I'll add it and push the initial commit.

---
Generated with care for reproducible HR analytics.
