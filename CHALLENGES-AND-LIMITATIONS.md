## CHALLENGES AND LIMITATIONS:

Challenges Faced During Development

| # | Challenge | Root Cause | Solution Applied |
|---|-----------|------------|------------------|
| 1 | Vercel serverless Lambda bundle exceeded the 250 MB size limit | google-generativeai SDK includes gRPC and heavy C extensions | Removed the SDK entirely; switched to direct Gemini REST calls via httpx — reduced bundle to ~30 MB |
| 2 | ModuleNotFoundError in serverless environment | Python serverless function couldn't locate backend/ modules | Fixed sys.path in api/index.py to explicitly include both repo root and backend/ directory |
| 3 | VITE_ environment variables not available at runtime | VITE_ prefixed vars are baked into the frontend at build time, not injected at runtime | Set all VITE_ variables in Vercel for both Production and Preview environments separately |
| 4 | Calendar dates not shifting after Shift Forward reschedule | Calendar computes dates as start_date + array_index, not day_number | Fixed the rescheduler to physically insert buffer DailyTask objects into the array rather than only changing day_number values |
| 5 | Missed days blocking all subsequent day unlocks | Lock logic treated missed like pending, stopping progression | Updated lock logic to treat status=missed as "passed" — only pending and in_progress statuses block the next day |
| 6 | Pydantic v2 model mutation silently failing | Pydantic v2 models are immutable by default; direct field assignment has no effect | Replaced all direct field assignments with .model_copy(update={...}) — the correct Pydantic v2 mutation pattern |
| 7 | total_days not increasing after Requeue Missed | Same Pydantic v2 mutation issue — the plan object was not actually being updated | Resolved by applying the model_copy fix consistently across the rescheduler |
| 8 | Gemini API 429 rate limit errors crashing the quiz | Free tier Gemini quota is low; rapid quiz attempts hit the limit | Implemented a model fallback chain: gemini-1.5-flash-8b → gemini-1.5-flash → gemini-pro with graceful error messaging |

### Limitations of the Current System

 * Single learning module — Only Python is implemented. Web Development, DSA, Data Science, and SQL are planned but not yet available.
 * Desktop-first design — The UI is not optimised for mobile or tablet viewports.
 * Gemini free-tier quota — The AI Tutor and quiz features depend on Gemini API quota. High usage may hit rate limits even with the fallback chain.
 * No email notifications — There are no reminders for daily study or streak maintenance.
 * No collaborative features — Plans are individual; there is no way to share a plan or study with teammates.
 * No spaced repetition — Quiz topics are not revisited based on previous performance; each day's quiz is independent.

