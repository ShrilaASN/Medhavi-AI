# Medhavi AI — Inclusive Learning Companion

## Overview
AI-powered learning companion for Indian school students (Class 5–10). Fully personalised, accessible, and built for Bharat (offline-first).

## Architecture
- **Frontend**: React + Vite (TypeScript), `artifacts/medhavi/` — port 21021, preview path `/`
- **Backend**: Express + TypeScript, `artifacts/api-server/` — port 8080, path prefix `/api`
- **Monorepo**: pnpm workspace with shared libs (`lib/api-spec`, `lib/api-client-react`)

## Key Features
- **AI Lessons** — Claude claude-sonnet-4-5 generates personalised lessons per student, concept, language, and accessibility mode
- **Gap Detection** — Quiz → analyse → show colour-coded gaps (🔴 Needs Work, 🟡 Almost There, 🔵 Getting There)
- **Dyslexia Mode** — OpenDyslexic font, colour overlays (cream/blue/peach/mint), 0.12em letter spacing
- **ADHD Focus Mode** — One chunk at a time, pulse-border animation, Pomodoro timer
- **TTS (Read Aloud)** — Web Speech API in student's language (English/Hindi/Kannada/Tamil)
- **Voice Input** — SpeechRecognition API for hands-free answers
- **Bharat Mode** — Offline fallback to cached lessons/quizzes; toggle on home page
- **ASER Benchmarks** — Shows learning gap in years vs class level (ASER Centre 2023 data)
- **Teacher Dashboard** — All 10 students, ASER levels, intervention report generation
- **WhatsApp Reports** — Share progress report to parent via WhatsApp link
- **Inline SVG Illustrations** — Concept diagrams served from data file
- **Bridge Mode** — When ASER level < class level, starts from gap level and builds up

## Pages / Routes
| Route | Page |
|-------|------|
| `/` | Home — hero, Bharat Mode toggle, "Try Demo" |
| `/setup` | StudentSetup — name, class, subject, language, accessibility prefs |
| `/accessibility` | AccessibilityPanel — font, size, overlay, spacing, dark mode |
| `/quiz` | QuickQuiz — 5-question diagnostic quiz |
| `/analysis` | Analysis — gap badges + radar chart + ASER card |
| `/lesson` | Lesson — AI-generated lesson with TTS, ADHD chunks, illustrations |
| `/practice` | PracticeQuiz — AI-generated 5-question practice quiz with badge reward |
| `/progress` | Progress — bar chart + radar + badges + WhatsApp share |
| `/teacher` | Teacher — student table, stats, common gaps chart, interventions |

## API Endpoints (all under `/api`)
- `GET /students` — list all 10 mock students
- `POST /students` — save new student
- `GET /students/:id` — get student by ID
- `GET /quiz-bank` — full JSON quiz bank by subject/topic
- `GET /lessons/cache` — cached lessons (offline fallback)
- `POST /lessons/generate` — Claude AI lesson generation
- `POST /quiz/generate` — Claude AI quiz generation
- `POST /text/simplify` — Claude text simplification
- `POST /analysis/gaps` — gap detection from quiz results
- `GET /analysis/aser/:studentId` — ASER benchmark card
- `GET /teacher/stats` — aggregated class statistics
- `POST /teacher/intervention` — Claude intervention report
- `GET /content/illustrations` — inline SVG illustrations
- `GET /content/aser-benchmarks` — ASER benchmark data

## Data Files (artifacts/api-server/data/)
- `students.json` — 10 diverse students (different classes, languages, ASER levels, disabilities)
- `quiz_bank.json` — Questions for Math, Science, English, History (class 5-10)
- `lessons_cache.json` — 8 pre-written lessons (offline/demo fallback)
- `illustrations.json` — SVG diagrams for all key concepts
- `aser_benchmarks.json` — ASER 2023 India benchmarks by class level

## Environment Variables
- `ANTHROPIC_API_KEY` — Required for live AI features. App works fully with cached data without it.
- `SESSION_SECRET` — Set in Replit Secrets
- `PORT` — Set by workflow (21021 for frontend, 8080 for API)
- `BASE_PATH` — Set by workflow (`/` for frontend)

## Demo Mode
Click "Try Demo (Priya's Story)" on the home page to:
- Load Priya Sharma (STU001, Class 8, dyslexia mode ON)
- Enable Bharat Mode
- Pre-seed 3 math gaps
- Navigate directly to /analysis

## Important Notes
- The Anthropic SDK is dynamically imported: `await import("@anthropic-ai/sdk")`
- Model: `claude-sonnet-4-5` 
- All routes gracefully fall back to cached data when no API key is set
- Data path in built server: `join(__dirname, "../data")` (dist/ → data/)
- Recharts used for BarChart, RadarChart on Analysis, Progress, Teacher pages
- OpenDyslexic font loaded from cdnfonts.com CDN
