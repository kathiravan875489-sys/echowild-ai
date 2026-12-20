# EchoWild AI v10.1 — Hydration Fix (Unique + AI Guide Edition) (sapphire/gold, 7 pages)

> **Run it (Windows, one click):** extract this zip to a **fresh, short folder outside OneDrive**
> (for example `C:\echowild-v10-1`), double-click **`ECHOWILD-START-HERE.bat`**, then open
> **http://localhost:3001**. The bat installs frontend packages on first run, starts the optional
> FastAPI backend on port 8000 if Python is present (the frontend works fully without it), and
> opens your browser. Keep the black window open while presenting; Ctrl+C stops it.
>
> Fallback (terminal): `cd frontend` then `npm ci` then `npm run dev -- -p 3001`, open http://localhost:3001.
> Root `package.json` scripts delegate to `frontend/` (`npm run dev` at the top also works after `npm run install:frontend`).
>
> Demo login (**demo-only**, local session): `researcher@echowild.demo` / `demo1234`.
> Team: **Kathiravan A.P (Leader) · Dhanush G · Prajith S M · Kishore Raj D — Rathinam Technical Campus.**
> Look for the **v10.1** badge and the **Tools Lab** nav item on the landing page, sidebar and dashboard banner to confirm the version.

## What's new in v10.1 (hydration fix)
- Fixed React hydration error in the waveform (`widgets.tsx` WaveBars): bar heights/opacity
  (and fingerprint/gauge SVG values) are now rounded to fixed decimals, so server HTML and
  client styles match byte-for-byte. No feature changes. Version 10.1.0.

## What's new in v10 (unique + AI Guide)
- **EchoGuide AI Guide** floating chat on every page: ask doubts, step-by-step how-to-use guidance, Tanglish / English / Tamil toggle, suggestion chips. Local knowledge base by default (honest label); optional real AI if you set your own Gemini/Groq/OpenRouter key in server env — never paste keys in chat.
- **Unknown Species Fingerprint Card + Discovery Certificate**: deterministic fingerprint ID, sound-signature visual, evidence traits, royal sapphire/gold certificate download. Unknown = biological candidate only, expert verification required, not a confirmed new species.
- Royal sapphire/gold, no green. Local heuristic, demonstration-set metrics only.

## What's new in v9 (royal judge polish)
- **Royal sapphire/gold retheme, no green dominance** (forest topic, royal look): deep sapphire panels, gold accents, ivory text; light mode sapphire/ivory.
- **Presentation Mode** (header button or Alt+P): fullscreen, larger projector type, high-contrast focus; Esc exits. Judge Demo, dataset import, Unknown Queue, Map and Tools Lab preserved.
- **Judge Q&A quick answers** on Dashboard (honest heuristic, demo metrics, unknown != new species, official dataset import).
- A11y/perf: skip-to-content link, visible focus, reduced-motion, lazy map, aria labels.
- Version 9.0.0. Demo login (demo-only): researcher@echowild.demo / demo1234.

## What's new in v8 (50-tools ideas, built locally + layout develop)
- **Tools Lab** (new page, Alt+7): voice-to-text (Web Speech API, Tamil/English, typed fallback),
  camera-trap background highlight (canvas segmentation heuristic, before/after, PNG download),
  field-note transcribe + local extractive summary/keywords/action items,
  auto report PDF generated locally, smart conditional observation form,
  research notes with local summary, Tamil/English key-UI toggle.
  Inspired by Wispr Flow / Remove.bg / Otter / Gamma / Tally / Notion AI / DeepL —
  honest: no external service is called or claimed; everything runs in the browser.
- **Layout develop:** wider 1400px content, premium spacing/hierarchy, mountain hero strips,
  projector-readable type, mobile overflow 0.
- Version 8.0.0. Demo login (demo-only): researcher@echowild.demo / demo1234.

## What's new in v7 (judge demo focus)
- **Judge Demo guided flow** on the Dashboard: 6 cinematic steps (one per page) with what-to-say,
  what-to-click, progress, elapsed timer, auto-advance (15s/step), Back/Next, step dots, ←/→ keys.
- **Official dataset import readiness** in AI Analysis Lab and Evaluation & Reports: CSV/JSON
  template download, upload validation with clear per-row errors, duplicate skipping, preview
  table, import only on confirmation. The official dataset plugs in with no code change.
- **Animated verdict reveal + heuristic gauge** in Analysis (labelled: signal-quality heuristic,
  not ML confidence), unknown-cluster bubble visual, pulsing unknown map pins + evidence drawer,
  dashboard animated counters + biodiversity signal index/trend (labelled demonstration index),
  live level meter + spectrogram polish, keyboard shortcuts (Alt+1…6, ?, Esc), print-ready reports.
- Polish: loading skeletons, empty/error/retry states, focus-visible rings, aria labels,
  reduced-motion support, mobile layout with no horizontal overflow. Map loads lazily.
- Version 7.0.0 (frontend + root package.json, backend `/health` reports 7.0.0).

**Kept (6 pages):** Dashboard, AI Analysis Lab, Live Listening, Unknown + Priority Queue,
Wildlife Map, Evaluation & Reports (+ login/profile). Mountain video hero and dark forest design preserved.
**Removed in v7:** nothing. **Merged:** dataset import is one shared component used in Analysis and
Evaluation; the old inline import was replaced by it. Earlier removals/merges (EcoGPT, duplicate
Analytics, Camera Trap + Species Library into Analysis Lab, Settings & Admin into Profile) unchanged.
Previous version backup: `echowild-ai-OOTY-HACKS-v6-features.zip`.

**Tools actually used (ANBU subset):** Next.js, React, TypeScript, Tailwind CSS, Motion, Lucide,
Recharts, Leaflet, WaveSurfer.js (declared), Vitest, ESLint; FastAPI backend. The wider ANBU catalog
is saved reference material — not all of it is installed in this project.

**Honest live vs local:** default analysis is a **local heuristic, not trained ML**. BirdNET/DINOv2
are **Not configured** until installed in the backend; the UI never fakes them. All metrics are
computed from the labelled demonstration/sample set with support counts — not field accuracy.

---
> v3: golden Nilgiri mountain video hero background (user-supplied clip, compressed 11 MB to ~0.46 MB, muted autoplay loop, poster + reduced-motion/data-saver fallback) and mountain dashboard banner. All 10 focused pages and features unchanged.


Pruned to **6 essential pages**. Core flow: Dashboard → AI Analysis Lab (audio + camera trap + species reference) → Live Listening → Unknown + Priority Queue → Wildlife Map → Evaluation & Reports. Settings & Admin live inside Profile.

- **Kept (6):** Dashboard, AI Analysis Lab, Live Listening, Unknown + Priority Queue, Wildlife Map, Evaluation & Reports (+ login/profile).
- **Merged:** Camera Trap + Species Library + Acoustic Laboratory → AI Analysis Lab · Research Investigation → Unknown + Priority Queue · Scientific Reports → Evaluation & Reports · Settings & Admin → Profile.
- **Removed:** EcoGPT Assistant page and duplicate Analytics charts (Dashboard already shows the same records). Old links redirect to the merged page — no dead links.
- **Removed:** duplicate standalone pages only; no useful feature deleted. Old URLs redirect to merged pages.
- Backend, fixes and tests preserved. Run: double-click `ECHOWILD-START-HERE.bat`, open http://localhost:3001.

---

# EchoWild AI — Beyond the Canopy (OOTY HACKS Mission 02)
Wildlife sound + camera-trap evidence system that separates **KNOWN** species,
**UNKNOWN BIOLOGICAL CANDIDATE** calls, **ENVIRONMENTAL NOISE** (rain/wind/
machinery) and **UNCERTAIN** — with evidence, never invented confidence.
Low confidence alone is never "unknown".

## Honesty box (read first)
- Default pipeline = real CPU DSP (scipy/numpy STFT, band embeddings,
  harmonicity, heuristic noise rules) + Pillow image quality + sklearn DBSCAN.
- Species references are **synthetic demo prototypes**, labelled everywhere.
  No trained species model, no real field dataset bundled (docs/DATASET.md).
- BirdNET / PyTorch / DINOv2 / librosa / OpenCV / LLM are **adapters**:
  `not_configured` until you install them (licences in docs/MODELS.md);
  inference is never faked. MP3/FLAC need librosa/soundfile; WAV works zero-env.
- Evaluation numbers are computed live from the synthetic demo set — pipeline
  verification, not field accuracy. Processing time is measured per analysis.

## One-click start (backend, zero-env SQLite)
Windows: `.\scripts\start.ps1` · Linux/macOS: `./scripts/start.sh`
→ http://localhost:8000/docs · health http://localhost:8000/health
Demo logins: officer/researcher/expert/admin@echowild.demo / demo1234
Roles: Forest Officer, Researcher, Wildlife Expert, Admin (no self-privilege;
sensitive coordinates rounded except Officer/Admin).
Frontend: see frontend/ (separate build) — API contract in docs/API.md,
`NEXT_PUBLIC_API_URL=http://localhost:8000`.

## Layout
backend/ FastAPI+Pydantic (app/main.py API, app/dsp.py signal processing,
app/adapters/ heavy-model adapters, tests/ 21 pytest tests, scripts/)
supabase/ production migrations (20 tables, RLS, storage) — optional, no keys locally
docs/ API · MODELS · DATASET · DEPLOYMENT · TESTING · TROUBLESHOOTING · COMPLETION-REPORT
docker-compose.yml · .env.example (all optional)

## Verify
`cd backend && .venv/bin/python -m pytest tests -q` → 21 passed (15 mandatory).


## v6 feature improvements (focused, no new pages)
- **AI Analysis Lab:** per-file progress with stage labels; Play Evidence plays the
  exact segment of your upload with the spectrogram highlight on that segment;
  original vs gently-denoised processed copy compare (original never changed).
- **Live Listening:** timer with pause/resume (paused time not counted),
  automatic detection timeline segments from the live level, manual marks.
- **Unknown + Priority Queue:** computed priority score with a "Why this
  priority?" factor breakdown (novelty, signal quality, repetition, urgency);
  expert approve / confirm-unknown / reject with undo that restores the
  previous decision; full audit trail.
- **Wildlife Map:** species filter, from/to date filters, historical
  earlier-vs-later comparison table, plus the existing clear satellite map.
- **Evaluation & Reports:** per-species support counts, calibration error
  (ECE), and a live unknown-threshold trade-off slider + table.
- **Dashboard:** date-range and species filters, recent-activity feed.
All scores remain labelled local-heuristic scores — not trained ML confidence.
