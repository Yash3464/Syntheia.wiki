### INTRODUCTION:

### 2.1 Background

The rise of online learning platforms has made programming education more accessible than ever. However, most platforms provide raw content — tutorials, videos, and exercises — without helping the learner understand what to study, when to study it, or whether they actually understood it. Learners are left to figure out structure, sequencing, and accountability on their own.

### 2.2 Motivation

Self-directed online learning has a well-documented completion problem. Learners often:
Start a topic without a clear roadmap, leading to gaps and confusion
Lose motivation after missing a few days, with no way to gracefully catch up
Move on to advanced topics without truly understanding the basics
Context-switch constantly between learning material, notes, and help forums

The motivation for Syntheia was to build a single, cohesive platform that removes every one of these friction points — not by adding more content, but by adding structure, accountability, and intelligence around the learning process.

### 2.3 Existing Systems

Several platforms partially address this problem:

| Platform | What it does | What it lacks |
|----------|--------------|---------------|
| **Coursera / Udemy** | Structured course with video content | No personalization; fixed curriculum |
| **Roadmap.sh** | Visual topic roadmaps | No scheduling, tracking, or quizzes |
| **LeetCode** | Practice problems | No structured learning path |
| **ChatGPT / Gemini** | Can answer questions on any topic | No memory of user's progress or plan |

### 2.4 Limitations of Existing Systems

No personalization: Courses are one-size-fits-all — same content for a beginner and an intermediate learner.
No adaptive scheduling: If a learner falls behind, platforms don't restructure the plan around their reality.
No comprehension gating: Learners can mark modules complete without demonstrating understanding.
Tool fragmentation: Learning material, note-taking, doubt resolution, and progress tracking are all separate tools.

### 2.5 Proposed Solution

Syntheia integrates four pillars into a single application:

Plan — An AI-assisted onboarding flow generates a fully structured, topic-sequenced, day-by-day curriculum personalized to the user's level and pace
Track — A visual calendar shows exactly which days are completed, pending, missed, or locked, giving learners a clear picture of their progress
Test — Before a day can be marked complete, the user must pass a short AI-generated quiz on that day's topics
Tutor — A floating AI chat assistant is available at all times, pre-loaded with the user's current plan and topic context for highly relevant responses

All data is persisted to Supabase (PostgreSQL) with a localStorage fallback for instant offline load.