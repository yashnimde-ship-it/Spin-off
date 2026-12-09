# Manganese Prospectivity & MOIL Production Intelligence

**Smart India Hackathon 2026, problem SIH26009** (Ministry of Steel / MOIL Limited)

An end-to-end ML system for India's largest manganese producer. It answers three questions:

| Question | How it's answered |
|---|---|
| **Where is manganese likely to be found?** | Prospectivity mapping: a positive-unlabelled (PU) XGBoost model on Sentinel-2 satellite imagery, terrain and autoencoder features, explained with SHAP |
| **How much will MOIL's region produce?** | Production forecasting on a 123-month series parsed from Indian Bureau of Mines (IBM) bulletins. Seasonal-naive serves short horizons and Prophet serves 12 months, each chosen by backtest |
| **Will next month fall short, why, and what should be done?** | An XGBoost shortfall-risk classifier with SHAP explanations feeds a rules engine that recommends corrective actions |

All three pipelines are served by one **FastAPI** backend and explored through a **Next.js** analyst workbench with an interactive prospectivity map.

---

## Features

- **Prospectivity heatmap** over the Sausar belt (Maharashtra / Madhya Pradesh). You can switch between geological and occurrence-buffer masks, and every score comes with its SHAP contributions.
- **Point scoring:** click any coordinate or one of the 10 operating MOIL mines to see its raw score, screened score, mask decision and the features behind it.
- **Production forecast** with backtested prediction intervals. The API reports the intervals' real coverage instead of a nominal figure.
- **Shortfall risk gauge** and **corrective-action recommendations**, with human review and an audit trail.
- **Honest data provenance:** each mine coordinate carries a confidence tier and a source. In fixture mode the frontend labels itself as demonstration data, and a backend field that changes shape raises an error instead of rendering silently.
- **283 automated tests** (pytest).

## Architecture

```
 External data                     Offline pipeline (src/data, src/models)            Serving
 ───────────────                   ─────────────────────────────────────             ─────────
 Sentinel-2 L2A (STAC)     ─┐      ingest/      download + load                        FastAPI (src/api)
 Copernicus DEM            ─┤      preprocess/  features, PDF parsing, OCR      ──►    26 operations
 IBM MSMP bulletins (PDF)  ─┼──►   models/      autoencoder, PU-XGBoost,                    │
 IMD / Open-Meteo rainfall ─┤                   Prophet, shortfall classifier,              ▼
 NGDR / GSI boreholes      ─┤                   recommendations rules            Next.js workbench
 USGS + GA foreign deposits─┘                          │                          (frontend/)
                                                       ▼
                                   Supabase Postgres + PostGIS · Parquet · GeoTIFF · model pickles
```

For the full design (data flows, model versions, integrity rules), see [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`SYSTEM_DESIGN.md`](SYSTEM_DESIGN.md).

## Tech stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2, GeoAlchemy2 |
| **Database** | Supabase Postgres + PostGIS |
| **Geospatial** | rasterio, rioxarray, xarray, geopandas, shapely, pyproj, pystac-client, stackstac |
| **ML** | PyTorch (convolutional and domain-adversarial autoencoders), XGBoost, scikit-learn, SHAP, Prophet |
| **Document extraction** | pdfplumber, pypdf, pypdfium2, Tesseract OCR |
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Radix UI, Mapbox GL / MapLibre GL, Recharts, Zustand, Zod, GSAP |
| **Quality** | pytest, ruff, mypy, Vitest, Playwright |

---

## Getting started

### Prerequisites

- **Python 3.11**
- **Node.js 18+** (for the frontend)
- About 1 GB of disk space for the model and data artifact bundle

### 1. Backend

```bash
git clone https://github.com/yashnimde-ship-it/Spin-off.git
cd Spin-off

python -m venv .venv
.venv\Scripts\activate            # Windows
# source .venv/bin/activate       # macOS / Linux
pip install -r requirements.txt   # Prophet compiles Stan on first import, so this is slow
```

### 2. Download the trained models and data

Trained models, processed data and satellite rasters are too large for git. They ship as a release bundle:

```bash
curl -L -o moil_artifacts_bundle.tar.gz \
  https://github.com/yashnimde-ship-it/Spin-off/releases/download/v0.2-artifacts/moil_artifacts_bundle.tar.gz
tar -xzf moil_artifacts_bundle.tar.gz
```

Extract it at the repo root. [`BOOTSTRAP.md`](BOOTSTRAP.md) lists all 18 files, what breaks without each one, and how to regenerate them.

> The published `v0.2-artifacts` release predates the two operational rasters. Without them, `/predict/*` and `/prospectivity/heatmap` can't render. See BOOTSTRAP.md.

### 3. Configure (optional)

```bash
cp .env.example .env
```

`DATABASE_URL` (Supabase Postgres) is **only** needed for `/priors`, `/boreholes`, `/foreign` and `/shortfall/risk`. The forecast, mines, production-history and heatmap endpoints work without it.

### 4. Run the API

```bash
python scripts/run_api.py
# or: uvicorn src.api.main:app --reload --port 8000
```

Interactive API docs: http://127.0.0.1:8000/docs

### 5. Run the frontend

```bash
cd frontend
npm install
cp .env.example .env.local        # set NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000 for live data
npm run dev
```

Open http://localhost:3000.

- **Without** `NEXT_PUBLIC_API_BASE_URL`, the app runs in **fixture mode**: a self-contained demo, clearly labelled as such.
- **Without** `NEXT_PUBLIC_MAPBOX_TOKEN`, the map falls back to MapLibre on an open basemap. Everything still works; only the satellite imagery is missing.

### Tests

```bash
pytest -q                          # backend: expect 283 passed, 1 skipped
cd frontend && npm test            # frontend unit tests (Vitest)
```

---

## API overview

| Area | Endpoints |
|---|---|
| Prospectivity | `POST /predict/point`, `GET /prospectivity/heatmap`, `GET /masks` |
| Production | `GET /forecast`, `GET /forecast/history`, `GET /production/history`, `POST /forecast/retrain` |
| Risk & actions | `GET /shortfall/risk`, `GET /recommendations`, `GET /dashboard/summary` |
| Reference data | `GET /mines`, `GET /mines/{name}`, `GET /boreholes`, `GET /priors`, `GET /foreign` |
| Training | `POST /train`, `GET /train/{task_id}` |

Full request and response contracts: [`docs/phase_4/api_contracts.md`](docs/phase_4/api_contracts.md).

## Frontend routes

| Route | Purpose |
|---|---|
| `/` | Landing story: the case for the system in ten chapters |
| `/operations` | Command center: vital signs, forecast and risk, review queue |
| `/explorer` | Prospectivity map: heatmap, masks, mines, model targets, SHAP |
| `/mines` | Mine fleet roster with coordinate provenance |
| `/production` | Forecast intervals, shortfall gauge, evidence |
| `/actions` | Corrective actions, human review, audit trail |
| `/assets`, `/compliance`, `/feedback`, `/pipeline`, `/reports`, `/admin` | Supporting modules |

## Project structure

```
Spin-off/
├── src/
│   ├── api/            FastAPI app and routers
│   ├── data/           ingest/ (downloads, loaders), preprocess/ (features, PDF/OCR), masks/
│   ├── models/         prospectivity/, forecast/, shortfall/, recommendations/
│   ├── db/             SQLAlchemy models and session
│   ├── reference/      MOIL mine reference data
│   └── config/         settings and constants
├── frontend/           Next.js analyst workbench
├── scripts/            run_api.py, load_all.py, migrations/, diagnostics/
├── tests/              pytest suite
├── notebooks/          exploration and smoke tests
└── docs/               API contracts, design notes, known issues
```

## Data sources

- **India:** 46 real boreholes, 490 NGDR national records, surface XRF samples and block-level grade priors (GSI / NGDR); IBM monthly mineral production bulletins; IMD rainfall; MOIL public disclosures.
- **Foreign analogues:** 1,333 deposits from Geoscience Australia and USGS, used for pretraining.
- **Imagery:** Sentinel-2 L2A and the Copernicus GLO-30 DEM.

## Known limitations

- Scoring covers the Sausar mosaic plus the Gumgaon strip. Points elsewhere return 404.
- Forecast 80% intervals cover 60–71% of outcomes in backtests, and the API reports that real figure.
- The recommendation rules are hand-written (`confidence: rule_based`) and haven't been validated against outcomes.

See [`docs/known_issues.md`](docs/known_issues.md) for the full list with evidence.

## Contributing

1. Read [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`docs/phase_4/api_contracts.md`](docs/phase_4/api_contracts.md) before changing any endpoint. The frontend validates every response with strict Zod schemas.
2. Create a feature branch, then run `pytest -q` and `ruff check .` before you open a PR.
3. Never commit `.env`, model artifacts or raw data. They're gitignored and distributed through the release bundle.
