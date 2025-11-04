# AI Health Chatbot (Backend + Frontend)

Multilingual health assistant with WhatsApp integration, Retrieval-Augmented Generation (RAG) over an offline health knowledge base, vaccination reminders, alerts, and education modules.

This README covers end-to-end setup and usage on Windows (PowerShell), including backend, frontend, data ingestion, and deployment.

## Highlights

- FastAPI backend with PostgreSQL and SQLAlchemy
- RAG with sentence-transformers + FAISS over curated health docs
- WhatsApp via Twilio (two-way chat, optional voice replies using gTTS)
- Vaccination reminders and mock schedule API
- Alerts ingestion from a mock feed (can be swapped for real feeds)
- React + Vite frontend with multilingual UI

## Tech Stack

- Backend: Python, FastAPI, SQLAlchemy, Psycopg2, Pydantic, gTTS, Twilio
- RAG: sentence-transformers, FAISS
- Data: requests, BeautifulSoup, lxml, PyPDF2, tqdm
- Frontend: React 18, Vite, Radix UI, Axios, Recharts
- DB: PostgreSQL

## Repository Structure

```
Ai_health_Chatbot-main/
├─ backend/
│  ├─ main.py                # FastAPI app (entry)
│  ├─ db.py                  # DB engine + Session
│  ├─ models.py              # SQLAlchemy models (includes Reminder, Alert, etc.)
│  ├─ rag_utils.py           # FAISS retriever + MedGemma caller
│  ├─ tts_utils.py           # gTTS audio generation & URL builder
│  ├─ utils.py               # Twilio send + message templates glue
│  ├─ templates.py           # Multilingual text templates
│  ├─ messages.py            # Additional message strings
│  ├─ schema.sql             # Base SQL schema (created by setup_database.py)
├─ Frontend/                 # React + Vite app
│  ├─ src/services/api.ts    # API calls (RAG, alerts, education, reminders)
│  ├─ vite.config.ts         # Vite config (dev server on port 3000)
├─ knowledge_base_docs/
│  ├─ documents/             # PDFs, HTML, extracted texts
│  ├─ index_meta.json        # FAISS metadata (built)
│  ├─ faiss_index.bin        # FAISS index (built)
│  ├─ urls_to_download.csv   # Source URLs list
│  ├─ test_queries.csv       # FAQ/QA samples
├─ static/tts/               # Generated audio files served by backend
├─ build_faiss.py            # Build FAISS index from texts
├─ download_docs.py          # Download PDFs/HTML and extract text
├─ extract_pdf_text.py       # Extract plaintext from PDFs
├─ ingest_healthmap.py       # Example alerts ingestion into DB
├─ setup_database.py         # Create base tables from schema.sql
├─ send_reminders.py         # Daily reminder processor
├─ test_rag.py               # RAG + MedGemma test harness
├─ requirements.txt
└─ Readme.md
```

---

## Quick Start (TL;DR)

1) Backend setup and run

```powershell
# In project root
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Create backend/.env (see "Environment Variables")
python setup_database.py     # creates base tables
python build_faiss.py        # builds FAISS + metadata

# Start server
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

2) Frontend setup and run

```powershell
cd Frontend
npm install
# Optional: create Frontend/.env and set VITE_USE_MOCK=false to call the real backend
npm run dev
# Vite dev server: http://localhost:3000
```

3) Open docs and try

- Backend docs: http://localhost:8000/docs
- Health check: http://localhost:8000/health

---

## Backend Setup

### 1. Python and dependencies

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Environment Variables (backend/.env)

Create `backend/.env` with at least:

```env
# Database
DATABASE_URL=postgresql://USERNAME:PASSWORD@HOST:5432/DATABASE

# Public base URL of the backend (used to build public links to /static/tts files)
BASE_URL=http://localhost:8000

# Twilio (WhatsApp)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=whatsapp:+14155238886

# MedGemma Colab/ngrok endpoint used by RAG to generate answers
MEDGEMMA_API_URL=https://<your-ngrok>.ngrok-free.app/v1/medgemma/infer
```

Notes
- `backend/db.py` loads `backend/.env`. The running FastAPI app will auto-create any SQLAlchemy models that don’t exist yet (e.g., `reminders`).
- `tts_utils.py` requires `BASE_URL` to construct public audio URLs.
- `rag_utils.py` requires `MEDGEMMA_API_URL` for the model answer step.

### MedGemma Colab (Model Endpoint)

This project uses Google's MedGemma model served from a Colab notebook.

- Colab notebook (main model used):
	https://colab.research.google.com/drive/18C_nKYJQla8nR7c5QFYPMxxgKMCMl8se?usp=sharing

How to use it
1) Open the notebook and run all cells to start the API server in Colab.
2) Expose it publicly (the notebook may provide a public URL, or use ngrok).
3) Copy the public endpoint that serves inference (should end with `/v1/medgemma/infer`).
4) Set `MEDGEMMA_API_URL` in `backend/.env` to that URL and restart the backend.

### 3. Initialize database

```powershell
python setup_database.py
```

What it does
- Executes `backend/schema.sql` to create base tables (`users`, `queries`, `vaccination_records`, `chw_reports`, `alerts`, `rag_snippets`, `hitl_queue`).
- On the first FastAPI run, any additional ORM models (e.g., `reminders`) are created automatically via `Base.metadata.create_all`.

### 4. Build FAISS index (RAG)

```powershell
python build_faiss.py
```

Outputs
- `knowledge_base_docs/faiss_index.bin`
- `knowledge_base_docs/index_meta.json`

### 5. Run the server

```powershell
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Now visit http://localhost:8000/health and http://localhost:8000/docs

### 6. WhatsApp (Twilio) webhook (optional)

For local testing, expose port 8000 via ngrok and configure Twilio Sandbox:

```powershell
ngrok http 8000
```

Set the Twilio WhatsApp Sandbox webhook URL to:

```
https://<your-ngrok>.ngrok-free.app/webhook/twilio
```

- Incoming message handling routes intents (schedule lookup, set reminder) or falls back to RAG.
- If a user includes the word "voice", the backend will generate an audio reply (gTTS) and send as media via Twilio.

---

## Frontend Setup (React + Vite)

```powershell
cd Frontend
npm install
npm run dev
```

Defaults
- Dev server: http://localhost:3000 (configured in `Frontend/vite.config.ts`)
- The API module lives in `Frontend/src/services/api.ts`.

Environment (optional)

Create `Frontend/.env` to control mock vs real backend calls:

```env
VITE_USE_MOCK=false
```

When `VITE_USE_MOCK=false`, the frontend will call the real backend endpoints defined in `api.ts`:
- Vaccination schedule: `GET {BACKEND_BASE}/vaccination/mock` (default uses the Render URL in the file)
- Create reminder: `POST {BACKEND_BASE}/reminder`
- Alerts: `GET {BACKEND_BASE}/alerts`
- Education topics: `GET {BACKEND_BASE}/education`

Update `api.ts` if your backend runs on a different host/port than the provided placeholders.

Build for production

```powershell
cd Frontend
npm run build
# Preview (optional)
npx vite preview
```

---

## Knowledge Base and RAG

The FAISS index is built from plaintext files in `knowledge_base_docs/documents/texts/`.

Typical workflow to refresh the knowledge base:

```powershell
# 1) Download docs from CSV of URLs
python download_docs.py

# 2) Extract text from PDFs (if any)
python extract_pdf_text.py

# 3) Rebuild FAISS index
python build_faiss.py
```

RAG runtime
- `backend/rag_utils.py` loads the index and metadata once (singleton).
- `retrieve_docs(question, top_k)` returns top snippets.
- `ask_medgemma(question, retrieved)` sends context + question to your MedGemma endpoint.

Test it quickly

```powershell
python test_rag.py
```

---

## Alerts Ingestion (example)

`ingest_healthmap.py` fetches data from a mock API and stores as `alerts` in the DB.

```powershell
python ingest_healthmap.py
```

Backend endpoint to read alerts:

- `GET /alerts` (served from DB)

---

## Vaccination Reminders

- Create reminders via API: `POST /reminder` with body `{ user_id, vaccine_name, due_date }`
- WhatsApp flow: users can text "set reminder for <vaccine> on YYYY-MM-DD"; it’s parsed and stored.

Daily processor (mark due reminders as sent):

```powershell
python send_reminders.py
```

---

## API Endpoints (implemented in `backend/main.py`)

- `GET /health` – health check
- `POST /query` – store a user query `{ phone, message, channel }`
- `GET /faq` – load sample Q/A from `knowledge_base_docs/test_queries.csv`
- `POST /webhook/twilio` – Twilio WhatsApp webhook (form fields: `From`, `Body`)
- `GET /vaccination/mock` – mock schedule (for UI)
- `POST /reminder` – create a reminder
- `GET /alerts` – list alerts from DB (via `ingest_healthmap.py`)
- `GET /education` – list topics by scanning `knowledge_base_docs/documents` (pdf|txt|md)
- Static files: `/static/tts/<file>.mp3` (audio generated by gTTS)

Notes
- The classic debug endpoints like `/rag-query` exist in earlier iterations but may be commented; use `test_rag.py` to test the full RAG + MedGemma flow.

---

## CORS (when calling backend from the browser)

If your frontend calls a locally running backend from `http://localhost:3000`, add CORS to FastAPI to avoid browser errors.

Example (add near app creation in `backend/main.py`):

```python
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="AI Health Chatbot Backend")
app.add_middleware(
	CORSMiddleware,
	allow_origins=[
		"http://localhost:3000",
	],
	allow_credentials=True,
	allow_methods=["*"],
	allow_headers=["*"],
)
```

---

## Deployment

### Backend (Render example)

- Set environment variables in Render dashboard (same keys as `backend/.env`).
- Build command:

```bash
pip install -r requirements.txt && python build_faiss.py
```

- Start command:

```bash
uvicorn backend.main:app --host 0.0.0.0 --port $PORT
```

Ensure `BASE_URL` is set to the public Render URL so audio links resolve.

### Frontend (Vercel/Netlify)

```powershell
cd Frontend
npm install
npm run build
```

Deploy the generated `build/` folder. Configure an env var (e.g., `VITE_USE_MOCK=false`) and ensure the API base URLs in `src/services/api.ts` match your backend.

---

## Troubleshooting

- FAISS index missing: run `python build_faiss.py`
- `MEDGEMMA_API_URL not set`: set it in `backend/.env` and restart the server
- Twilio not sending: verify `TWILIO_*` env vars; make sure webhook URL is reachable
- `BASE_URL` required for TTS: if unset, audio URLs won’t be public
- CORS errors in browser: add the middleware shown above
- `ModuleNotFoundError: backend`: run uvicorn from the project root: `uvicorn backend.main:app --reload`

---

## License

This project is for hackathon/educational use. Add a LICENSE if you plan to publish.

