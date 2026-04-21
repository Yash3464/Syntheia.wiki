### TECHNOLOGIES USED: 

5.1 Programming Languages

JavaScript (ES2022) — Frontend (React + Vite)
Python 3.11 — Backend (FastAPI serverless)
SQL — Supabase/PostgreSQL schema and RLS policies
JSON — API request/response format; JSONB for plan storage in DB

### 5.2 Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18 | UI component framework (SPA) |
| Vite | 5 | Build tool and development server |
| Framer Motion | 11 | Page transitions and micro-animations |
| Supabase JS Client | 2 | Browser-side authentication and database queries |
| Vanilla CSS | — | All styling (no utility framework) |

### 5.3 Backend 

| Technology | Version | Purpose |
|------------|---------|---------|
| FastAPI | 0.110 | REST API framework (Python) |
| Pydantic | 2.6 | Data validation and model definitions |
| httpx | 0.27 | Async HTTP client for Gemini AI REST calls |
| Supabase Python Client | 2.4 | Server-side database operations |
| uvicorn | 0.27 | ASGI server |

### 5.4 Database and Authentication

| Technology | Purpose |
|------------|---------|
| Supabase (PostgreSQL) | Primary database — stores user profiles and learning paths |
| Supabase Auth | Email/password authentication with JWT sessions |
| Row Level Security (RLS) | Users can only access their own rows — enforced at database level |
| localStorage | Client-side offline fallback (plan cached locally for instant load) |

### 5.5 AI

| Technology | Purpose |
|------------|---------|
| Google Gemini API | Generates MCQ quiz questions per topic; powers AI tutor chat |
| REST via httpx | Direct Gemini REST calls — no heavy SDK, keeps serverless bundle small |
| gemini-1.5-flash-8b | Primary model (high quota, fast response) |
| Fallback Chain | gemini-1.5-flash-8b → gemini-1.5-flash → gemini-pro on 429 rate-limit errors |

### 5.6 Deployment and Tools

| Service / Tool | Purpose |
|----------------|---------|
| Vercel | Hosts frontend (static CDN) and backend (Python serverless function) |
| GitHub | Source control repository |
| Vercel Serverless | Python backend runs as a single serverless function at /api/* |
| Git | Version control |
| npm | Frontend package management |
| pip | Python dependency management |

