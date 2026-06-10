# athletic_form_monitor (ShadowBoxing)

**Local-first movement evaluation and progress tracking engine** for shadow boxing.

ShadowBoxing evaluates known, calibrated moves; records performance metrics; tracks improvement over time; and generates reports and analytics. Real-time coaching is optional and secondary.

## Install

**Full guide:** [docs/INSTALL.md](docs/INSTALL.md)

### Quick start (Windows)

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
python scripts\setup.py
```

Then run backend + frontend:

```powershell
# Terminal 1 — from backend/, venv active
uvicorn app.main:app --reload

# Terminal 2 — from frontend/
npm run dev
```

Open `http://localhost:5173`

### Launch both servers (root folder)

```powershell
# From repo root — opens backend + frontend in two windows
.\launch.ps1

# First-time or after clone — install deps + model, then launch
.\launch.ps1 -Setup
```

Double-click `launch.bat` on Windows, or run `./launch.sh` on macOS/Linux.

### What gets installed where

| Component | Location |
|-----------|----------|
| Python packages (mediapipe, etc.) | `backend/.venv/` |
| MediaPipe pose model | `backend/models/pose_landmarker_lite.task` |
| Node packages | `frontend/node_modules/` |
| SQLite database | `backend/data/shadowboxing.db` |

The MediaPipe **Python package** is installed via pip; the **pose model file** (`.task`) is downloaded separately — see [docs/INSTALL.md](docs/INSTALL.md).

## Tests

```powershell
cd backend
.venv\Scripts\activate
pytest
```

## Documentation

**Start here:** [docs/product-spec.md](docs/product-spec.md) — product definition, core concepts, analytics requirements

| Doc | Purpose |
|-----|---------|
| [docs/product-spec.md](docs/product-spec.md) | Canonical product definition |
| [docs/INSTALL.md](docs/INSTALL.md) | Install & troubleshooting |
| [docs/architecture.md](docs/architecture.md) | System design |
| [docs/integration-map.md](docs/integration-map.md) | Module boundaries |
| [docs/technique-definition-method.md](docs/technique-definition-method.md) | Calibration Profile workflow |
| [docs/creating-and-loading-techniques.md](docs/creating-and-loading-techniques.md) | Move module implementation |
| [docs/technique-plugin-contract.md](docs/technique-plugin-contract.md) | Move module API reference |
| [docs/Jira Tickets Append.md](docs/Jira%20Tickets%20Append.md) | Canonical schemas & tickets |
| [docs/Jira Tickets.md](docs/Jira%20Tickets.md) | Full ticket backlog |

## Deferred After MVP

See [docs/DEFERRED.md](docs/DEFERRED.md) and [docs/Jira Tickets Append.md](docs/Jira%20Tickets%20Append.md).

## Calibration (before move modules)

Record and analyze landmark traces to build Calibration Profiles — no move modules required:

```powershell
cd backend
.venv\Scripts\activate
python scripts/record_landmark_trace.py --duration 60 --output data/traces/guard_calibration_trace_01.json
python scripts/summarize_landmark_trace.py data/traces/guard_calibration_trace_01.json --print
```

See [docs/technique-definition-method.md](docs/technique-definition-method.md).
# ShadowBoxing
