                        SYNTHEIA - AI-Powered Learning Navigator


--> TEAM:

| Name | GitHub Handle |
|---|---|
| Rhythm Singhal | @Rhythm-029 |https://github.com/Rhythm-029
| Yashwardhan Singh | @Yash3464 |https://github.com/Yash3464
| Prathamesh Bhandare | @prathamesh |https://github.com/EngineeringKarma

Faculty Name: Yogesh Jadhav


--> PROJECT OVERVIEW:

1.1 What is Syntheia?

Syntheia is a full-stack web application that generates personalized, AI-structured learning plans for programming topics. A user answers a short onboarding questionnaire (topic, skill level, daily availability), and the system automatically creates a day-by-day learning curriculum. The platform then tracks the user's progress through a visual calendar, conducts quizzes at the end of each day, provides an AI chat tutor, and intelligently reschedules missed days.

1.2 Problem Statement

Self-directed learners often struggle to:
- Know where to start and in what order to learn topics
- Stay consistent when life interrupts their schedule
- Gauge whether they've actually understood a topic before moving on
- Get immediate doubt resolution without switching between tools

Syntheia solves all four: it plans, tracks, tests, and tutors — all in one place.

1.3 Core Objectives
 1. Generate a structured, topic-sequenced learning plan using AI
 2. Provide a visual calendar interface to track daily progress
 3. Gate day completion behind a short topic quiz to ensure genuine learning
 4. Allow flexible rescheduling when the user misses days (without losing content)
 5. Provide an AI tutor chat assistant aware of the user's current plan and topic
 6. Persist all data to cloud (Supabase) with local-first offline fallback 

1.4 Key Features

 1. AI Plan Generation — Deterministic, structured day-by-day curriculum tailored to topic, level, and pace
 2. Visual Calendar — Weekly grid view showing completed, missed, locked, and pending days
 3. Quiz-Gated Completion — Gemini-powered MCQs must be passed before the next day unlocks
 4. Smart Reschedule — Shift Forward (insert buffer days) or Requeue Missed (move content to end of plan)
 5. AI Tutor — Context-aware floating chat assistant powered by Google Gemini
 6. Progress Tracking — Completion ring, streak counter, and milestone markers
 7. Cloud + Offline Sync — Supabase cloud storage with localStorage fallback for zero-latency load

--> INTRODUCTION:

2.1 Background

The rise of online learning platforms has made programming education more accessible than ever. However, most platforms provide raw content — tutorials, videos, and exercises — without helping the learner understand what to study, when to study it, or whether they actually understood it. Learners are left to figure out structure, sequencing, and accountability on their own.

2.2 Motivation

Self-directed online learning has a well-documented completion problem. Learners often:
Start a topic without a clear roadmap, leading to gaps and confusion
Lose motivation after missing a few days, with no way to gracefully catch up
Move on to advanced topics without truly understanding the basics
Context-switch constantly between learning material, notes, and help forums

The motivation for Syntheia was to build a single, cohesive platform that removes every one of these friction points — not by adding more content, but by adding structure, accountability, and intelligence around the learning process.

2.3 Existing Systems

Several platforms partially address this problem:

| Platform | What it does | What it lacks |
|----------|--------------|---------------|
| **Coursera / Udemy** | Structured course with video content | No personalization; fixed curriculum |
| **Roadmap.sh** | Visual topic roadmaps | No scheduling, tracking, or quizzes |
| **LeetCode** | Practice problems | No structured learning path |
| **ChatGPT / Gemini** | Can answer questions on any topic | No memory of user's progress or plan |

2.4 Limitations of Existing Systems

No personalization: Courses are one-size-fits-all — same content for a beginner and an intermediate learner.
No adaptive scheduling: If a learner falls behind, platforms don't restructure the plan around their reality.
No comprehension gating: Learners can mark modules complete without demonstrating understanding.
Tool fragmentation: Learning material, note-taking, doubt resolution, and progress tracking are all separate tools.

2.5 Proposed Solution

Syntheia integrates four pillars into a single application:

Plan — An AI-assisted onboarding flow generates a fully structured, topic-sequenced, day-by-day curriculum personalized to the user's level and pace
Track — A visual calendar shows exactly which days are completed, pending, missed, or locked, giving learners a clear picture of their progress
Test — Before a day can be marked complete, the user must pass a short AI-generated quiz on that day's topics
Tutor — A floating AI chat assistant is available at all times, pre-loaded with the user's current plan and topic context for highly relevant responses

All data is persisted to Supabase (PostgreSQL) with a localStorage fallback for instant offline load.

--> OBJECTIVES AND SCOPE:

3.1 Project Objectives

1. Personalized Plan Generation — Generate a structured, topic-sequenced learning plan based on the user's chosen subject, skill level (beginner / intermediate / advanced), and daily study pace (slow / medium / fast)
2. Visual Progress Tracking — Provide a weekly calendar interface that clearly displays each day's status: completed, pending, missed, or locked
3. Comprehension Gating via Quiz — Require users to pass a short AI-generated multiple-choice quiz before a day can be marked complete
4. Flexible Rescheduling — Allow users to recover from missed days without losing content, either by shifting the plan forward or requeueing missed topics at the end
5. Contextual AI Tutoring — Provide an AI chat assistant that is pre-loaded with the user's current plan, active day, and topic so responses are always relevant
6. Reliable Data Persistence — Sync all plan data to Supabase cloud storage while maintaining a localStorage cache for zero-latency offline loads

3.2 Scope of the Project

-> IN SCOPE:

1. User authentication (signup / login via Supabase Auth)
2. Onboarding flow to capture topic, level, and pace
3. Plan generation for the Python learning module (beginner → intermediate → advanced)
4. Day-by-day calendar view with detail panel
5. Quiz generation and submission via Google Gemini API
6. Two-mode rescheduler (Shift Forward + Requeue Missed)
7. AI tutor chat with plan-aware system prompt
8. Progress screen with completion metrics and streak tracking
9. Full deployment on Vercel (frontend + Python serverless backend)

-> OUT OF SCOPE(CURRENT VERSION):

1. Mobile-responsive design (desktop-first)
2. Additional learning modules beyond Python
3. Social / collaborative features
4. Email or push notifications
5. Offline quiz capability

3.3 Applications and Use Cases

1. Students learning to code who want a structured plan rather than unguided tutorials
2. Bootcamp prep — someone preparing for a coding bootcamp who needs to cover Python fundamentals in a fixed number of weeks
3. Returning learners who previously started and abandoned a course and need a forgiving, reschedulable plan
4. Self-paced professionals who have limited time per day and need a plan that fits around their schedule

3.4 Expected Outcomes

1. A fully functional web application accessible at a public URL
2. A personalized Python learning plan generated in under 3 seconds
3. Quiz questions generated by Gemini relevant to each day's exact topics
4. Seamless plan recovery when days are missed, with no content lost
5. An AI tutor that gives contextually accurate answers based on the user's current study topic

--> SYSTEM ARCHITECTURE:

4.1 Architecture Diagram

┌──────────────────────────────────────────────────────────────┐
│                        USER BROWSER                         │
│ React SPA (Vite build - served from Vercel CDN)             │
│                                                            │
│ AppContext (Global State)                                  │
│ ├── screen (current page)                                  │
│ ├── user (Supabase auth user)                              │
│ ├── activePlan (LearningPath object)                       │
│ └── progress                                               │
└──────────────────────────────────────────────────────────────┘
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

4.2 Architecture Overview

Syntheia is deployed as a flat monorepo on Vercel, serving both the React frontend (as a static CDN build) and the Python FastAPI backend (as a serverless function at /api/*). There is no dedicated server — the backend runs statelessly on demand.
The frontend is a Single Page Application (SPA) managed entirely through React state. All navigation is state-driven — there is no URL routing. The global AppContext holds the current screen, authenticated user, active learning plan, and progress data.

The backend exposes a versioned REST API (/api/v1/). Its three main responsibilities are plan management (CRUD against Supabase), quiz generation (calling Gemini), and AI tutoring (calling Gemini with plan context injected into the system prompt).

4.3 Data Flow: Plan Generation

1. User completes onboarding — selects topic (python), level (beginner), pace (slow)
2. Frontend sends POST /api/v1/learning-paths/ with user_id, module_id, level, pace
3. FastAPI LearningPlanner generates topics deterministically from the module curriculum (no AI — fast and free)
4. Completed plan saved to Supabase learning_paths table as JSONB
5. Plan returned to frontend → saved to localStorage and React state
6. User lands on Dashboard → Calendar view

4.4 Data Flow: Day Completion

1. User opens a day in the Calendar → clicks "Complete Module"
2. QuizModal opens — frontend calls GET /api/v1/quiz/questions?topics=...
3. Gemini generates 3 MCQ questions for the day's topics
4. User answers → POST /api/v1/quiz/submit → score returned
5. If pass: POST /api/v1/learning-paths/{plan_id}/days/{day}/complete
6. Backend marks day completed → updates Supabase → returns updated plan
7. Frontend dispatches SET_PLAN → updates state + localStorage

4.5 Data Flow: Rescheduling

1. User navigates to the Reschedule screen and selects a mode:
  * Shift Forward: inserts N "Rest / Buffer Day" tasks before the first pending day → all content days shift forward
  * Requeue Missed: marks selected days as missed in their original slots → their content is cloned as new days at the end of the plan
2.POST /api/v1/learning-paths/{plan_id}/reschedule with shift_days or missed_days
3.Backend PlanRescheduler engine processes and mutates the plan object
4.Updated plan saved to Supabase and returned
5.Frontend dispatches SET_PLAN → Calendar reflects the new layout

--> TECHNOLOGIES USED: 

5.1 Programming Languages

JavaScript (ES2022) — Frontend (React + Vite)
Python 3.11 — Backend (FastAPI serverless)
SQL — Supabase/PostgreSQL schema and RLS policies
JSON — API request/response format; JSONB for plan storage in DB

5.2 Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18 | UI component framework (SPA) |
| Vite | 5 | Build tool and development server |
| Framer Motion | 11 | Page transitions and micro-animations |
| Supabase JS Client | 2 | Browser-side authentication and database queries |
| Vanilla CSS | — | All styling (no utility framework) |

5.3 Backend 

| Technology | Version | Purpose |
|------------|---------|---------|
| FastAPI | 0.110 | REST API framework (Python) |
| Pydantic | 2.6 | Data validation and model definitions |
| httpx | 0.27 | Async HTTP client for Gemini AI REST calls |
| Supabase Python Client | 2.4 | Server-side database operations |
| uvicorn | 0.27 | ASGI server |

5.4 Database and Authentication

| Technology | Purpose |
|------------|---------|
| Supabase (PostgreSQL) | Primary database — stores user profiles and learning paths |
| Supabase Auth | Email/password authentication with JWT sessions |
| Row Level Security (RLS) | Users can only access their own rows — enforced at database level |
| localStorage | Client-side offline fallback (plan cached locally for instant load) |

5.5 AI

| Technology | Purpose |
|------------|---------|
| Google Gemini API | Generates MCQ quiz questions per topic; powers AI tutor chat |
| REST via httpx | Direct Gemini REST calls — no heavy SDK, keeps serverless bundle small |
| gemini-1.5-flash-8b | Primary model (high quota, fast response) |
| Fallback Chain | gemini-1.5-flash-8b → gemini-1.5-flash → gemini-pro on 429 rate-limit errors |

5.6 Deployment and Tools

| Service / Tool | Purpose |
|----------------|---------|
| Vercel | Hosts frontend (static CDN) and backend (Python serverless function) |
| GitHub | Source control repository |
| Vercel Serverless | Python backend runs as a single serverless function at `/api/*` |
| Git | Version control |
| npm | Frontend package management |
| pip | Python dependency management |

--> METHODOLOGY:

Step-by-Step System Workflow:-

6.1 User Onboarding
The user signs up (email + password via Supabase Auth) and is guided through a short questionnaire:

* Which topic to learn (e.g., Python)
* Their current skill level (Beginner / Intermediate / Advanced)
* Their daily study availability (Slow / Medium / Fast pace)

6.2 Plan Generation
The backend LearningPlanner reads the selected module's topic curriculum and slices it into days using the pacing rules below. This process is deterministic (no AI), making it fast, consistent, and free.

Pacing Rules (topics per day / estimated minutes):

| Level | Slow | Medium | Fast |
|-------|------|--------|------|
| Beginner | 1 topic / 60 min | 2 topics / 90 min | 3 topics / 120 min |
| Intermediate | 1 topic / 75 min | 2 topics / 120 min | 3 topics / 150 min |
| Advanced | 1 topic / 90 min | 2 topics / 150 min | 3 topics / 180 min |

The output is a LearningPath object containing an array of DailyTask objects, each with topic IDs, topic names, estimated time, and status (pending by default).

6.3 Plan Saved and Displayed
The generated plan is saved to Supabase and returned to the frontend. It is cached in localStorage for instant future loads. The user is taken to the Dashboard and Calendar view.

6.4 Daily Study Loop
Each day, the user:

 * Opens the calendar and selects the current day
 * Reviews the topics and estimated time in the detail panel
 * Clicks "Complete Module" when ready

6.5 Quiz Gating
Before a day is marked complete, the user must pass a quiz:

 * Frontend calls GET /api/v1/quiz/questions?topics=Variables,Loops
 * Gemini generates 3 multiple-choice questions specific to those topics
 * User answers all questions
 * POST /api/v1/quiz/submit — score is returned
 * Pass: day is marked completed, next day unlocked
 * Fail: user is encouraged to review and retry

Buffer and Rest days skip the quiz — a simple "Skip Rest Day" button is shown instead.

6.6 Rescheduling (When Days Are Missed)
Two rescheduling modes are available from the Reschedule screen:
Shift Forward (for planned breaks):

 * User selects how many days to shift (1–7)
 * Backend inserts that many Rest / Buffer Day task objects after the last completed day
 * All pending content days shift forward in the calendar accordingly
 * Best for: "I'm travelling for 3 days"

    Requeue Missed (for skipped days):

 * User selects which days they missed from a scrollable list
 * Those days are marked missed in their original positions; their content is cloned as new days appended to the end
 * The plan total increases by the number of requeued days
 * Topic sequence is fully preserved
 * Best for: "I genuinely skipped Day 3 and still want to learn that topic"

6.7 AI Tutor
A floating ⚡ button is accessible from any screen. Clicking it opens a chat panel. The backend injects the user's current plan, active day, and topics into the Gemini system prompt, making the tutor context-aware.

ALGORITHMS USED

6.7.1 Plan Generation Algorithm:

Input: module_id, level, pace

1. Load topic list for module_id filtered by level
2. Look up PACING_RULES[level][pace]
   -> (topics_per_day, max_minutes)

3. Split topic list into chunks of size topics_per_day

4. For each chunk, create a DailyTask with:
   - day_number = index + 1
   - topic_ids = chunk
   - estimated_time_minutes = len(chunk) * per_topic_minutes
   - status = "pending"

5. Return LearningPath(
   daily_tasks = tasks,
   total_days = len(tasks)
)

Calendar Date Calculation

Day dates are computed as: start_date + array_index (not day_number). This is why inserting physical buffer task objects into the array is what shifts all subsequent dates forward — it is a deliberate design choice that makes the Shift Forward rescheduler work correctly.
Day Lock Logic.

A day is locked if the immediately preceding day has status pending or in_progress. Days with status missed are treated as passed — they do not block subsequent days from unlocking.

6.8 FLOWCHARTS

6.8.1 Plan Generation Flow

User fills onboarding
        │
        ▼
POST /learning-paths/
        │
        ▼
LearningPlanner.generate()
   ├── Read module curriculum
   ├── Apply pacing rules
   └── Slice topics into DailyTask[]
        │
        ▼
Save to Supabase + localStorage
        │
        ▼
Redirect to Dashboard / Calendar

6.8.2 Day Completion Flow

User clicks "Complete Module"
        │
        ▼
QuizModal opens
GET /quiz/questions?topics=...
        │
        ▼
Gemini generates 3 MCQs
        │
        ▼
User answers → POST /quiz/submit
        │
        ├── Pass
        │    ▼
        │  Mark day completed
        │    │
        │    ▼
        │  POST /days/{day}/complete
        │  → Supabase updated
        │  → State + localStorage updated
        │
        └── Fail
             ▼
           Show retry message

--> IMPLEMENTATION:

**Repository**
GitHub: https://github.com/Yash3464/Syntheia
Live App: https://syntheia-deploy.vercel.app/

Project Setup 

# 1. Clone the repository
git clone https://github.com/Yash3464/Syntheia.git
cd Syntheia

# 2. Install frontend dependencies
npm install

# 3. Install backend dependencies
pip install -r requirements.txt

# 4. Create a .env file in the root directory
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=...
GEMINI_API_KEY=...

# 5. Set up the database (run in Supabase SQL editor)
# Paste contents of: database/schema.sql

# 6. Run frontend (http://localhost:5173)
npm run dev

# 7. Run backend in a separate terminal (http://localhost:8000)
npm run backend

Code Structure

/ (repo root - flat monorepo)
├── src/                           ← React frontend source
│   ├── components/               ← Reusable UI components
│   │   (QuizModal, AiAssistant, etc.)
│   ├── screens/                  ← Page-level screen components
│   ├── context/                  ← AppContext (global state)
│   └── main.jsx                  ← App entry point
│
├── index.html                    ← Vite entry HTML
├── vite.config.js                ← Build config → outputs to /dist
│
├── dist/
│
├── api/
│   └── index.py                  ← Vercel serverless Python entry point
│
├── backend/
│   └── app/
│       ├── core/
│       │   ├── planner.py        ← Deterministic plan generation
│       │   ├── modules.py        ← Topic curriculum definitions
│       │   └── rescheduler.py    ← Shift Forward + Requeue missed logic
│       │
│       ├── api/
│       │   └── endpoints/
│       │       ├── quiz.py       ← Quiz generation + submission
│       │       ├── chat.py       ← AI tutor endpoint
│       │       └── learning_paths.py ← Plan CRUD
│       │
│       └── models/
│           └── learning_path.py ← Pydantic models
│
├── requirements.txt              ← Python dependencies (used by Vercel runtime)
└── vercel.json                   ← Routing config

Vercel Routing Configuration

{
  "rewrites": [
    { "source": "/api/(.*)", "destination": "api/index.py" },
    { "source": "/(.*)",     "destination": "/$1" }
  ],
  "functions": {
    "api/index.py": { "maxDuration": 60, "memory": 1024 }
  }
}

All /api/* requests are routed to the Python serverless function. Everything else is served from the Vite static build.

Key Code Snippets

PACING_RULES = {
    "beginner":     {"slow": (1, 60),  "medium": (2, 90),  "fast": (3, 120)},
    "intermediate": {"slow": (1, 75),  "medium": (2, 120), "fast": (3, 150)},
    "advanced":     {"slow": (1, 90),  "medium": (2, 150), "fast": (3, 180)},
}

def generate(self, user_id, module_id, level, pace):
    topics = self.get_topics(module_id, level)
    topics_per_day, minutes_per_topic = PACING_RULES[level][pace]
    chunks = [topics[i:i+topics_per_day] for i in range(0, len(topics), topics_per_day)]
    daily_tasks = [
        DailyTask(
            day_number=idx + 1,
            topic_ids=[t.id for t in chunk],
            topics=[t.name for t in chunk],
            estimated_time_minutes=len(chunk) * minutes_per_topic,
            status="pending"
        )
        for idx, chunk in enumerate(chunks)
    ]
    return LearningPath(user_id=user_id, daily_tasks=daily_tasks, total_days=len(daily_tasks))

Shift Forward Rescheduler (rescheduler.py)

def shift_forward(self, plan: LearningPath, shift_days: int) -> LearningPath:
    last_completed_idx = max(
        (i for i, t in enumerate(plan.daily_tasks) if t.status == "completed"), default=-1
    )
    insert_at = last_completed_idx + 1
    buffer_tasks = [
        DailyTask(topics=["Rest / Buffer Day"], status="pending", estimated_time_minutes=0)
        for _ in range(shift_days)
    ]
    new_tasks = plan.daily_tasks[:insert_at] + buffer_tasks + plan.daily_tasks[insert_at:]
    # Renumber all tasks sequentially
    for i, task in enumerate(new_tasks):
        task = task.model_copy(update={"day_number": i + 1})
        new_tasks[i] = task
    return plan.model_copy(update={"daily_tasks": new_tasks, "total_days": len(new_tasks)})

AI Tutor Context Injection (chat.py)

system_prompt = f"""
You are Syntheia's AI tutor. The user is currently studying:
- Module: {plan_context.module_id}
- Level: {plan_context.level}
- Active Day: Day {plan_context.current_day}
- Today's Topics: {', '.join(current_topics)}

Answer questions clearly and concisely. Focus on the topics the user is currently studying.
"""

AppContext Persistence Strategy (React)

// On plan mutation — update state, localStorage, and Supabase simultaneously
const updatePlan = async (updatedPlan) => {
  dispatch({ type: "SET_PLAN", payload: updatedPlan });
  localStorage.setItem("syntheia_active_plan", JSON.stringify(updatedPlan));
  await supabase.from("learning_paths").update(updatedPlan).eq("plan_id", updatedPlan.plan_id);
};

Required Environment Variables (Vercel)

| Variable | Scope | Description |
|----------|-------|-------------|
| `SUPABASE_URL` | All | Supabase project URL |
| `SUPABASE_ANON_KEY` | All | Public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | All | Server-side admin key |
| `VITE_SUPABASE_URL` | Production + Preview | Baked into frontend at build time |
| `VITE_SUPABASE_ANON_KEY` | Production + Preview | Baked into frontend at build time |
| `GEMINI_API_KEY` | All | Google AI API key |

**_Note:** VITE_ prefixed variables are baked into the frontend bundle at build time. They must be set in Vercel for both Production and Preview environments separately — they are not available at runtime._

Frontend Screen Map

| Screen | File | Description |
|--------|------|-------------|
| Splash | `SplashScreen.jsx` | Loading screen with animated SYNTHEIA watermark |
| Welcome | `WelcomeScreen.jsx` | Landing page with sign in / sign up options |
| Auth | `AuthScreen.jsx` | Email/password login and signup form |
| Onboarding | `OnboardingScreen.jsx` | Topic, level, and pace questionnaire |
| Plan Preview | `PlanPreviewScreen.jsx` | Shows generated plan summary before confirming |
| Dashboard | `DashboardScreen.jsx` | Main hub: today's task, streak, completion ring |
| Calendar | `CalendarViewScreen.jsx` | Weekly grid calendar with day detail panel |
| Progress | `ProgressScreen.jsx` | Completion percentage, milestones, streak tracking |
| Reschedule | `RescheduleScreen.jsx` | Two-mode rescheduler UI |

API Endpoints Reference
Base URL: https://syntheia-deploy.vercel.app/api/v1

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/quiz/questions` | Generate quiz MCQs. Query param: `topics=Variables,Loops` |
| `POST` | `/quiz/submit` | Submit answers, receive score |
| `POST` | `/chat/tutor` | Send message to AI tutor |
| `POST` | `/learning-paths/` | Create a new learning plan |
| `GET` | `/learning-paths/modules/available` | List available learning modules |
| `GET` | `/learning-paths/{plan_id}` | Fetch a specific plan |
| `GET` | `/learning-paths/user/{user_id}` | Fetch active plan for a user |
| `POST` | `/learning-paths/{plan_id}/reschedule` | Reschedule plan |
| `GET` | `/learning-paths/{plan_id}/progress` | Get progress summary |
| `POST` | `/learning-paths/{plan_id}/days/{day_number}/complete` | Mark a day completed |

--> RESULTS: 

Results
Live Application

The application is fully deployed and accessible at:
https://syntheia-deploy.vercel.app/

Key Outputs

Plan Generation

 * A complete day-by-day Python learning plan is generated in under 3 seconds
 * Plans are personalized by level and pace:
 * A beginner on slow pace receives 1 topic per day (~60 min/day)
 * An advanced learner on fast pace receives 3 topics per day (~180 min/day)

Quiz System

* Gemini generates 3 MCQ questions per day completion, specific to that day's exact topics
* Questions are contextually accurate — quiz for "Variables & Data Types" is distinct from "Recursion & Decorators"
* Pass/fail feedback is immediate

Calendar View

 * Weekly grid accurately reflects plan state for all day types: completed, pending, missed, locked
 * Rescheduling (Shift Forward) correctly inserts buffer days and visually shifts all subsequent dates
 * Requeue Missed correctly appends cloned days to end of plan and increases total day count

AI Tutor

 * Context-aware responses — when asked "explain this", the tutor knows the user's current topic and plan stage
 * Gemini model fallback chain handles rate limits gracefully without crashing the UI

Observations

 * Removing the google-generativeai SDK (gRPC-heavy) in favour of direct REST calls via httpx reduced the Vercel serverless bundle from ~250MB (over the    Lambda limit) to ~30MB
 * Using localStorage as a local cache eliminates the perceived loading time — the plan renders instantly from cache while Supabase sync happens in the  background
 * status=missed treated as "passed" for lock logic was a critical design decision — without it, a single missed day would permanently block all subsequent days
 * Pydantic v2's immutability requirement (fixed by model_copy(update={...})) was the root cause of two separate bugs: total_days not updating on requeue, and plan mutations not persisting

Performance Metrics

| Operation | Result |
|----------|--------|
| Plan generation (API response) | < 3 seconds |
| Quiz question generation (Gemini) | 2–5 seconds |
| AI Tutor response | 2–6 seconds |
| Serverless bundle size | ~30 MB (well within 250 MB Vercel limit) |
| Plan load from localStorage | Instant (0 ms perceived latency) |

Sample Data
Example DailyTask Object (from daily_tasks JSONB):

{
  "day_number": 3,
  "date": null,
  "topic_ids": ["variables", "data_types"],
  "topics": ["Variables & Data Types", "Type Conversion"],
  "estimated_time_minutes": 60,
  "status": "pending",
  "actual_time_minutes": null,
  "completion_date": null,
  "notes": "",
  "resources": []
}

Status Values: pending | in_progress | completed | missed

--> CHALLENGES AND LIMITATIONS:

Challenges Faced During Development

| # | Challenge | Root Cause | Solution Applied |
|---|-----------|------------|------------------|
| 1 | Vercel serverless Lambda bundle exceeded the 250 MB size limit | `google-generativeai` SDK includes gRPC and heavy C extensions | Removed the SDK entirely; switched to direct Gemini REST calls via `httpx` — reduced bundle to ~30 MB |
| 2 | `ModuleNotFoundError` in serverless environment | Python serverless function couldn't locate `backend/` modules | Fixed `sys.path` in `api/index.py` to explicitly include both repo root and `backend/` directory |
| 3 | `VITE_` environment variables not available at runtime | `VITE_` prefixed vars are baked into the frontend at build time, not injected at runtime | Set all `VITE_` variables in Vercel for both Production and Preview environments separately |
| 4 | Calendar dates not shifting after Shift Forward reschedule | Calendar computes dates as `start_date + array_index`, not `day_number` | Fixed the rescheduler to physically insert buffer `DailyTask` objects into the array rather than only changing `day_number` values |
| 5 | Missed days blocking all subsequent day unlocks | Lock logic treated `missed` like `pending`, stopping progression | Updated lock logic to treat `status=missed` as "passed" — only `pending` and `in_progress` statuses block the next day |
| 6 | Pydantic v2 model mutation silently failing | Pydantic v2 models are immutable by default; direct field assignment has no effect | Replaced all direct field assignments with `.model_copy(update={...})` — the correct Pydantic v2 mutation pattern |
| 7 | `total_days` not increasing after Requeue Missed | Same Pydantic v2 mutation issue — the plan object was not actually being updated | Resolved by applying the `model_copy` fix consistently across the rescheduler |
| 8 | Gemini API 429 rate limit errors crashing the quiz | Free tier Gemini quota is low; rapid quiz attempts hit the limit | Implemented a model fallback chain: `gemini-1.5-flash-8b` → `gemini-1.5-flash` → `gemini-pro` with graceful error messaging |

Limitations of the Current System

 * Single learning module — Only Python is implemented. Web Development, DSA, Data Science, and SQL are planned but not yet available.
 * Desktop-first design — The UI is not optimised for mobile or tablet viewports.
 * Gemini free-tier quota — The AI Tutor and quiz features depend on Gemini API quota. High usage may hit rate limits even with the fallback chain.
 * No email notifications — There are no reminders for daily study or streak maintenance.
 * No collaborative features — Plans are individual; there is no way to share a plan or study with teammates.
 * No spaced repetition — Quiz topics are not revisited based on previous performance; each day's quiz is independent.

--> FUTURE SCOPE:

Future Scope
Planned Improvements
More Learning Modules

 * Web Development (HTML, CSS, JavaScript, React)
 * Data Science (NumPy, Pandas, Matplotlib, ML basics)
 * Data Structures and Algorithms (DSA)
 * SQL and Database Design

Each module would follow the same level × pace curriculum system already in place.
  Mobile-Responsive Design
 * The current UI is desktop-first. A responsive layout rebuild would make Syntheia accessible on phones and tablets — important for learners who study during commutes.
  Email and Push Notifications
 * Daily study reminders sent via email or browser push notifications to help learners maintain streaks and stay on schedule.
  Spaced Repetition for Quizzes
 * Integrate a spaced repetition algorithm (e.g., SM-2) so that topics the user struggled with in previous quizzes resurface at optimally spaced intervals for better long-term retention.
  Collaborative Plans
 * Allow users to share a learning plan with teammates or study partners, track each other's progress, and compete on streaks.
  Progress Export
 * Export a user's completed learning plan and quiz scores as a PDF certificate or progress report — useful for portfolio building or sharing with employers.
  Dark / Light Mode Toggle
 * A theme toggle for user preference, with system-default detection.
  Gemini Billing Integration
 * Enable paid Gemini API access to remove free-tier quota restrictions, ensuring the AI Tutor and quiz features are always available without rate limit degradation.
  AI-Generated Plan (vs Deterministic)
 * Optionally use Gemini to generate a fully custom curriculum from any free-text learning goal (e.g., "I want to build a REST API in 2 weeks"), not just pre-defined modules.

Research Opportunities

 * Adaptive difficulty — Dynamically adjust quiz difficulty and topics-per-day based on the user's quiz performance history
 * Learning style detection — Infer the user's learning style from interaction patterns and adapt content format accordingly
 * NLP-based doubt analysis — Cluster common tutor questions to identify which topics most learners find confusing, feeding insights back into the curriculum

--> CONCLUSION:

Summary of Work

Syntheia is a full-stack AI-powered learning platform built to solve a specific, well-defined problem: self-directed learners lack structure, accountability, and immediate support. The project delivers all four pillars — Plan, Track, Test, and Tutor — in a single cohesive web application.

The system generates a personalized day-by-day Python learning plan deterministically (fast, consistent, and token-free), tracks progress through a visual weekly calendar, gates completion behind AI-generated quizzes, and provides a context-aware AI tutor at all times. When life gets in the way, the Smart Reschedule feature ensures no content is ever lost — learners can always catch up.

The application is fully deployed at https://syntheia-deploy.vercel.app/ as a flat monorepo on Vercel, with a React + Vite frontend, a FastAPI Python serverless backend, Supabase for authentication and cloud storage, and Google Gemini for AI features.

Key Learnings

 * Serverless bundle size is a real constraint. Removing the google-generativeai SDK and switching to direct REST calls was a non-obvious fix that reduced the bundle from 250 MB (over the limit) to 30 MB. Always audit dependencies before deploying to serverless platforms.
 * Framework mutations can be silent bugs. Pydantic v2's immutability caused two separate production bugs that were difficult to trace. Understanding the mutation model of your libraries upfront avoids these.
 * Design matters for resilience. Using start_date + array_index (not day_number) for calendar date computation was a deliberate architectural choice that made the Shift Forward rescheduler trivially correct. Good data model design prevents entire classes of bugs.
 * Offline-first UX is achievable with localStorage. Caching the active plan locally and syncing to the cloud in the background delivers a seamless experience even on slow connections — at near-zero implementation cost.
 * AI features need fallback logic. Rate limits on free-tier AI APIs are real. A model fallback chain (flash-8b → flash → pro) made the product resilient without requiring a paid plan.

Final Outcome
Syntheia successfully demonstrates that a small team can build a polished, production-deployed EdTech product that meaningfully improves the self-directed learning experience. The architecture is modular and extensible — adding new learning modules, rescheduling strategies, or AI features requires minimal changes to the core system.

The project is live, functional, and ready for real users.

--> REFERENCES:

Frameworks and Libraries

 * React — https://react.dev/
 * Vite — https://vitejs.dev/
 * Framer Motion — https://www.framer.com/motion
 * FastAPI — https://fastapi.tiangolo.com/
 * Pydantic v2 — https://docs.pydantic.dev/latest
 * httpx — https://www.python-httpx.org/
 * uvicorn — https://www.uvicorn.org/

Platform and Services Documentation

 * Supabase Docs — https://supabase.com/docs
 * Supabase Auth — https://supabase.com/docs/guides/auth
 * Supabase Row Level Security — https://supabase.com/docs/guides/auth/row-level-security
 * Google Gemini API — https://ai.google.dev/gemini-api/docs
 * Vercel Deployment Docs — https://vercel.com/docs
 * Vercel Python Serverless Functions — https://vercel.com/docs/functions/runtimes/python
 * Vercel Environment Variables — https://vercel.com/docs/projects/environment-variables

Deployment and Source Control

 * GitHub Repository — https://github.com/Yash3464/Syntheia
 * Live Application — https://syntheia-deploy.vercel.app/

Additional Resources

 * Pydantic v2 Migration Guide (for .model_copy()) — https://docs.pydantic.dev/latest/migration
 * Vite Environment Variables Guide — https://vitejs.dev/guide/env-and-mode
 * Google AI Studio (for API key and quota management) — https://aistudio.google.com/