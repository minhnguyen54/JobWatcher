# Labor Market Forecast Dashboard

Interactive React dashboard for exploring sector-level U.S. employment growth forecasts using macroeconomic indicators and a Python machine-learning backend.

## Overview

Labor Market Forecast Dashboard is a portfolio-ready frontend for monitoring U.S. job-market signals. The application presents macroeconomic indicators, sector-level growth predictions, trend labels, and occupation context so users can connect economic data to practical career and workforce planning questions.

The frontend is built with React and Vite and is prepared for GitHub Pages deployment. It can run entirely in demo mode with fallback data, or connect to Python CGI endpoints that load trained models and return live sector forecasts.

## Key Features

- Sector forecast selector for Total Nonfarm, Construction, and Professional & Business Services.
- Live prediction calls to a Python CGI backend when `VITE_API_BASE` is configured.
- Demo-mode fallback data so the dashboard remains usable without private backend access.
- Macro snapshot cards for unemployment rate, CPI, federal funds rate, and labor-force participation.
- Forecast trend visualization, sector summary cards, and occupation/wage context.
- GitHub Pages workflow for automated frontend deployment.

## Tech Stack

- **Frontend:** React 19, Vite 7, JavaScript, CSS
- **Routing dependency:** React Router DOM
- **Tooling:** ESLint, npm, GitHub Actions
- **Backend examples:** Python CGI, pandas, joblib, trained regression/classification models
- **Data/model context:** FRED-style macroeconomic indicators and sector employment features

## Setup and Run

Requirements:

- Node.js 20 or newer
- npm
- Optional backend runtime: Python 3 with `pandas` and `joblib`

Install frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Run lint checks:

```bash
npm run lint
```

## Environment Variables

Create a local `.env` file from `.env.example` when connecting the frontend to a backend:

```bash
cp .env.example .env
```

| Variable        | Required | Description                                                                                   |
| --------------- | -------- | --------------------------------------------------------------------------------------------- |
| `VITE_API_BASE` | No       | Base URL for the hosted Python CGI endpoints. Leave empty to use frontend demo fallback data. |

Example:

```bash
VITE_API_BASE=https://example.edu/~username/cgi-bin
```

Do not commit real `.env` files. If `.env` is already tracked in Git, remove it from version control while keeping the local file:

```bash
git rm --cached .env
```

## Project Structure

```text
.
├── .github/workflows/deploy.yml    # GitHub Pages deployment workflow
├── backend_examples/               # Example Python CGI endpoints for the model backend
├── public/                         # Static assets served by Vite
├── src/
│   ├── App.jsx                     # Main dashboard application
│   ├── App.css                     # Dashboard styling
│   ├── index.css                   # Global CSS reset/base rules
│   ├── main.jsx                    # React entry point
│   ├── components/                 # Legacy/placeholder component files
│   └── pages/                      # Legacy/placeholder page files
├── .env.example                    # Safe environment variable template
├── eslint.config.js                # ESLint configuration
├── index.html                      # Vite HTML entry
├── package.json                    # Frontend scripts and dependencies
├── package-lock.json               # Locked npm dependency graph
└── vite.config.js                  # Vite configuration and GitHub Pages base path
```

## Dependency Notes

The frontend dependency manifest is already present:

- `package.json`
- `package-lock.json`

The Python files in `backend_examples/` are deployment examples rather than a packaged backend application. If the backend becomes part of this repository, add a dedicated `requirements.txt` or `pyproject.toml` for:

```text
pandas
joblib
scikit-learn
```

The current Python examples assume model artifacts and processed datasets exist on the hosted server, not inside this frontend repository.

## Future Improvements

- Add a documented backend package with reproducible model training and evaluation scripts.
- Replace hard-coded demo macro values with a public sample dataset or a documented mock API fixture.
- Add unit tests for API response normalization and dashboard rendering.
- Add loading/error UI that distinguishes backend downtime from demo mode.
- Add a project-specific favicon and remove unused starter assets.
- Add model performance metrics, data source dates, and limitations for more transparent forecasting.

## Author

Created by Minh as an applied software engineering and labor-market analytics project.
