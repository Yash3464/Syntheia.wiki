## METHODOLOGY:

Step-by-Step System Workflow:-

### 6.1 User Onboarding
The user signs up (email + password via Supabase Auth) and is guided through a short questionnaire:

* Which topic to learn (e.g., Python)
* Their current skill level (Beginner / Intermediate / Advanced)
* Their daily study availability (Slow / Medium / Fast pace)

### 6.2 Plan Generation
The backend LearningPlanner reads the selected module's topic curriculum and slices it into days using the pacing rules below. This process is deterministic (no AI), making it fast, consistent, and free.

Pacing Rules (topics per day / estimated minutes):

| Level | Slow | Medium | Fast |
|-------|------|--------|------|
| Beginner | 1 topic / 60 min | 2 topics / 90 min | 3 topics / 120 min |
| Intermediate | 1 topic / 75 min | 2 topics / 120 min | 3 topics / 150 min |
| Advanced | 1 topic / 90 min | 2 topics / 150 min | 3 topics / 180 min |

The output is a LearningPath object containing an array of DailyTask objects, each with topic IDs, topic names, estimated time, and status (pending by default).

### 6.3 Plan Saved and Displayed
The generated plan is saved to Supabase and returned to the frontend. It is cached in localStorage for instant future loads. The user is taken to the Dashboard and Calendar view.

### 6.4 Daily Study Loop
Each day, the user:

 * Opens the calendar and selects the current day
 * Reviews the topics and estimated time in the detail panel
 * Clicks "Complete Module" when ready

### 6.5 Quiz Gating
Before a day is marked complete, the user must pass a quiz:

 * Frontend calls GET /api/v1/quiz/questions?topics=Variables,Loops
 * Gemini generates 3 multiple-choice questions specific to those topics
 * User answers all questions
 * POST /api/v1/quiz/submit — score is returned
 * Pass: day is marked completed, next day unlocked
 * Fail: user is encouraged to review and retry

Buffer and Rest days skip the quiz — a simple "Skip Rest Day" button is shown instead.

### 6.6 Rescheduling (When Days Are Missed)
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

### 6.7 AI Tutor
A floating ⚡ button is accessible from any screen. Clicking it opens a chat panel. The backend injects the user's current plan, active day, and topics into the Gemini system prompt, making the tutor context-aware.

## ALGORITHMS USED

### 6.7.1 Plan Generation Algorithm:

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

### Calendar Date Calculation

Day dates are computed as: start_date + array_index (not day_number). This is why inserting physical buffer task objects into the array is what shifts all subsequent dates forward — it is a deliberate design choice that makes the Shift Forward rescheduler work correctly.
Day Lock Logic.

A day is locked if the immediately preceding day has status pending or in_progress. Days with status missed are treated as passed — they do not block subsequent days from unlocking.

### 6.8 FLOWCHARTS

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
