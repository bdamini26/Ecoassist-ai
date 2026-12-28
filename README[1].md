# EcoAssist AI — Inclusive Environmental Knowledge and Action Assistant

> **Tagline:** Understand the Environment. Learn to Protect It. Take Action.
> **Domain:** AI for Sustainability · **Aligned SDGs:** SDG 4, SDG 10, SDG 16

EcoAssist AI is a full-stack sustainability platform combining source-backed conversational AI (RAG), personalized 5-day action planning, interactive learning modules and quizzes, UN SDG mapping (4, 10, 16), official civic resource navigation, English/Telugu accessibility, and searchable conversation history.

---

## Project Location

All project files are saved locally in:

```text
c:\IncidentMind\
├── backend\                  # Python FastAPI + SQLAlchemy + RAG pipeline
│   ├── app\
│   │   ├── main.py           # FastAPI app entrypoint & CORS/error handling
│   │   ├── config.py         # Environment-backed configuration
│   │   ├── database.py       # SQLAlchemy engine (SQLite default / PostgreSQL ready)
│   │   ├── models.py         # ORM schema (9 tables)
│   │   ├── schemas.py        # Pydantic v2 request/response schemas
│   │   ├── security.py       # PBKDF2-SHA256 hashing & HS256 bearer tokens
│   │   ├── seed.py           # Idempotent database seeder
│   │   ├── routers\          # health, auth, chat, knowledge, learning, action_plans
│   │   └── services\         # language detection, classifier/SDG mapper, RAG, LLM, planner
│   ├── data\                 # Curated KB, resources, SDGs, topics, learning modules
│   ├── scripts\
│   │   ├── prepare_kb.py     # Validate KB & build retrieval index snapshot
│   │   └── run_tests.py      # Automated end-to-end test suite (34 checks)
│   ├── .env.example
│   ├── requirements.txt
│   └── run.py
├── frontend\                 # React 18 + TypeScript + Vite + Tailwind CSS v4
│   ├── src\
│   │   ├── api\client.ts     # Typed API wrapper
│   │   ├── components\       # EcoLogo, HeroIllustration, Layout, StructuredAnswer, AuthModal
│   │   ├── context\          # AuthContext, LanguageContext (EN / తెలుగు)
│   │   └── pages\            # 9 complete pages + Settings
│   ├── .env.example
│   └── dist\                 # Production build output
└── docs\
    ├── ARCHITECTURE.md
    ├── API_DOCS.md
    └── TESTING_REPORT.md
```

---

## Quick Start (Windows PowerShell)

### 1. Start the Backend (FastAPI on `http://127.0.0.1:8000`)

```powershell
cd c:\IncidentMind\backend
Copy-Item .env.example .env    # Optional: add GEMINI_API_KEY for live Gemini 2.5 Flash RAG
python scripts\prepare_kb.py   # Validate curated knowledge base & build index snapshot
python run.py
```

Interactive OpenAPI docs: `http://127.0.0.1:8000/docs`
Health check: `http://127.0.0.1:8000/api/health`

> **Demo Grounded RAG Mode:** If `GEMINI_API_KEY` is left empty in `backend\.env`, the backend automatically runs in clearly labeled **Demo Grounded RAG Mode**, retrieving real curated documents and returning structured, source-cited answers with no fabricated URLs or statistics.

### 2. Start the Frontend (Vite on `http://localhost:5173`)

Open a second PowerShell window:

```powershell
cd c:\IncidentMind\frontend
npm.cmd install   # Already installed if node_modules exists
npm.cmd run dev
```

*(Note: Use `npm.cmd` if Windows PowerShell script execution policy blocks `npm.ps1`.)*

---

## Running Automated Tests

```powershell
cd c:\IncidentMind
python backend\scripts\run_tests.py
```

Frontend production type-check & build:

```powershell
cd c:\IncidentMind\frontend
npm.cmd run build
```

---

## Enabling Live Gemini 2.5 Flash + Optional FAISS

Edit `c:\IncidentMind\backend\.env`:

```env
GEMINI_API_KEY=your_real_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
# Optional dense vector retrieval (requires installing sentence-transformers & faiss-cpu):
USE_FAISS=false
```

Never place `GEMINI_API_KEY` in frontend code or commit `.env` to git.

---

## Key Safeguards & Honest Scope

- **No fabricated citations or contacts:** Every citation links to verified URLs (`unep.org`, `unesco.org`, `sdgs.un.org`, `moef.gov.in`, `cpcb.nic.in`, `jalshakti-dowr.gov.in`, `beeindia.gov.in`, `pgportal.gov.in`, Swachhata-MoHUA).
- **Out-of-domain guard:** Non-environmental queries (e.g., *"Who won the cricket match yesterday?"*) return a safe fallback instead of hallucinating.
- **No false civic integration:** EcoAssist AI guides users to official reporting apps/portals and does **not** claim to submit complaints on their behalf.
- **Telugu disclaimer:** Curated Telugu summaries in Demo Mode are clearly labeled and not presented as professionally certified translations.
- **Action plan honesty:** Action plans track habit completion only and do not claim unmeasured water/carbon/waste savings.
