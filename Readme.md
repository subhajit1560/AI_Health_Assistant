# AI Health Chatbot — Rural Health Assistant

> **Multilingual, AI-powered health assistant empowering rural communities with accessible healthcare information, WhatsApp integration, Retrieval-Augmented Generation (RAG), vaccination management, real-time health alerts, and voice replies.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org)
[![License](https://img.shields.io/badge/License-Hackathon%2FEducational-yellow)](#license)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Backend — Deep Dive](#4-backend--deep-dive)
   - 4.1 [Core Application (`main.py`)](#41-core-application-mainpy)
   - 4.2 [Database Layer](#42-database-layer)
   - 4.3 [RAG Pipeline (`rag_utils.py`)](#43-rag-pipeline-rag_utilspy)
   - 4.4 [Text-to-Speech (`tts_utils.py`)](#44-text-to-speech-tts_utilspy)
   - 4.5 [Twilio / WhatsApp Integration (`utils.py`)](#45-twilio--whatsapp-integration-utilspy)
   - 4.6 [Multilingual Templates](#46-multilingual-templates)
5. [Frontend — Deep Dive](#5-frontend--deep-dive)
   - 5.1 [Application Shell (`App.tsx`)](#51-application-shell-apptsx)
   - 5.2 [Major Feature Components](#52-major-feature-components)
   - 5.3 [API Service Layer (`api.ts`)](#53-api-service-layer-apits)
   - 5.4 [UI Component Library](#54-ui-component-library)
6. [Knowledge Base & Data Pipeline](#6-knowledge-base--data-pipeline)
7. [API Reference](#7-api-reference)
8. [Database Schema](#8-database-schema)
9. [Feature Catalog](#9-feature-catalog)
10. [Deployment](#10-deployment)
11. [Utility Scripts](#11-utility-scripts)
12. [Environment Variables](#12-environment-variables)
13. [Repository Structure](#13-repository-structure)

---

## 1. Project Overview

The **AI Health Chatbot** is a multilingual, AI-powered health assistant designed to empower **rural communities** with accessible healthcare information. Built for the **Smart India Hackathon (SIH) 2025**, the platform provides:

- **AI-powered health Q&A** using Retrieval-Augmented Generation (RAG) with Google's MedGemma model
- **WhatsApp integration** via Twilio for two-way health conversations
- **Voice replies** using Google Text-to-Speech (gTTS)
- **Vaccination tracking** with scheduling and reminders
- **Health alerts** ingested from external feeds
- **Health education modules** sourced from a curated knowledge base
- **Symptom assessment** tool with severity guidance
- **Multilingual support** in English, Hindi, Telugu, and Bengali

The system is designed to work in low-connectivity environments, provides culturally appropriate responses, and bridges the healthcare information gap for underserved populations.

---

## 2. System Architecture

```mermaid
graph TB
    subgraph "Frontend (React + Vite)"
        LP[Landing Page]
        CI[Chat Interface]
        HE[Health Education]
        VS[Vaccination Schedule]
        SC[Symptoms Checker]
        AP[Alerts Panel]
        LS[Language Selector]
        AD[Auth Dialog]
    end

    subgraph "Backend (FastAPI)"
        API[FastAPI App]
        RAG[RAG Pipeline]
        TTS[TTS Engine - gTTS]
        TW[Twilio Integration]
        DB_LAYER[SQLAlchemy ORM]
    end

    subgraph "AI / ML Layer"
        FAISS[FAISS Vector Index]
        ST[Sentence Transformers]
        MG[MedGemma Model - Colab/ngrok]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL)]
        KB[Knowledge Base Docs]
        STATIC[Static Files - TTS Audio]
    end

    subgraph "External Services"
        TWILIO[Twilio WhatsApp API]
        WA[WhatsApp Users]
    end

    LP --> CI
    CI -->|HTTP POST| API
    HE -->|GET /education| API
    VS -->|GET /vaccination/mock| API
    AP -->|GET /alerts| API

    API --> RAG
    RAG --> FAISS
    RAG --> ST
    RAG --> MG
    API --> TTS
    API --> TW
    API --> DB_LAYER
    DB_LAYER --> PG
    TTS --> STATIC
    TW --> TWILIO
    TWILIO --> WA
    FAISS --> KB
```

### Data Flow — RAG Query

```mermaid
sequenceDiagram
    participant U as User (Web/WhatsApp)
    participant API as FastAPI Backend
    participant FAISS as FAISS Index
    participant ST as Sentence Transformer
    participant MG as MedGemma (Colab)
    participant DB as PostgreSQL

    U->>API: Send health question
    API->>DB: Store query (status: received)
    API->>ST: Encode question to embedding
    ST->>FAISS: Similarity search (top-k)
    FAISS-->>API: Return relevant chunks
    API->>MG: Send question + context
    MG-->>API: Return AI answer
    API->>DB: Store answer + provenance (status: answered)
    API-->>U: Return answer + sources
```

---

## 3. Technology Stack

### Backend

| Component | Technology | Purpose |
|---|---|---|
| Web Framework | **FastAPI** | REST API server with automatic OpenAPI docs |
| ORM | **SQLAlchemy** | Database models and queries |
| Database Driver | **Psycopg2** | PostgreSQL connection |
| Validation | **Pydantic** | Request/response schema validation |
| Embeddings | **sentence-transformers** (`all-MiniLM-L6-v2`) | Text embedding for semantic search |
| Vector Search | **FAISS** (CPU) | Efficient similarity search over embeddings |
| AI Model | **MedGemma** (Google, via Colab/ngrok) | Medical question answering |
| TTS | **gTTS** | Text-to-Speech audio generation |
| WhatsApp | **Twilio** | Two-way WhatsApp messaging |
| Config | **python-dotenv** | Environment variable management |

### Frontend

| Component | Technology | Purpose |
|---|---|---|
| Framework | **React 18** | UI component library |
| Build Tool | **Vite 6.3** (with SWC) | Fast dev server and bundler |
| UI Primitives | **Radix UI** (25+ components) | Accessible, unstyled UI primitives |
| HTTP Client | **Axios** | API communication |
| Charts | **Recharts** | Data visualization |
| Icons | **Lucide React** | Icon library |
| Styling | **CSS** with utility classes | Visual design |

### Data & ML Scripts

| Component | Technology | Purpose |
|---|---|---|
| Web Scraping | **BeautifulSoup + lxml** | Download and parse health documents |
| PDF Processing | **PyPDF2** | Extract text from PDF documents |
| Progress | **tqdm** | Progress bars for data processing |

### Infrastructure

| Component | Technology | Purpose |
|---|---|---|
| Database | **PostgreSQL** (Render-hosted) | Persistent data storage |
| Backend Hosting | **Render** | Cloud deployment |
| Frontend Hosting | **Vercel/Netlify** | Static site deployment |
| Model Hosting | **Google Colab + ngrok** | MedGemma model serving |

---

## 4. Backend — Deep Dive

### 4.1 Core Application ([main.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/main.py))

The main application file (2,274 lines) is the central hub of the backend. It includes iterative development history (multiple commented-out versions showing evolution from prototype to production).

**Active components (lines 1488–2274):**

- **App initialization**: Creates FastAPI app, auto-creates DB tables, mounts static file directory, initializes Twilio client
- **Pydantic schemas**: `QueryIn`, `QueryOut`, `RAGIn`, `ReminderIn`, `TTSIn`, `TTSSendIn`
- **15+ API endpoints** (see [API Reference](#7-api-reference))
- **WhatsApp webhook** with intent routing (schedule, reminder, RAG fallback, voice reply)
- **CORS support** guidance for frontend integration

### 4.2 Database Layer

#### [db.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/db.py) — Database Engine

- Loads `DATABASE_URL` from `backend/.env`
- Creates SQLAlchemy engine with connection pooling (`pool_pre_ping=True`)
- Exports `SessionLocal` factory and `Base` declarative base

#### [models.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/models.py) — ORM Models (8 tables)

| Model | Table | Key Fields | Purpose |
|---|---|---|---|
| `User` | `users` | phone, name, language, role | User accounts (villagers, CHWs, admins) |
| `Query` | `queries` | user_id, channel, message_text, response_text, status | Incoming messages and AI responses |
| `VaccinationRecord` | `vaccination_records` | user_id, vaccine_name, scheduled_date, status | Vaccination tracking |
| `Reminder` | `reminders` | user_id, vaccine_name, due_date, status | Vaccination reminders |
| `CHWReport` | `chw_reports` | reporter_id, district, lat/lng, report_type, details | Community Health Worker reports |
| `Alert` | `alerts` | title, description, source, severity, geo_info | Health alerts and outbreak notifications |
| `RAGSnippet` | `rag_snippets` | query_id, source_url, snippet | AI answer provenance tracking |
| `HITLQueue` | `hitl_queue` | query_id, assigned_to, state | Human-in-the-loop escalation queue |

**Relationships:**
- `User` ↔ `Query` (one-to-many)
- `User` ↔ `VaccinationRecord` (one-to-many)
- `User` ↔ `Reminder` (one-to-many)
- `Query` ↔ `RAGSnippet` (one-to-many)
- `Query` ↔ `HITLQueue` (one-to-many)

### 4.3 RAG Pipeline ([rag_utils.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/rag_utils.py))

The Retrieval-Augmented Generation pipeline is the core AI capability.

#### Components

1. **`RAGHelper` class** — Singleton that loads:
   - `sentence-transformers/all-MiniLM-L6-v2` embedding model
   - FAISS index from `knowledge_base_docs/faiss_index.bin`
   - Metadata from `knowledge_base_docs/index_meta.json`

2. **`retrieve_docs(question, top_k)`** — Semantic search:
   - Encodes the question using the sentence transformer
   - Searches FAISS for `top_k * 2` candidates (over-fetch for re-ranking)
   - **Domain-specific boosting**: Vaccine-related queries get 1.5x score boost for government/ministry documents
   - Re-ranks by boosted scores, returns top-k results

3. **`ask_medgemma(question, retrieved)`** — Model inference:
   - Joins retrieved document chunks into a context string
   - Sends `{ question, context, system_prompt }` to the MedGemma Colab endpoint
   - Handles JSON response parsing, network errors, and empty responses
   - Returns `{ answer, error? }`

#### Pipeline Flow
```
User Question → Embedding → FAISS Search → Score Boosting → Re-ranking → Top-K Contexts
    → MedGemma Prompt Construction → Remote API Call → Answer Extraction → Response
```

### 4.4 Text-to-Speech ([tts_utils.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/tts_utils.py))

- Uses **gTTS** (Google Text-to-Speech) for audio generation
- Generates MP3 files saved to `static/tts/` directory
- Constructs public URLs using `BASE_URL` environment variable
- Supports multiple languages via gTTS `lang` parameter
- Files served via FastAPI's `StaticFiles` mount at `/static/tts/`

### 4.5 Twilio / WhatsApp Integration ([utils.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/utils.py))

- **`send_whatsapp_message(to_number, message)`** — Sends WhatsApp messages via Twilio REST API
- Uses environment variables: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`
- Graceful error handling with console logging

### 4.6 Multilingual Templates

#### [templates.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/templates.py)

Structured message templates in **3 languages** (English, Hindi, Bengali):

| Template Key | Purpose |
|---|---|
| `welcome` | Greeting message |
| `check_schedule` | Vaccination schedule display |
| `set_reminder` | Reminder confirmation (with `{vaccine}` and `{date}` placeholders) |
| `chw_followup` | Escalation to Community Health Worker |
| `default` | Fallback/error message |

#### [messages.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/backend/messages.py)

Duplicate message dictionary (same structure as templates) used for additional message flows.

---

## 5. Frontend — Deep Dive

### 5.1 Application Shell ([App.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/App.tsx))

The root component manages:

- **4 supported languages**: English (`en`), Hindi (`hi`), Telugu (`te`), Bengali (`bn`)
- **5 navigation tabs**: Chat, Health Education, Vaccination, Symptoms, Alerts
- **Landing page → Main app** transition flow
- **Collapsible sidebar** navigation with notification badges
- **Mobile-responsive** hamburger menu
- **Periodic alert checking** (simulated every 30 seconds)
- **Hero section** with healthcare imagery and feature highlights

### 5.2 Major Feature Components

#### [LandingPage.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/LandingPage.tsx) — 471 lines
- **Full multilingual support** (4 languages for all copy)
- Hero section with CTA buttons (Get Started, WhatsApp Contact, Login/Sign Up)
- Feature showcase (5 feature cards with icons and descriptions)
- "Why Choose Us" benefits section (24/7 availability, multilingual, trusted info)
- Call-to-action section with gradient background
- Footer with branding
- **Auth dialog integration** for Login/Sign Up

#### [ChatInterface.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/ChatInterface.tsx) — 884 lines
- **Real-time AI chat** connected to the MedGemma RAG API
- Message bubbles with timestamps and source citations
- **Common question shortcuts** for quick health queries
- **File and image attachment** support (with preview and removal)
- **Voice recording** interface (simulated)
- Typing indicator with loading animation
- Auto-scroll behavior (near-bottom detection)
- Full multilingual translations for all UI elements

#### [HealthEducation.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/HealthEducation.tsx) — 39,109 bytes
- Displays health education topics from the knowledge base
- Categories: Prevention, Nutrition, Maternal Health, Hygiene
- Read time estimates for each topic

#### [VaccinationSchedule.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/VaccinationSchedule.tsx) — 14,440 bytes
- **Age-grouped schedule display**: Infant, Child, Adult, Senior
- Status tracking: COMPLETED, DUE, OVERDUE, UPCOMING
- **Set reminder** functionality connected to backend API
- Vaccination center information

#### [SymptomsChecker.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/SymptomsChecker.tsx) — 18,797 bytes
- Interactive symptom assessment flow
- Severity rating system
- Guidance on when to seek medical attention
- Multilingual symptom descriptions

#### [AlertsPanel.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/AlertsPanel.tsx) — 24,904 bytes
- Real-time health alerts display
- Priority-based categorization: Critical, High, Medium, Low
- Categories: Disease Outbreaks, Weather Health, Vaccination, Emergency
- Read/unread tracking with notification badges
- Action-required indicators

#### [LanguageSelector.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/LanguageSelector.tsx) — 1,295 bytes
- Dropdown language selector supporting 4 languages
- Propagates language changes across all components

#### [AuthDialog.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/AuthDialog.tsx) — 12,285 bytes
- Login/Sign Up modal dialog
- Multilingual form labels and buttons

#### [ImageWithFallback.tsx](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/components/figma/ImageWithFallback.tsx) — 1,153 bytes
- Image component with graceful error handling/fallback

### 5.3 API Service Layer ([api.ts](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/Frontend/src/services/api.ts))

Centralized API client with **mock/real toggle** (`VITE_USE_MOCK` env var):

| Function | Endpoint | Method | Description |
|---|---|---|---|
| `getRagResponse(query)` | `/v1/medgemma/infer` (ngrok) | POST | Sends health questions to MedGemma |
| `fetchVaccinationSchedules(query?)` | `/vaccination/mock` (Render) | GET | Fetches vaccination schedule |
| `createReminder(payload)` | `/reminder` (Render) | POST | Creates vaccination reminder |
| `getHealthAlerts()` | `/alerts` (Render) | GET | Fetches health alerts |
| `getEducationTopics()` | `/education` (Render) | GET | Fetches education topics |

**Smart data transformation:** `transformSlotsToGroups()` converts flat backend slot data into age-grouped vaccination schedules using keyword-based classification (infant, child, adult, senior).

### 5.4 UI Component Library

**48 Radix UI-based components** in `Frontend/src/components/ui/`:

```
accordion, alert-dialog, alert, aspect-ratio, avatar, badge, breadcrumb,
button, calendar, card, carousel, chart, checkbox, collapsible, command,
context-menu, dialog, drawer, dropdown-menu, form, hover-card, input-otp,
input, label, menubar, navigation-menu, pagination, popover, progress,
radio-group, resizable, scroll-area, select, separator, sheet, sidebar,
skeleton, slider, sonner, switch, table, tabs, textarea, toggle-group,
toggle, tooltip, use-mobile (hook), utils
```

---

## 6. Knowledge Base & Data Pipeline

The knowledge base is built through a 3-stage pipeline:

### Stage 1: Document Acquisition ([download_docs.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/download_docs.py))

- Reads URLs from `knowledge_base_docs/urls_to_download.csv`
- Detects content type (PDF vs HTML) via HTTP HEAD request
- **PDFs**: Downloads with progress bars, saved to `documents/pdfs/`
- **HTML**: Downloads, extracts paragraphs via BeautifulSoup, saves plaintext to `documents/texts/`
- Generates `metadata.csv` with SHA-256 checksums, timestamps, and source tracking
- Implements polite 1-second delays between requests

### Stage 2: PDF Text Extraction ([extract_pdf_text.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/extract_pdf_text.py))

- Processes all PDFs in `documents/pdfs/` using PyPDF2
- Extracts page text and concatenates into plaintext files
- Outputs to `documents/texts/` (skips already-extracted files)

### Stage 3: FAISS Index Building ([build_faiss.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/build_faiss.py))

- Loads all `.txt` files from `knowledge_base_docs/documents/texts/`
- **Chunking**: Splits text into 500-word chunks with 50-word overlap
- **Embedding**: Encodes all chunks using `all-MiniLM-L6-v2` sentence transformer
- **Index**: Builds `IndexFlatL2` FAISS index (L2 distance)
- **Outputs**:
  - `knowledge_base_docs/faiss_index.bin` (328 KB)
  - `knowledge_base_docs/index_meta.json` (689 KB) — maps index positions to `{doc, chunk}` metadata
- **Verification**: Runs a test query ("What are the symptoms of dengue?") after build

### Knowledge Base Contents

| Directory | Contents |
|---|---|
| `documents/pdfs/` | Downloaded PDF health documents |
| `documents/raw_html/` | Downloaded raw HTML pages |
| `documents/texts/` | Extracted plaintext for indexing |
| `evaluation_set.csv` | Evaluation test set (13 KB) |
| `test_queries.csv` | FAQ/QA sample pairs |
| `urls_to_download.csv` | Source URL list for document acquisition |

---

## 7. API Reference

### Core Health Endpoints

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `GET` | `/health` | — | `{ status, time }` | Health check |
| `POST` | `/query` | `{ phone, message, channel? }` | `{ query_id, status }` | Store a user query |
| `GET` | `/faq` | — | `{ faqs: [{ id, category, question, answer }] }` | Load FAQ from CSV |

### RAG / AI Endpoints

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `POST` | `/rag-ask` | `{ question, top_k? }` | `{ question, retrieved, answer, debug }` | Full RAG + MedGemma pipeline |
| `POST` | `/rag-query` | `{ question, top_k? }` | `{ query_id, question, retrieved, answer, status }` | RAG pipeline with DB audit trail |
| `POST` | `/ask-ml` | `question` (query param) | `{ answer }` | Legacy stub endpoint |

### Vaccination & Reminders

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `GET` | `/vaccination/mock` | — | `{ status, schedule: [{ date, vaccine, center }] }` | Mock vaccination schedule |
| `POST` | `/reminder` | `{ user_id, vaccine_name, due_date }` | `{ status, message }` | Create reminder + WhatsApp notification |

### Alerts & Education

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `GET` | `/alerts` | — | `[{ id, title, description, source, severity, ... }]` | List health alerts from DB |
| `GET` | `/education` | — | `{ topics: [string] }` | List education topics from knowledge base |

### Text-to-Speech

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `POST` | `/tts` | `{ text, lang? }` | `{ status, url }` | Generate TTS audio, return URL |
| `POST` | `/tts/send` | `{ to_phone, text, lang?, caption? }` | `{ status, sid, media_url }` | Generate TTS + send via WhatsApp |

### WhatsApp Webhooks

| Method | Path | Body | Response | Description |
|---|---|---|---|---|
| `POST` | `/webhook/twilio` | `From`, `Body` (form fields) | Plain text answer | Twilio WhatsApp webhook with intent routing |
| `POST` | `/debug-webhook` | Any form data | Plain text | Debug endpoint for Twilio troubleshooting |

---

## 8. Database Schema

```mermaid
erDiagram
    users ||--o{ queries : "has"
    users ||--o{ vaccination_records : "has"
    users ||--o{ reminders : "has"
    queries ||--o{ rag_snippets : "has"
    queries ||--o{ hitl_queue : "has"

    users {
        SERIAL id PK
        VARCHAR phone UK
        VARCHAR name
        VARCHAR language
        VARCHAR role
        TIMESTAMP created_at
    }

    queries {
        SERIAL id PK
        INTEGER user_id FK
        VARCHAR channel
        TEXT message_text
        TEXT response_text
        VARCHAR status
        TIMESTAMP created_at
    }

    vaccination_records {
        SERIAL id PK
        INTEGER user_id FK
        VARCHAR vaccine_name
        DATE scheduled_date
        VARCHAR status
        TIMESTAMP created_at
    }

    reminders {
        SERIAL id PK
        INTEGER user_id FK
        VARCHAR vaccine_name
        DATE due_date
        VARCHAR status
        TIMESTAMP created_at
    }

    chw_reports {
        SERIAL id PK
        INTEGER reporter_id
        VARCHAR district
        FLOAT latitude
        FLOAT longitude
        VARCHAR report_type
        TEXT details
        TIMESTAMP created_at
    }

    alerts {
        SERIAL id PK
        VARCHAR title
        TEXT description
        VARCHAR source
        VARCHAR severity
        TEXT geo_info
        TIMESTAMP created_at
    }

    rag_snippets {
        SERIAL id PK
        INTEGER query_id FK
        TEXT source_url
        TEXT snippet
        TIMESTAMP created_at
    }

    hitl_queue {
        SERIAL id PK
        INTEGER query_id FK
        INTEGER assigned_to
        VARCHAR state
        TIMESTAMP created_at
    }
```

### Status Enumerations

| Table | Field | Values |
|---|---|---|
| `queries` | `status` | `received`, `processed`, `escalated`, `answered` |
| `vaccination_records` | `status` | `scheduled`, `done`, `missed` |
| `reminders` | `status` | `pending`, `sent` |
| `hitl_queue` | `state` | `pending`, `approved`, `sent` |
| `users` | `role` | `user`, `chw`, `admin` |

---

## 9. Feature Catalog

### 🤖 Feature 1: AI Health Chat (RAG + MedGemma)
- **What:** Users ask health questions in natural language and receive AI-generated, evidence-backed answers
- **How:** FAISS retrieves relevant chunks from the knowledge base → MedGemma generates contextual answer
- **Special:** Government/ministry documents receive 1.5x boost for vaccine queries
- **Channels:** Web chat interface, WhatsApp
- **Provenance:** Every answer is stored with source document references (`rag_snippets` table)

### 📅 Feature 2: Vaccination Schedule & Tracking
- **What:** View upcoming vaccination slots organized by age group
- **Groups:** Infant, Child, Adult, Senior (auto-classified by keyword matching)
- **Status:** COMPLETED, DUE, OVERDUE, UPCOMING
- **Centers:** Community Clinic, City Hospital, Primary Health Center

### ⏰ Feature 3: Vaccination Reminders
- **Web:** Set reminders via the frontend → saved to DB → WhatsApp confirmation sent
- **WhatsApp:** Natural language parsing ("Set reminder for Polio on 2025-09-25")
- **Daily Processing:** `send_reminders.py` script marks due reminders as sent
- **Notification:** WhatsApp message sent via Twilio when reminder is created

### 🔔 Feature 4: Health Alerts System
- **Ingestion:** `ingest_healthmap.py` fetches data from external APIs and stores in DB
- **Display:** Priority-based (Critical, High, Medium, Low) with categories
- **Categories:** Disease Outbreaks, Weather Health, Vaccination Campaigns, Emergency
- **Frontend:** Real-time notification badges, read/unread tracking

### 📚 Feature 5: Health Education Hub
- **Source:** Auto-discovered from knowledge base documents (PDF, TXT, MD files)
- **Topics:** Dynamically generated from document filenames
- **Categories:** Prevention, Nutrition, Maternal Health, Hygiene

### 🔍 Feature 6: Symptoms Checker
- **What:** Interactive assessment tool for evaluating health symptoms
- **Features:** Severity ratings, guidance on when to seek care
- **Multilingual:** Full translations for symptom descriptions in 4 languages

### 🗣️ Feature 7: Text-to-Speech (Voice Replies)
- **Engine:** Google TTS (gTTS)
- **Trigger:** WhatsApp users include "voice" in their message
- **Output:** MP3 files hosted on `/static/tts/`, sent as WhatsApp media
- **Languages:** Supports all gTTS-supported languages

### 🌐 Feature 8: Multilingual Support
- **Backend:** 3 languages (English, Hindi, Bengali) for templates/messages
- **Frontend:** 4 languages (English, Hindi, Telugu, Bengali) for all UI copy
- **Chat:** Quick questions translated in all 4 languages
- **All components:** Full translation coverage including buttons, labels, and descriptions

### 📱 Feature 9: WhatsApp Integration (Twilio)
- **Webhook:** `/webhook/twilio` receives incoming WhatsApp messages
- **Intent Routing:**
  - "schedule" / "check vaccination" → Shows user's reminders
  - "set reminder for X on YYYY-MM-DD" → Creates reminder
  - "voice" → Generates audio reply
  - Default → RAG pipeline fallback
- **SMS Support:** Channel detection, 160-char limit enforcement

### 🏥 Feature 10: Community Health Worker (CHW) Reports
- **Database:** `chw_reports` table with geo-location (lat/lng)
- **Fields:** Reporter ID, district, report type, details
- **Escalation:** CHW followup messages in templates

### 👤 Feature 11: Human-in-the-Loop (HITL) Queue
- **Purpose:** Escalation path for queries the AI cannot confidently answer
- **Workflow:** Queries flagged → assigned to human reviewer → approved → sent
- **States:** pending, approved, sent

### 🔐 Feature 12: Authentication UI
- **Component:** `AuthDialog.tsx` with Login/Sign Up forms
- **Multilingual:** Form labels translated for all 4 languages
- **Landing page:** Login button in header and CTA section

---

## 10. Deployment

### Backend (Render)

```bash
# Build command
pip install -r requirements.txt && python build_faiss.py

# Start command
uvicorn backend.main:app --host 0.0.0.0 --port $PORT
```

> [!IMPORTANT]
> Set `BASE_URL` to the public Render URL so TTS audio links resolve correctly.

### Frontend (Vercel/Netlify)

```bash
cd Frontend
npm install
npm run build
# Deploy the generated build/ folder
```

**Environment variable:** Set `VITE_USE_MOCK=false` and update API base URLs in `api.ts`.

### MedGemma Model (Google Colab)

1. Open the [Colab notebook](https://colab.research.google.com/drive/18C_nKYJQla8nR7c5QFYPMxxgKMCMl8se?usp=sharing)
2. Run all cells to start the API server
3. Expose via ngrok
4. Set `MEDGEMMA_API_URL` in `backend/.env`

---

## 11. Utility Scripts

| Script | Purpose | Usage |
|---|---|---|
| [setup_database.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/setup_database.py) | Execute `schema.sql` to create base tables | `python setup_database.py` |
| [download_docs.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/download_docs.py) | Download health documents from URL list | `python download_docs.py` |
| [extract_pdf_text.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/extract_pdf_text.py) | Extract plaintext from downloaded PDFs | `python extract_pdf_text.py` |
| [build_faiss.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/build_faiss.py) | Build FAISS index + metadata from texts | `python build_faiss.py` |
| [ingest_healthmap.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/ingest_healthmap.py) | Fetch alerts from mock API → store in DB | `python ingest_healthmap.py` |
| [send_reminders.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/send_reminders.py) | Process due reminders (mark as sent) | `python send_reminders.py` |
| [test_rag.py](file:///d:/College/RCCIIT/Hackathons/SIH%202025/Ai_health_Chatbot-main/test_rag.py) | End-to-end RAG + MedGemma test harness | `python test_rag.py` |

---

## 12. Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `BASE_URL` | ✅ | Public URL of the backend (for TTS audio links) |
| `MEDGEMMA_API_URL` | ✅ | MedGemma Colab/ngrok endpoint |
| `TWILIO_ACCOUNT_SID` | Optional | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Optional | Twilio auth token |
| `TWILIO_PHONE_NUMBER` | Optional | Twilio WhatsApp number (e.g., `whatsapp:+14155238886`) |

### Frontend (`Frontend/.env`)

| Variable | Required | Description |
|---|---|---|
| `VITE_USE_MOCK` | Optional | Set to `false` to call real backend (default: `true`) |

---

## 13. Repository Structure

```
Ai_health_Chatbot-main/
├── backend/
│   ├── __init__.py                 # Package marker
│   ├── main.py                     # FastAPI application (2,274 lines, 15+ endpoints)
│   ├── db.py                       # SQLAlchemy engine and session factory
│   ├── models.py                   # 8 ORM models (User, Query, Reminder, Alert, etc.)
│   ├── rag_utils.py                # FAISS retriever + MedGemma caller
│   ├── tts_utils.py                # gTTS audio generation & URL builder
│   ├── utils.py                    # Twilio send + message template functions
│   ├── templates.py                # Multilingual text templates (EN/HI/BN)
│   ├── messages.py                 # Additional multilingual message strings
│   ├── schema.sql                  # PostgreSQL schema (8 tables + indexes)
│   ├── .env                        # Environment variables (not committed)
│   └── .env.example                # Example environment configuration
│
├── Frontend/
│   ├── src/
│   │   ├── App.tsx                 # Root application component
│   │   ├── main.tsx                # React entry point
│   │   ├── index.css               # Global styles (128 KB)
│   │   ├── index.html              # HTML template
│   │   ├── components/
│   │   │   ├── LandingPage.tsx     # Landing/marketing page
│   │   │   ├── ChatInterface.tsx   # AI chat with RAG API integration
│   │   │   ├── HealthEducation.tsx # Education topic browser
│   │   │   ├── VaccinationSchedule.tsx  # Vaccination tracking & reminders
│   │   │   ├── SymptomsChecker.tsx # Symptom assessment tool
│   │   │   ├── AlertsPanel.tsx     # Health alerts dashboard
│   │   │   ├── LanguageSelector.tsx # 4-language dropdown selector
│   │   │   ├── AuthDialog.tsx      # Login/Sign Up modal
│   │   │   ├── figma/
│   │   │   │   └── ImageWithFallback.tsx
│   │   │   └── ui/                 # 48 Radix UI-based primitives
│   │   ├── services/
│   │   │   └── api.ts              # API client (mock/real toggle)
│   │   ├── styles/                 # Additional style files
│   │   └── guidelines/             # Design guidelines
│   ├── package.json                # Dependencies (30+ packages)
│   └── vite.config.ts              # Vite config (port 3000, SWC)
│
├── knowledge_base_docs/
│   ├── documents/
│   │   ├── pdfs/                   # Downloaded PDF health documents
│   │   ├── raw_html/               # Downloaded raw HTML pages
│   │   ├── texts/                  # Extracted plaintext for indexing
│   │   └── metadata.csv            # Download metadata with checksums
│   ├── faiss_index.bin             # FAISS vector index (328 KB)
│   ├── index_meta.json             # Index metadata (689 KB)
│   ├── urls_to_download.csv        # Source URL list
│   ├── test_queries.csv            # FAQ/QA test pairs
│   └── evaluation_set.csv          # Evaluation dataset
│
├── static/
│   └── tts/                        # Generated TTS audio files
│
├── build_faiss.py                  # FAISS index builder
├── download_docs.py                # Document downloader
├── extract_pdf_text.py             # PDF text extractor
├── ingest_healthmap.py             # Alert feed ingestion
├── send_reminders.py               # Daily reminder processor
├── setup_database.py               # Database table creation
├── test_rag.py                     # RAG pipeline test harness
├── requirements.txt                # Python dependencies (21 packages)
└── Readme.md                       # Project README
```

---

## License

This project is for hackathon/educational use (Smart India Hackathon 2025).
