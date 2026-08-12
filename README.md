# Atlas Label Bot

Human-in-the-loop AI assistant for Atlas video segment labeling. Phase 1 delivers an **AI laboratory**: upload a fixed segment, run vision analysis, generate an Atlas-style label, validate it, and save human corrections.

## Architecture (v3 — single vision call)

```
Video → 5 frames → ONE vision API call → structured observations
                              ↓
                    Local label generator (/rules)
                              ↓
                    Local deterministic validator
                              ↓
                    Local critic (no vision)
                              ↓
                    Local corrector
                              ↓
              optional text-only AI correction (if still failing)
```

**API calls per analyze:** typically **1 vision call** (+ 0–1 text correction if needed).

Set `AI_CORRECTION_ENABLED=false` in `.env` to never make a second API call.

## Architecture (legacy overview)

- **Backend**: FastAPI, SQLAlchemy, structured AI pipeline (observer → generator → validator → critic → corrector)
- **Frontend**: React + TypeScript + Vite review UI
- **Rules**: Versioned JSON in `/rules` (transcribe from current Atlas guideline deck)
- **Automation**: Isolated `AtlasAdapter` interface (disabled by default)

## Prerequisites

- Python 3.10+
- Node.js 18+
- FFmpeg (recommended; OpenCV fallback for frame extraction)
- Optional: PostgreSQL (SQLite used by default)

## Quick start

### 1. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
copy ..\.env.example ..\.env
# Edit ..\.env and set AI_API_KEY for real vision analysis
uvicorn app.main:app --reload --app-dir .
```

API: http://127.0.0.1:8000  
Health: http://127.0.0.1:8000/api/health

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

UI: http://localhost:5173

### 3. Run tests

```bash
cd backend
pytest
```

## Environment variables

See `.env.example`. Never put API keys in frontend code.

| Variable | Purpose |
|----------|---------|
| `AI_API_KEY` | Vision/LLM provider key (mock mode if empty) |
| `DATABASE_URL` | SQLite or PostgreSQL connection |
| `ATLAS_AUTOMATION_ENABLED` | Keep `false` until evaluation + permissions |
| `CONFIDENCE_THRESHOLD_HIGH` | Threshold for "ready to type" |

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/segments` | Upload segment video |
| POST | `/api/segments/{id}/analyze` | Full AI pipeline |
| GET | `/api/segments/{id}` | Segment detail |
| POST | `/api/reviews` | Save human correction |
| POST | `/api/automation/preview` | Simulated typing preview |

## Important: rules source of truth

Files in `/rules` are **placeholders**. Before production use, manually transcribe the current `Atlas_Capture_Labeling_Guidelines.pptx` into the JSON ruleset. The software must reflect the current deck, not memory or outdated copies.

## Roadmap status

- [x] Phase 0 scaffold — rules/prompts structure
- [x] Phase 1 — AI laboratory (upload, analyze, review UI)
- [x] Phase 2 — deterministic validation, critic, corrector loop
- [ ] Phase 3 — 20–50 segment gold evaluation set
- [ ] Phase 5 — Playwright mock Atlas page
- [ ] Phase 6+ — Assisted Atlas typing (manual submit only)

## Project layout

```
atlas-label-bot/
├── backend/app/       # FastAPI + AI engine
├── frontend/src/      # React review UI
├── rules/             # Machine-readable Atlas rules
├── prompts/           # Versioned AI prompts
├── test_videos/       # Evaluation clips
└── evaluation/        # Metrics and gold dataset
```

## Security

- Do not commit `.env`, videos, or credentials
- Treat Atlas task video as potentially sensitive
- Enable browser automation only where permitted
