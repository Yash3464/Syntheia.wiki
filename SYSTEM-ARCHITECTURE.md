## SYSTEM ARCHITECTURE:

### 4.1 Architecture Diagram

┌─────────────────────────────────────────────────────────┐
│                        USER BROWSER                     │
│ React SPA (Vite build - served from Vercel CDN)         │
│                                                         │
│ AppContext (Global State)                               │
│ ├── screen (current page)                               │
│ ├── user (Supabase auth user)                           │
│ ├── activePlan (LearningPath object)                    │
│ └── progress                                            │
└─────────────────────────────────────────────────────────┘
                        │
                        │ HTTPS requests to /api/*
                        ▼

┌──────────────────────────────────────────────────────────────┐
│            VERCEL SERVERLESS (api/index.py)                │
│ FastAPI application                                        │
│                                                            │
│ Routes:                                                    │
│ ├── /api/v1/quiz/*              Quiz generation            │
│ ├── /api/v1/chat/tutor          AI tutor chat             │
│ └── /api/v1/learning-paths/*    Plan CRUD                 │
└──────────────────────────────────────────────────────────────┘
             │                                │
             ▼                                ▼

┌──────────────────────────┐     ┌──────────────────────────────┐
│        Supabase         │     │      Google Gemini API       │
│ PostgreSQL DB          │     │      (REST via httpx)        │
│ + Auth                 │     │ - Quiz generation            │
│ + RLS policies         │     │ - Tutor chat responses       │
└──────────────────────────┘     └──────────────────────────────┘

### 4.2 Architecture Overview

Syntheia is deployed as a flat monorepo on Vercel, serving both the React frontend (as a static CDN build) and the Python FastAPI backend (as a serverless function at /api/*). There is no dedicated server — the backend runs statelessly on demand.
The frontend is a Single Page Application (SPA) managed entirely through React state. All navigation is state-driven — there is no URL routing. The global AppContext holds the current screen, authenticated user, active learning plan, and progress data.

The backend exposes a versioned REST API (/api/v1/). Its three main responsibilities are plan management (CRUD against Supabase), quiz generation (calling Gemini), and AI tutoring (calling Gemini with plan context injected into the system prompt).

### 4.3 Data Flow: Plan Generation

1. User completes onboarding — selects topic (python), level (beginner), pace (slow)
2. Frontend sends POST /api/v1/learning-paths/ with user_id, module_id, level, pace
3. FastAPI LearningPlanner generates topics deterministically from the module curriculum (no AI — fast and free)
4. Completed plan saved to Supabase learning_paths table as JSONB
5. Plan returned to frontend → saved to localStorage and React state
6. User lands on Dashboard → Calendar view

### 4.4 Data Flow: Day Completion

1. User opens a day in the Calendar → clicks "Complete Module"
2. QuizModal opens — frontend calls GET /api/v1/quiz/questions?topics=...
3. Gemini generates 3 MCQ questions for the day's topics
4. User answers → POST /api/v1/quiz/submit → score returned
5. If pass: POST /api/v1/learning-paths/{plan_id}/days/{day}/complete
6. Backend marks day completed → updates Supabase → returns updated plan
7. Frontend dispatches SET_PLAN → updates state + localStorage

### 4.5 Data Flow: Rescheduling

1. User navigates to the Reschedule screen and selects a mode:
  * Shift Forward: inserts N "Rest / Buffer Day" tasks before the first pending day → all content days shift forward
  * Requeue Missed: marks selected days as missed in their original slots → their content is cloned as new days at the end of the plan
2.POST /api/v1/learning-paths/{plan_id}/reschedule with shift_days or missed_days
3.Backend PlanRescheduler engine processes and mutates the plan object
4.Updated plan saved to Supabase and returned
5.Frontend dispatches SET_PLAN → Calendar reflects the new layout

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

