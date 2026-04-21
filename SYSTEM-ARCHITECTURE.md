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

