
### IMPLEMENTATION:

*Repository*
GitHub: [Syntheia Repository Link](https://github.com/Yash3464/Syntheia)
Live App: [Syntheia website link](https://syntheia-deploy.vercel.app/)

### Project Setup 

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

**Code Structure**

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

**Key Code Snippets**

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

**AI Tutor Context Injection (chat.py)**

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
| SUPABASE_URL | All | Supabase project URL |
| SUPABASE_ANON_KEY | All | Public anon key |
| SUPABASE_SERVICE_ROLE_KEY | All | Server-side admin key |
| VITE_SUPABASE_URL | Production + Preview | Baked into frontend at build time |
| VITE_SUPABASE_ANON_KEY | Production + Preview | Baked into frontend at build time |
| GROQ_API_KEY | All | GROQ AI API key |

*_Note:* VITE_ prefixed variables are baked into the frontend bundle at build time. They must be set in Vercel for both Production and Preview environments separately — they are not available at runtime._

Frontend Screen Map

| Screen | File | Description |
|--------|------|-------------|
| Splash | SplashScreen.jsx | Loading screen with animated SYNTHEIA watermark |
| Welcome | WelcomeScreen.jsx | Landing page with sign in / sign up options |
| Auth | AuthScreen.jsx | Email/password login and signup form |
| Onboarding | OnboardingScreen.jsx | Topic, level, and pace questionnaire |
| Plan Preview | PlanPreviewScreen.jsx | Shows generated plan summary before confirming |
| Dashboard | DashboardScreen.jsx | Main hub: today's task, streak, completion ring |
| Calendar | CalendarViewScreen.jsx | Weekly grid calendar with day detail panel |
| Progress | ProgressScreen.jsx | Completion percentage, milestones, streak tracking |
| Reschedule | RescheduleScreen.jsx | Two-mode rescheduler UI |

API Endpoints Reference
Base URL: https://syntheia-deploy.vercel.app/api/v1

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /quiz/questions | Generate quiz MCQs. Query param: topics=Variables,Loops |
| POST | /quiz/submit | Submit answers, receive score |
| POST | /chat/tutor | Send message to AI tutor |
| POST | /learning-paths/ | Create a new learning plan |
| GET | /learning-paths/modules/available | List available learning modules |
| GET | /learning-paths/{plan_id} | Fetch a specific plan |
| GET | /learning-paths/user/{user_id} | Fetch active plan for a user |
| POST | /learning-paths/{plan_id}/reschedule | Reschedule plan |
| GET | /learning-paths/{plan_id}/progress | Get progress summary |
| POST | /learning-paths/{plan_id}/days/{day_number}/complete | Mark a day completed |

