# Digital Legal Advisor

![License](https://img.shields.io/badge/license-not%20specified-lightgrey)
![Frontend](https://img.shields.io/badge/frontend-React%20%7C%20Vite-61dafb)
![Backend](https://img.shields.io/badge/backend-Node.js%20%7C%20Express-339933)
![AI](https://img.shields.io/badge/AI-FastAPI%20%7C%20RAG-009688)
![Database](https://img.shields.io/badge/database-PostgreSQL%20%7C%20Sequelize-336791)

**Digital Legal Advisor** is a full-stack legal assistance platform focused on Pakistani law. It combines conversational legal Q&A, document summarization, legal precedent discovery, role-based administration, authentication, feedback collection, and usage history.

> [!IMPORTANT]
> This application provides general legal information and is not a substitute for advice from a qualified lawyer. AI-generated answers may be incomplete or inaccurate and must be independently verified.

---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Overview](#api-overview)
- [RAG Service](#rag-service)
- [Data and Storage](#data-and-storage)
- [Security](#security)
- [Development](#development)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

## Key Capabilities

- **Conversational legal assistant** with retrieved legal provisions, citations, confidence scores, and source counts.
- **Document summarization** for PDF, DOCX, DOC, and TXT files up to 10 MB.
- **Legal precedent search** using pgvector semantic retrieval with an automatic keyword-search fallback.
- **Persistent chat, summarization, precedent, and feedback history** associated with authenticated users.
- **JWT and Google OAuth authentication**, refresh-token support, password reset, and email verification.
- **Role-based user and administration workflows** for datasets, accounts, settings, profiles, and feedback monitoring.
- **Supabase-backed file storage** for applicable document and dataset operations.
- **Demo mode** for chat responses when the external LLM service is unavailable or demo behavior is enabled.

## System Architecture

```mermaid
flowchart TB
    U["User Browser"]

    subgraph FE["Frontend — React + Vite"]
        UI["Public, user, and admin interfaces"]
        AUTH["Authentication context and route guards"]
        API["Axios / Fetch API clients"]
        UI --> AUTH --> API
    end

    subgraph BE["Backend — Node.js + Express"]
        GW["REST API<br/>/api/v1"]
        MW["Helmet, CORS, sessions, JWT, validation"]
        CTRL["Controllers"]
        SVC["Business and integration services"]
        GW --> MW --> CTRL --> SVC
    end

    subgraph DS["Data and Storage"]
        PG[("PostgreSQL / pgvector")]
        SEQ["Sequelize models"]
        SB["Supabase Storage"]
        PG --- SEQ
    end

    subgraph AI["RAG / AI Layer"]
        FAST["FastAPI RAG service"]
        RET["Hybrid retrieval<br/>FAISS + BM25"]
        EMB["BGE embeddings"]
        RR["Cross-encoder reranker"]
        LLM["Groq, Ollama, or local GGUF"]
        FAST --> RET
        RET --> EMB
        RET --> RR
        RR --> LLM
    end

    PRE["Precedent embedding service"]
    HF["Hugging Face summarization API"]

    U --> UI
    API --> GW
    SVC --> SEQ
    SEQ --> PG
    SVC --> SB
    SVC -->|"POST /answer"| FAST
    SVC -->|"precedent embedding"| PRE
    PRE -->|"384-dim vectors"| PG
    SVC -->|"document summary fallback or API"| HF

    classDef external fill:#f8fafc,stroke:#64748b,color:#0f172a
    class PG,SB,HF external
```

### Request Flow

1. The React frontend authenticates the user and sends requests to the Express API.
2. Express validates requests, enforces JWT/session and role checks, then routes work to domain services.
3. Chat queries are persisted in PostgreSQL before and after model inference.
4. The Express chat service calls the configured FastAPI RAG endpoint with a bearer token.
5. The RAG service retrieves and reranks legal context, generates a response through the selected language-model backend, and returns citations and confidence metadata.
6. Precedent searches attempt pgvector similarity retrieval first and fall back to tokenized keyword matching.
7. Summary, feedback, and history operations are stored as structured PostgreSQL records.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 7, React Router, TanStack Query, Tailwind CSS, Radix UI, Recharts |
| API | Node.js, Express 5, JWT, Passport, Helmet, Morgan, CORS, Multer |
| Persistence | PostgreSQL, Sequelize, pgvector support |
| Storage | Supabase Storage |
| RAG | Python, FastAPI, FAISS, BM25, Hugging Face Transformers, PyTorch |
| Embeddings | `BAAI/bge-base-en-v1.5` |
| Reranking | `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| Language model backends | Groq, Ollama, or local GGUF via `llama-cpp-python` |
| Document summarization | PDF, DOCX, DOC, and plain-text extraction; Hugging Face Inference API integration |
| Email | Nodemailer |

## Repository Structure

```text
Digital-Legal-Advisor/
├── frontend/                 # React SPA and Vite build configuration
│   └── src/
│       ├── api/              # HTTP clients and API endpoints
│       ├── components/       # Shared UI and route guards
│       ├── context/          # Authentication and admin theme state
│       ├── hooks/            # Feature and data hooks
│       ├── pages/            # Public, user, and admin screens
│       └── services/         # Frontend domain integrations
├── backend/                  # Express REST API
│   ├── src/
│   │   ├── config/           # Database, JWT, and Passport configuration
│   │   ├── controllers/      # HTTP request handlers
│   │   ├── middlewares/      # Auth, authorization, uploads, validation
│   │   ├── models/           # Sequelize models and associations
│   │   ├── routes/           # Versioned API route definitions
│   │   ├── services/         # Domain and external integrations
│   │   ├── utils/            # Storage, logging, pagination, response helpers
│   │   └── validators/       # Request validation schemas
│   ├── precedent_semantic/   # Precedent embedding server and import tools
│   ├── python_service/       # Alternate fine-tuned RAG implementation
│   └── scripts/              # Data import utilities
├── python_rag_service/       # Primary documented hybrid RAG microservice
├── llm-service/              # Container-oriented FastAPI fine-tuned model service
└── README.md
```

## Prerequisites

- Node.js 18 or newer and npm
- Python 3.10 or newer
- PostgreSQL, preferably with the `pgvector` extension for precedent embeddings
- Supabase project, for storage-dependent features
- A Groq API key, Ollama, or a compatible local GGUF model
- Optional: SMTP credentials and Google OAuth credentials

## Installation

Clone the repository and install the frontend and backend dependencies.

```bash
git clone https://github.com/coderwahaj/Digital-Legal-Advisor.git
cd Digital-Legal-Advisor

cd frontend
npm install

cd ../backend
npm install
```

Install the primary RAG service dependencies.

```bash
cd ../python_rag_service
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

## Environment Configuration

Create untracked `.env` files rather than committing credentials.

### Backend

Create `backend/.env`:

```dotenv
NODE_ENV=development
PORT=5000
API_PREFIX=/api/v1
CORS_ORIGIN=http://localhost:5173
FRONTEND_URL=http://localhost:5173
SESSION_SECRET=replace-with-a-long-random-value

# PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=digital_legal_advisor
DB_USER=postgres
DB_PASSWORD=replace-with-your-password
DB_SSL=false
# Alternative: DATABASE_URL=postgresql://user:password@host:5432/database

# Authentication
JWT_SECRET=replace-with-a-random-secret
JWT_EXPIRE=7d
JWT_REFRESH_SECRET=replace-with-a-different-random-secret
JWT_REFRESH_EXPIRE=30d

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:5000/api/v1/auth/google/callback

# RAG integration
PYTHON_SERVICE_URL=http://localhost:8000
LLM_API_KEY=replace-with-the-rag-service-api-key
LLM_TIMEOUT_MS=180000
DEMO_MODE=false

# Supabase
SUPABASE_URL=
SUPABASE_SERVICE_KEY=

# Email
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=

# Optional Hugging Face summarization
HUGGINGFACE_API_TOKEN=

# Optional precedent embedding service
PRECEDENT_EMBED_URL=http://localhost:5001
```

### Frontend

Create `frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:5000/api/v1
```

### Primary RAG Service

Copy `python_rag_service/.env.example` to `python_rag_service/.env`, then configure one supported backend:

| Variable | Purpose |
| --- | --- |
| `BACKEND` | `groq`, `ollama`, or `local` |
| `GROQ_API_KEY` | Required when using Groq |
| `GROQ_MODEL` | Groq model identifier |
| `OLLAMA_MODEL` | Ollama model name |
| `OLLAMA_BASE_URL` | Ollama base URL |
| `GGUF_PATH` | Full path to a GGUF model for local inference |
| `VECTOR_STORE_DIR` | Vector-store directory relative to the RAG service |
| `SERVICE_API_KEY` | Bearer key expected from the Express backend |
| `SERVICE_PORT` | RAG service port |

Example Groq configuration:

```dotenv
BACKEND=groq
GROQ_API_KEY=replace-with-your-key
GROQ_MODEL=llama-3.1-8b-instant
VECTOR_STORE_DIR=vector_store_v2
SERVICE_API_KEY=replace-with-the-rag-service-api-key
SERVICE_PORT=8000
```

The RAG service must have a valid `VECTOR_STORE_DIR` containing the FAISS index and chunk metadata.

## Running the Application

Start each process in a separate terminal.

### 1. PostgreSQL

Create the database and, when using precedent embeddings, enable pgvector:

```sql
CREATE DATABASE digital_legal_advisor;
CREATE EXTENSION IF NOT EXISTS vector;
```

### 2. RAG service

```bash
cd python_rag_service
source .venv/bin/activate
uvicorn api_server:app --host 0.0.0.0 --port 8000
```

Verify it is running:

```bash
curl http://localhost:8000/health
```

Interactive API documentation is available at `http://localhost:8000/docs`.

### 3. Precedent embedding service (optional)

```bash
cd backend/precedent_semantic
pip install -r requirements.txt
uvicorn embed_server:app --host 0.0.0.0 --port 5001
```

### 4. Express backend

```bash
cd backend
npm run dev
```

The API listens on `http://localhost:5000` by default. Health endpoints are available at:

- `GET /health`
- `GET /api/v1/health`

### 5. React frontend

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173`.

## API Overview

The REST API is rooted at `/api/v1` unless `API_PREFIX` is changed.

| Area | Main endpoints |
| --- | --- |
| Authentication | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh-token`, Google OAuth routes |
| Users | `GET /users/me`, profile and account-management routes |
| Chat | `POST /chat`, `GET /chat/history`, `DELETE /chat/:queryId`, `POST /chat/feedback` |
| Summaries | `POST /summarizer/summarize`, `GET /summarizer/history`, summary detail and deletion routes |
| Precedents | `POST /precedents/search`, history, feedback, detail, and download routes |
| Datasets | Admin dataset management and statistics |
| Administration | Admin dashboard, user-management, and feedback-monitoring routes |

Protected routes expect:

```http
Authorization: Bearer <access-token>
```

Example chat request:

```bash
curl -X POST http://localhost:5000/api/v1/chat \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"message":"Explain the basic requirements for a valid contract","top_k":5}'
```

Example RAG request:

```bash
curl -X POST http://localhost:8000/answer \
  -H "Authorization: Bearer <rag-service-key>" \
  -H "Content-Type: application/json" \
  -d '{"query":"What provisions apply to breach of contract?","top_k":5}'
```

## RAG Service

The primary hybrid RAG implementation in `python_rag_service/` performs:

1. Query embedding with BGE.
2. Dense FAISS similarity retrieval.
3. Optional BM25 lexical retrieval.
4. Hybrid score fusion.
5. Cross-encoder reranking.
6. Context assembly and language-model generation.

It supports Groq, Ollama, and local GGUF backends. If a backend or retrieval source is unavailable, startup or request behavior is reported through health and error responses rather than silently changing configuration.

The repository also contains `llm-service/` and `backend/python_service/` for fine-tuned-model and container-oriented experimentation. Choose one RAG implementation explicitly and point `PYTHON_SERVICE_URL` at that implementation’s `/answer` endpoint.

## Data and Storage

Core Sequelize models include users, chat queries and responses, history records, feedback, document summaries, precedents, precedent searches, datasets, and activity logs.

Database setup is managed by the backend configuration and Sequelize. The repository does not include a complete migration set, so existing database/schema setup or the associated seed and import scripts may be required in a new environment.

Supabase is used for object storage through `SupabaseStorage`. Storage credentials and bucket configuration must be supplied before those features can initialize successfully.

## Security

- Helmet is enabled for HTTP security headers.
- CORS origin allowlisting is configurable.
- Protected API routes use JWT authentication.
- Passwords are hashed with bcrypt.
- Google OAuth and refresh-token flows are supported.
- Session cookies are HTTP-only and use secure cookies in production.
- RAG and storage integrations use bearer/API keys or service credentials.
- Upload endpoints enforce file type and size limits.

Never commit `.env` files, API keys, database credentials, Supabase service keys, JWT secrets, or OAuth secrets.

## Development

Frontend commands:

```bash
cd frontend
npm run dev
npm run build
npm test
npm run format.fix
```

Backend commands:

```bash
cd backend
npm run dev
npm start
npm run seed:admin
npm run db:seed
```

Database seed scripts should be run only against the intended environment.

## Known Limitations

- The project requires external credentials and local model/vector assets for some features.
- The active RAG implementation and vector-store format must match; startup fails if the configured store is missing.
- Model-generated legal guidance can be inaccurate or outdated.
- Some routes or integrations depend on separately provisioned Supabase, PostgreSQL, SMTP, Google OAuth, Groq, Ollama, or Hugging Face services.
- No automated backend test suite is included in the current package scripts.

## Contributing

Contributions are welcome. Before submitting a change:

1. Create a focused branch from `main`.
2. Keep API, frontend, and RAG changes isolated where practical.
3. Do not commit secrets or generated model/vector-store artifacts.
4. Run relevant frontend builds/tests and smoke-test affected API endpoints.
5. Document configuration or schema changes in this README.

## License

No license file is currently present in this repository. Use and redistribution rights are therefore not explicitly granted.
