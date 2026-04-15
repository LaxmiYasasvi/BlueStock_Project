# Workspace

## Overview

pnpm workspace monorepo using TypeScript (Node.js API) + Python (India Location API).

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Python version**: 3.11
- **Package manager**: pnpm (Node.js), pip (Python)
- **TypeScript version**: 5.9
- **Node.js API framework**: Express 5
- **Python API framework**: FastAPI + Uvicorn
- **Database**: PostgreSQL + SQLAlchemy (Python), Drizzle ORM (Node.js)
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts / Services

### API Server (Node.js/TypeScript)
- **Location**: `artifacts/api-server/`
- **Port**: 8080
- **Routes**: `/api/*`

### India Location API (Python/FastAPI)
- **Location**: `artifacts/india-api/`
- **Port**: 3000 (uses `PORT` env var, defaults to 3000)
- **Entrypoint**: `artifacts/india-api/start.sh`
- **Routes**: `/health`, `/states`, `/districts/*`, `/subdistricts/*`, `/villages/*`, `/docs`, `/redoc`
- **Data**: All India Villages Master List (Census 2011) — 296,130 villages
- **Workflow**: `artifacts/api-server: India Location API`

## India Location API Files

| File | Purpose |
|------|---------|
| `artifacts/india-api/main.py` | FastAPI app, lifespan handler, CORS, root endpoint |
| `artifacts/india-api/database.py` | SQLAlchemy engine, session factory, table creation |
| `artifacts/india-api/import_data.py` | Dataset loading from XLS/ODS, cleaning, DB insertion |
| `artifacts/india-api/api_routes.py` | All FastAPI route handlers (health, states, districts, etc.) |
| `artifacts/india-api/start.sh` | Entrypoint script — `cd`s to india-api/ and runs uvicorn |
| `artifacts/india-api/requirements.txt` | Python package dependencies |

## India Location API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| GET | `/states` | All 13 states |
| GET | `/districts/{state_id}` | Districts for a state |
| GET | `/subdistricts/{district_id}` | Subdistricts for a district |
| GET | `/villages/{subdistrict_id}` | Villages for a subdistrict |
| GET | `/docs` | Swagger UI (interactive docs) |
| GET | `/redoc` | ReDoc documentation |

## Database Tables (India API)

| Table | Description |
|-------|-------------|
| `country` | Single row: India |
| `state` | 13 states with MDDS STC codes |
| `district` | 240 districts linked to states |
| `subdistrict` | 1,947 subdistricts linked to districts |
| `village` | 296,130 villages/areas linked to subdistricts |

## Deployment

- **Target**: autoscale (defined in `.replit`)
- **India API production run**: `bash artifacts/india-api/start.sh`
- **Health check**: `GET /health`
- **Public domain**: `india-location-api--<username>.replit.app` after publishing

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `bash artifacts/india-api/start.sh` — run India Location API locally
- `pnpm --filter @workspace/api-server run dev` — run Node.js API server
