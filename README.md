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

Outputs

- [outputs]/(department_kpis.csv): department-level KPIs (average rating, tasks, total hours, absence rate).
- `outputs/performance_summary.csv`: per-employee aggregates (total tasks, hours, projects, absences, tasks/hour).
- `outputs/daily_productivity.csv` (created by SQL): day-wise workload and productivity metrics used for sampling plots.
- `outputs/charts/avg_rating_by_department.png`: bar chart of average department ratings.
- `outputs/charts/performance_vs_hours.png`: scatter plot (daily tasks vs hours worked).
- `outputs/charts/task_completion_rate.png`: histogram of `tasks_per_hour` distribution.

Project details

- Data schema: see `src/create_db.py` (table `employees`) — columns include `employee_id`, `date`, `tasks_completed`, `hours_worked`, `rating`, `projects`, `absences`.
- SQL feature-engineering: `src/queries.sql` creates views (`department_kpis`, `employee_summary`, `daily_productivity`) so the Python analysis simply reads those tables.
- Visualization: `src/utils.py` contains simple Matplotlib helpers; charts are PNGs written to `outputs/charts/`.
- Customization: tweak `src/queries.sql` to change KPI definitions, or edit `analyze_performance.py` to produce additional charts or export formats.

Example visualizations

Below are the generated charts (PNG) stored in `outputs/charts/` — they are committed to the repo so GitHub will render them.

![Average Rating by Department](outputs/charts/avg_rating_by_department.png)

![Performance vs Hours (Daily Tasks vs Hours)](outputs/charts/performance_vs_hours.png)

![Task Completion Rate (Tasks per Hour)](outputs/charts/task_completion_rate.png)

If you want me to push this project to a new remote repository, provide the Git remote URL (HTTPS or SSH) and I'll add it and push the initial commit.

---
Generated with care for reproducible HR analytics.
