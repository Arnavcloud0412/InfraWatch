# InfraWatch AI

#### Video Demo: https://youtu.be/6O6UgYFZWTA

#### Description:

InfraWatch AI is a full-stack public infrastructure intelligence prototype focused on the state of Maharashtra, India. It collects open announcements and news reports about public works (such as bridges, railways, ports, highways, water, and energy projects), extracts structured claims while keeping the original source attached, scores evidence quality separately from civilian criticality, and provides a human-in-the-loop review workflow where a reviewer can accept, reject, or send a record back for revision.

This project is an academic and internship prototype. It is not a defence-grade system, and it does not analyse military movement or operational vulnerability. Instead, it demonstrates how open-source intelligence (OSINT) pipelines, deterministic scoring, and modern web interfaces can be combined to track civic infrastructure transparently.

---

### How the Pipeline Works

1. **Discovery**: Collectors read open feeds—primarily GDELT (which requires no API key), optional official RSS feeds, and optional social/data.gov.in APIs—and filter items for Maharashtra infrastructure relevance. Reviewers can also paste a notice URL or raw text directly on the Ingest page.
2. **Extraction**: A structured extraction step produces a validated claim (project name, district, sector, reported stage, and summary) while explicitly being instructed not to invent budgets or dates.
3. **Correlation**: The system compares incoming claims against existing tracked projects and suggests a match only when there is a clear correspondence, attaching the event without overwriting verified project fields.
4. **Sequential Agent Workflow**: Using Google ADK (with Gemini Flash when `GEMINI_API_KEY` is configured, or a deterministic keyword fallback when it is not), a sequential workflow runs evidence review followed by classification commentary.
5. **Deterministic Criticality Scoring**: Python computes the civilian criticality tier using `hybrid_weighted_v1`. Five factors—connectivity, essential service, economic significance, public dependency, and emergency relevance—are each scored from 0 to 20 and summed to a 0–100 scale. A language model may nudge a factor by at most four points. Scores of 75 or above move the proposed tier up one step; scores of 30 or below move it down one step.
6. **Human Review**: Every ingested record is stored as unverified. Official confirmation, rejection, and lifecycle stage updates are strictly human actions.

---

### Design Choices and Tradeoffs

- **Separating Evidence Status from Lifecycle Status**: A common failure mode in automated monitoring tools is conflating "a news article claimed a bridge is under construction" with "the bridge is officially under construction." InfraWatch AI stores `evidence_status` and `lifecycle_status` as separate fields. A reported stage is never copied onto a project unless a human reviewer explicitly accepts the event and opts to update the lifecycle.
- **Deterministic Scoring with Bounded AI Nudges**: Rather than letting an LLM assign arbitrary criticality labels, the core `hybrid_weighted_v1` formula is implemented in Python. The AI agent can only adjust individual factor scores by up to ±4 points, ensuring reproducibility and auditability.
- **Zero-Config Local Demonstration Mode**: Requiring external API keys or a live database to run a prototype creates friction. InfraWatch AI ships with a synthetic 10-project demonstration dataset (`web/data/seed.json`) and a local JSON store (`web/data/store.json`), plus a deterministic keyword fallback in `agents/app/fallback.py`. If Supabase or Gemini credentials are omitted, the entire application still runs locally.
- **Two-Service Architecture**: Separating the Next.js 15 frontend/API (`web/`) from the FastAPI/Python agent service (`agents/`) allows each tier to use its strongest ecosystem—React/TypeScript for interactive maps, charts, and review forms, and Python/Pydantic/Google ADK for NLP, scoring, and data pipelines.

---

### Project Structure and File Guide

- **`web/` (Next.js 15 Dashboard & Review API)**
  - `web/src/app/page.tsx`: Public landing page introducing InfraWatch AI, featuring interactive claim and literature trail previews (`components/landing/ClaimLab.tsx`, `LitTrail.tsx`, `HomeLanding.tsx`).
  - `web/src/app/overview/page.tsx`: Executive dashboard with state-wide metrics, charts (`Charts.tsx`), and an interactive Maharashtra district map (`MaharashtraMap.tsx`).
  - `web/src/app/projects/page.tsx` & `web/src/app/projects/[id]/page.tsx`: Filterable project directory and detailed project view with `ProjectMap.tsx` and `LifecycleForm.tsx`.
  - `web/src/app/feed/page.tsx` & `web/src/app/verification/page.tsx`: Live event feed and human-in-the-loop verification queue (`ReviewForm.tsx`, `Badges.tsx`).
  - `web/src/app/ingest/page.tsx`: Manual URL/text ingestion and adapter discovery trigger (`IngestPanel.tsx`).
  - `web/src/app/architecture/page.tsx` & `web/src/app/features/page.tsx`: Documentation of the system architecture, operational deployment sketch, and feature set.
  - `web/src/app/api/`: Next.js Route Handlers for `/api/health`, `/api/adapters`, `/api/ingest/discover`, `/api/ingest/manual`, `/api/review/[eventId]`, and `/api/projects/[id]/lifecycle`.
  - `web/src/lib/`: Core TypeScript utilities including `repository.ts` (JSON/Supabase persistence), `agent.ts` (FastAPI client), `review.ts`, `intake.ts`, `stats.ts`, `districts.ts`, `types.ts`, and `workflow.ts`.
  - `web/data/seed.json`: Ten labelled synthetic Maharashtra infrastructure projects for immediate offline/demo use.

- **`agents/` (FastAPI Service & Google ADK Agents)**
  - `agents/app/main.py`: FastAPI entrypoint exposing discovery, ingestion, and health endpoints.
  - `agents/app/pipeline.py`: Orchestrates discovery, extraction, correlation, evidence review, and criticality scoring.
  - `agents/app/classification.py` & `agents/app/evidence.py`: Implements `hybrid_weighted_v1` criticality scoring and evidence validation/clamping.
  - `agents/app/correlation.py`: Matches incoming claims to existing projects without overwriting project fields.
  - `agents/app/fallback.py`: Deterministic keyword-based extraction and scoring used when `GEMINI_API_KEY` is not set.
  - `agents/app/scope.py`, `agents/app/textutil.py`, `agents/app/schemas.py`, `agents/app/config.py`: Geographic scope filtering, text normalization, Pydantic schemas, and environment configuration.
  - `agents/app/adapters/`: Data source collectors for GDELT (`gdelt.py`), official RSS feeds (`official.py`), and social/data.gov.in APIs (`social.py`).
  - `agents/app/agents/`: Google ADK agent runtime (`runtime.py`) and system prompts (`prompts.py`).
  - `agents/scripts/build_seed.py`: Rebuilds `web/data/seed.json` using the Python scorer.
  - `agents/tests/test_core.py`: Unit tests covering criticality scoring, correlation, and evidence clamping.

- **`db/schema.sql`**: PostgreSQL schema for optional Supabase persistence, with Row Level Security (RLS) enabled.
- **`render.yaml` & `.env.example`**: Deployment configuration for Render (Python service) and environment variable templates.
- **`assets/`**: Archival and infrastructure media assets with attribution in `assets/credits.json`.

---

### Running and Testing Locally

Use two terminals to run both services:

```powershell
# Terminal 1: Python Agent Service
cd agents
py -3.12 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m uvicorn app.main:app --port 8000
```

```powershell
# Terminal 2: Next.js Web Dashboard
cd web
npm install
npm run dev
```

Open `http://localhost:3000`. Delete `web/data/store.json` at any time to reset the workspace to the 10-project demonstration seed.

To run the Python unit tests:

```powershell
cd agents
python -m unittest discover -s tests
```
