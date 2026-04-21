#                                                       SYNTHEIA - AI-Powered Learning Navigator
##                                                      AI · Full-Stack Web Development · EdTech   


**TEAM**

| Name | GitHub Handle |
|---|---|
| Rhythm Singhal | @Rhythm-029 |https://github.com/Rhythm-029
| Yashwardhan Singh | @Yash3464 |https://github.com/Yash3464
| Prathamesh Bhandare | @prathamesh |https://github.com/EngineeringKarma

Faculty Name: Yogesh Jadhav

## PROJECT OVERVIEW:

### 1.1 What is Syntheia?

Syntheia is a full-stack web application that generates personalized, AI-structured learning plans for programming topics. A user answers a short onboarding questionnaire (topic, skill level, daily availability), and the system automatically creates a day-by-day learning curriculum. The platform then tracks the user's progress through a visual calendar, conducts quizzes at the end of each day, provides an AI chat tutor, and intelligently reschedules missed days.

### 1.2 Problem Statement

Self-directed learners often struggle to:
- Know where to start and in what order to learn topics
- Stay consistent when life interrupts their schedule
- Gauge whether they've actually understood a topic before moving on
- Get immediate doubt resolution without switching between tools

Syntheia solves all four: it plans, tracks, tests, and tutors — all in one place.

### 1.3 Core Objectives
 1. Generate a structured, topic-sequenced learning plan using AI
 2. Provide a visual calendar interface to track daily progress
 3. Gate day completion behind a short topic quiz to ensure genuine learning
 4. Allow flexible rescheduling when the user misses days (without losing content)
 5. Provide an AI tutor chat assistant aware of the user's current plan and topic
 6. Persist all data to cloud (Supabase) with local-first offline fallback 

### 1.4 Key Features

 1. AI Plan Generation — Deterministic, structured day-by-day curriculum tailored to topic, level, and pace
 2. Visual Calendar — Weekly grid view showing completed, missed, locked, and pending days
 3. Quiz-Gated Completion — Gemini-powered MCQs must be passed before the next day unlocks
 4. Smart Reschedule — Shift Forward (insert buffer days) or Requeue Missed (move content to end of plan)
 5. AI Tutor — Context-aware floating chat assistant powered by Google Gemini
 6. Progress Tracking — Completion ring, streak counter, and milestone markers
 7. Cloud + Offline Sync — Supabase cloud storage with localStorage fallback for zero-latency load
