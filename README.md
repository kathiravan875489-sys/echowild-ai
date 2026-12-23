# EchoWild AI — OOTY HACKS Mission 02 + PS2 Ghost Population

**Discover the Unseen. Hear the Unknown.**
Created by Kathiravan A P · Team: Kathiravan A.P (Leader), Dhanush G, Prajith S M,
Kishore Raj D — Rathinam Technical Campus.

Wildlife sound + camera-trap evidence system that separates **known species
candidates**, **unknown biological candidates**, **environmental noise**
(rain/wind/machinery) and **uncertain** records — with evidence, never invented
confidence. Low confidence alone is never "unknown".

## Run it (Windows, one click)

Extract to a fresh short folder outside OneDrive (for example `C:\echowild`),
double-click **ECHOWILD-START-HERE.bat**, open **http://localhost:3001**.
First run installs frontend packages; the optional FastAPI backend starts if
Python is present — the frontend works fully without it. Ctrl+C stops.
Demo login (**demo-only**): `researcher@echowild.demo` / `demo1234`.

## What is inside

- **Dashboard** — outcome counters, health/trend, Dashboard, upload history.
- **AI Analysis Lab** — audio/photo upload, acoustic laboratory, camera-trap
  checks, species reference, validated dataset import (template + preview).
- **Live Listening** — live segments, marks, offline queue.
- **Unknown + Priority Queue** — unknown clusters, Fingerprint Card +
  Discovery Certificate, expert review with undo and audit trail.
- **Wildlife Map** — protected broad zones for sensitive locations.
- **Evaluation & Reports** — sample-set metrics, calibration,
  threshold trade-off, CSV/JSON/PDF reports.
- **Tools Lab** — voice-to-text, background highlight, note summary, auto PDF,
  smart form, Tamil/English key-UI toggle. All local, in-browser.
- **Ghost Population (PS2)** — sampling-bias correction on the official
  supplementary dataset (below), with a drag comparison slider
  (naive vs corrected on one scale), dataset explorer filters and a
  30-unit field-verification plan with CSV/PDF/print/copy-summary export.
- **AI Guide (EchoGuide)** — floating assistant, English/Tanglish/Tamil,
  local knowledge by default; optional real AI with your own free API key in
  server env (never paste keys in chat).
- Fullscreen view (Alt+P), offline PWA, full English UI.

## Ghost Population findings

Dataset: 120 sites (60 CAL + 60 BLIND), 10 species, waves W0–W3, 5,760
surveys, 57,600 detector rows, 4,800 occupancy cells. Occupancy model fitted
**only on CAL**; BLIND analysed independently.

- From W2, survey effort collapses (106 → 73 active min) and firmware F2
  (55.6% of surveys) more than doubles false positives (3.9% → 8.8% on CAL).
- Naive trends invent recoveries: **SOUTH naive +13.0 points, corrected −3.3**.
  Hidden loss: **SP07 naive +1.7, corrected −17.3**.
- CAL validation: posterior AUC **0.949** / Brier **0.088** vs naive
  ever-detected AUC 0.744 / Brier 0.255.
- **Field-verification plan:** exactly 30/30 resource units across 25 sites,
  at least 2 per region. Downloads in-app: posterior CSV, plan CSV/PDF,
  summary JSON. Full report: `docs/GHOST-POPULATION-REPORT.md`.
  Reproduce offline: `python3 backend/scripts/ghost_population.py <dataset_dir>`.

## Honest limits

- Local analysis is a **documented heuristic, not trained ML**. Scores are
  signal-quality heuristic scores, not model confidence.
- Sample/demo records are labelled; metrics are sample-set only,
  not field accuracy.
- PS2 dataset is **synthetic supplementary**; posterior occupancy is a
  **model estimate**, not confirmed presence/absence.
- Unknown = biological candidate only; expert verification required.
- BirdNET/DINOv2 are **Not configured** until models are installed in the
  backend; the UI never fakes them. Multi-user cloud sync needs a Supabase
  project/keys (optional migrations in `supabase/`).

## Tools actually used

Next.js, React, TypeScript, Tailwind CSS, Motion, Lucide React, Leaflet,
Recharts, Fuse.js, jsPDF, WaveSurfer.js; FastAPI backend (optional).
Unused libraries were pruned and are not claimed as installed.

## Layout

- `frontend/` — Next.js app (8 sections + landing + login/profile)
- `backend/` — optional FastAPI + DSP, tests, scripts
- `data/ghost-population/` — PS2 supplementary dataset CSVs
- `docs/` — API, dataset, deployment, models, testing, troubleshooting,
  Ghost Population report
- `supabase/` — optional production migrations (no keys needed locally)

## Verify

```bash
cd frontend && npm run lint && npm run typecheck && npm test && npm run build
cd backend && python -m pytest tests -q
```

## Tools used (from the project tool catalog)

Used: GSAP + Lenis (cinematic motion/smooth scroll, reduced-motion safe),
Motion, Lucide, Leaflet (map), Recharts (charts), Fuse.js (explorer search),
jsPDF (field-plan PDF), WaveSurfer (audio). Design guidance applied from
Hallmark, Taste Skill, UI/UX Pro Max, Unslop and Jakub's Skills (reference
only). Architecture diagram: `docs/architecture.svg`.

Skipped honestly: voice/telephony stacks and service/API tools that need
accounts, keys or paid credits — not configured for this submission;
everything above runs offline with no keys.
