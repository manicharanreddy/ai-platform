# Testing Report — AI Career Platform

This report documents the existing test scripts in the repository, the safe non-destructive tests **actually executed** during verification, and the **recommended end-to-end (E2E) testing checklist** across all core application flows.

---

## 1. Existing Test Coverage in Repository

- **Automated Test Suites (`Jest` / `Mocha` / `Pytest`):** None currently configured.
  - `frontend/package.json` defines `react-scripts test`, but `frontend/src/` contains no `.test.js` files.
  - `backend/package.json` defines `start` and `dev` scripts only (no `test` script).
- **Manual / Ad-Hoc Verification Scripts Present in `backend/`:**
  - `backend/test-upload.js` — Posts `test-resume.txt` to `http://localhost:5000/api/resume/upload`
  - `backend/test-bias-check.js` & `backend/test-bias-checker.js` — Posts sample resume text to `http://localhost:5000/api/career/check-bias`
  - `backend/test-ai-mentor.js`, `backend/test_ai_mentor.js`, `backend/test_api.js` — Tests `POST /api/career/ai-mentor` or `python_bridge.js`
  - `backend/test_login.js` & `backend/test_users.js` — Connects directly to `MONGODB_URI` to inspect/verify `User` records
  - `backend/test-gemini.js` & `backend/list-gemini-models.js` — Tests Gemini REST API connectivity

---

## 2. Tests Actually Executed (Safe, Non-Destructive)

All tests below were executed in read-only or local CLI mode without mutating production MongoDB records.

### A. Live Deployment Read-Only Health Checks

| Check | Target | Method | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| Live Frontend Reachability | `https://ai-platform-lime-phi.vercel.app/` | `GET` | `HTTP 200` | **Passed** |
| Live Backend Health Endpoint | `https://ai-platform-2.onrender.com/health` | `GET` | `HTTP 200`, `{"status":"OK","timestamp":"2026-12-18T16:04:55.270Z","uptime":4.988050216}` | **Passed** |

### B. Local Python NLP/ML Engine CLI Verification (`backend/utils/ai_career_engine.py`)

| Operation | Input Used | Observed Output Summary | Status |
| :--- | :--- | :--- | :--- |
| `parse` | `backend/test-resume.txt` (`text`) | Returned valid JSON with `contact_info` (`"John Doe"`), `skills` (`["Python", "Java", "Javascript", "React", "5 Years", "Science"]`), `experience`, `education`, and `projects` | **Passed** *(note: `"5 Years"`/`"Science"` false positives and `"Node.js"` missed)* |
| `match` | Skills `["Python","JavaScript","React","Node.js"]`, role `"Full Stack Developer"` | Returned `match_score: 50.0`, `matching_skills: ["javascript", "node.js", "react"]`, `missing_skills: ["express", "html/css", "mongodb"]`, `salary_data: {"min": 90000, "max": 168000, "avg": 129000}` | **Passed** |
| `recommend` | Skills `["Python","JavaScript","React","Node.js"]` | Returned 5 ranked roles led by `Full Stack Developer` (`match_score: 50.0`, `similarity_score: 52.67`) and `Frontend Developer` (`match_score: 33.33`, `similarity_score: 38.41`) | **Passed** |
| `predict_future` | Skills `["Python","React"]` | Returned 5 predicted skills (`Data Science`, `Deep Learning`, `Artificial Intelligence`, `Machine Learning`, `Cybersecurity`) with growth rates (`32.1%`–`39%`); emitted a non-fatal Windows `loky`/`wmic` warning to stderr | **Passed** |
| `predict_questions` | `{"skills":["Python","React"],"experience":"2 years"}` | Returned tailored Technical & Behavioral questions (`category`, `difficulty`, `skill`, `relevance_score`) | **Passed** |
| `ai_mentor` | Query `"What skills should I learn next?"`, profile `Python, React` | Returned JSON with `intent: "learning"`, `skills_analyzed: ["Python", "React"]`, `confidence: 0.85`, and trend-based guidance | **Passed** |

> **CLI Note:** Passing unescaped JSON strings with spaces directly in PowerShell splits arguments; when invoked from Node.js via `child_process.spawn(pythonPath, [scriptPath, ...args])` in `python_bridge.js`, arguments are passed cleanly as an array without shell splitting.

---

## 3. Recommended End-to-End Testing Checklist (Manual / Staging Verification)

The following 10 functional areas have **not** been executed in an automated browser/database E2E run in this assessment and are recommended for manual verification against a local/staging instance (or a test account on the live app):

| # | Test Area | Steps to Verify | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **User Registration** | Navigate to `/register`, enter valid name, unique test email, matching password (`>= 6` chars), submit. | `POST /api/auth/register` returns `201` with JWT + user; `token`/`user` stored in `localStorage`; redirects to `/dashboard`. | Recommended |
| 2 | **User Login** | Navigate to `/login`, test email/password login and Google OAuth button (`/api/auth/google`). | `POST /api/auth/login` returns `200` with JWT; invalid password returns `401`; OAuth redirects to `/auth/callback` and then `/dashboard`. | Recommended |
| 3 | **Resume Upload** | Go to `/resume-upload`, upload a `.pdf` and a `.docx` file (`<= 5MB`). | `POST /api/resume/upload` returns `200` with `success: true` and `filename`. | Recommended |
| 4 | **Resume Parsing** | Inspect the Upload Result card after upload completes. | Displays extracted `contact_info`, `skills`, `experience`, `education`, and `projects`; saves `resumeData` in `localStorage`. | Recommended |
| 5 | **Job Role Submission** | Go to `/job-matching`, select a role (e.g., `Full Stack Developer` or `Senior Python Developer`), click **Get Match Score**. | `POST /api/resume/match` fires with `{ jobRole, resumeSkills }`. | Recommended |
| 6 | **Resume–Job Matching** | Compare matching results across at least 2 different roles. | Role-specific matching and gap breakdown renders accurately for the selected role. | Recommended |
| 7 | **Matching Score Generation** | Inspect the circular progress indicator and Match Analysis text. | Displays `match_score` percentage (`0–100%`) and corresponding match tier description. | Recommended |
| 8 | **Missing Skills Identification** | Inspect the **Skills to Develop** section in Job Matching. | Lists `missing_skills` absent from the uploaded resume; counts align with `total_required_skills`. | Recommended |
| 9 | **Dashboard Functionality** | Visit `/dashboard` and navigate across all sidebar tools (Career Path, Future Skills, Bias Checker, Portfolio Generator, Interview Practice, AI Mentor, Profile, Theme Toggle). | All 10 routes render without console crashes; dark/light mode toggles cleanly; logout clears `localStorage` and redirects to `/login`. | Recommended |
| 10 | **Error Handling** | Submit empty forms, upload without selecting a file, test invalid login credentials, or hit `/api/resume/match` with an unknown job title. | Inline validation or user-visible error messages appear; backend returns structured `400`/`401`/`500` JSON without crashing Express. | Recommended |
