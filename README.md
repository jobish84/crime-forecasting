# Crime Forecasting through Urban Profile Clustering

Final-year project by **Modou Lamin Jobe (IT 401)**.

The idea is simple. Towns and regions in The Gambia are grouped with K-means using nine socioeconomic features (population density, unemployment, income, education, infrastructure, police posts, hospitals, schools and markets). Then a Ridge regression forecasts how many incidents each area is likely to record over the next three months.

All the data that ships with the project is synthetic. Every seeded incident is marked `SYNTHETIC` in the database and the interface shows a banner saying so. This is not a Gambia Police Force system and the numbers should not be quoted as real crime statistics.

## Features

- Login with role-based access (administrator, data analyst, police officer)
- Dashboard with incident counts, trend, risk level and recent incidents
- Recording and editing incidents
- Leaflet map of The Gambia with areas coloured by cluster risk
- K-means clustering with elbow curve, silhouette scores and cluster profiles
- Three-month forecast compared against a "same as last month" baseline
- CSV and PDF report downloads
- User management (administrators only)

There is no self-registration. An administrator creates every account from the Users page.

## Getting started

The full guide for Windows, macOS and Linux is in [docs/SETUP.md](docs/SETUP.md).

### With Docker

Install Docker Desktop or Docker Engine with Compose v2, then from this folder:

```bash
docker compose up --build
```

Open http://localhost:3000. On the first start the API creates the tables and loads the synthetic data.

### Without Docker

You need Python 3.12, Node.js 22 and PostgreSQL 16. Follow Option B in the setup guide. If you cannot install PostgreSQL, leave `DATABASE_URL` empty and the API will use a SQLite file instead.

## Demo accounts

| Role | Username | Password | Can do |
| --- | --- | --- | --- |
| Administrator | `admin` | `ChangeMe-Admin-401` | Everything, including creating users |
| Data analyst | `analyst` | `ChangeMe-Analyst-401` | Clustering, forecasting, CSV import, incidents |
| Police officer | `officer` | `ChangeMe-Officer-401` | Record incidents, view map, clusters, forecasts and reports |

These are the defaults from `.env.example` and `seed.py` prints them again when it runs. Change them before letting anyone else use the system.

## Project layout

| Folder / file | What it is |
| --- | --- |
| `frontend/` | React 18, TypeScript, Vite and Tailwind |
| `backend/app/` | Flask REST API, served under `/api` |
| `backend/app/ml/` | K-means and Ridge regression code |
| `backend/migrations/` | Alembic migration that creates the tables |
| `backend/seed.py` | Creates the demo accounts, areas, incidents and first model run |
| `data/templates/` | CSV templates for importing real data |
| `docker-compose.yml` | Postgres, API and web containers |

The frontend runs on port 3000 and sends `/api` requests to the backend on port 5000. In Docker, nginx does the same job.

## Database

The main tables are `roles`, `users`, `crimes`, `crime_categories`, `urban_areas`, `urban_profiles`, `clustering_runs`, `clusters`, `cluster_assignments`, `forecasts`, `audit_logs` and `notifications`.

Crime rate is deliberately not one of the nine profile features. The clustering only describes what a place is like. Linking that to incident counts is the job of the forecast.

Severity (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) and status (`REPORTED`, `UNDER_INVESTIGATION`, `CLOSED`) are stored as plain text so the same migration works on both PostgreSQL and SQLite.

## How the models work

**Clustering.** The nine features are standardised and K-means is run for K from 2 to 6 (never more than the number of areas minus one). The K with the best silhouette score is kept, and a tie goes to the smaller K. Inertia is saved so the elbow chart can be drawn, and you can also enter a K yourself on the Clusters page. Each cluster is then labelled LOW, MEDIUM or HIGH risk based on the average monthly incidents of its areas.

**Forecasting.** The Ridge model (`alpha = 1`) uses the last three monthly counts, a sine and cosine of the month, the nine profile features and the cluster. The last three months are held back for testing, and MAE and RMSE are compared with a baseline that just repeats the previous month. Future months are predicted one at a time. An area's risk level comes from the 40th and 75th percentiles of its own history.

On the synthetic data (22 areas, January 2024 to November 2026) the best K is 3, which matches the three groups the data was generated from. The hold-out MAE is around 4.1 incidents, compared with about 6.1 for the baseline. The actual numbers are shown on the Forecast page. [docs/EXPLAINER.md](docs/EXPLAINER.md) explains the method in more detail.

## Importing real data

Import the profiles first, then the incidents. The column lists and both ways of importing (browser upload or `backend/scripts/import_csv.py`) are in [docs/SETUP.md](docs/SETUP.md). Templates are in [data/templates/profiles.csv](data/templates/profiles.csv) and [data/templates/crimes.csv](data/templates/crimes.csv). Imported rows are marked `IMPORTED`. Only load real police data if you have permission, and change the demo passwords first.

## Tests

Backend (from `backend/` with the virtual environment active):

```bash
pytest
ruff check .
```

Frontend (from `frontend/`):

```bash
npm run lint
npm run build
```

## Limitations

- Incidents are recorded where policing happens, so the data reflects police activity as well as crime. A high forecast is not a reason to suspect the people living in an area.
- The silhouette score is measured on the same data the model was trained on, so it helps pick K but does not prove how well the clusters would work on new towns.
- K-means assumes roughly round clusters. A density-based method like OPTICS would be a good next step.
- The population and income figures in the seed data are made up and are not from the Gambia Bureau of Statistics.
