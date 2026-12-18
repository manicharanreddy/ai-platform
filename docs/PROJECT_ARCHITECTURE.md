# Project Architecture — AI Career Platform

This document provides a technical architecture overview and code audit of the **AI Career Platform** repository (`manicharanreddy/ai-platform`), verified directly against the current source code.

---

## 1. MERN Stack Verification

The application implements the full **MERN** stack augmented by a Python NLP/ML processing layer:

| Layer | Implementation in Repository | Evidence |
| :--- | :--- | :--- |
| **MongoDB** | Mongoose v8.19.2 connected to `MONGODB_URI` (MongoDB Atlas) | `backend/server.js`, `backend/models/User.js` |
| **Express.js** | Express v4.18.2 REST API server with modular routes, controllers, CORS, and session/OAuth middleware | `backend/server.js`, `backend/routes/*.js`, `backend/controllers/*.js` |
| **React** | React 18.2.0 SPA with React Router DOM v7, Axios, custom CSS, and dark/light theme toggle | `frontend/src/App.js`, `frontend/src/pages/*.js`, `frontend/src/components/*.js` |
| **Node.js** | Backend HTTP runtime and child-process bridge spawning Python NLP/ML scripts | `backend/package.json`, `backend/utils/python_bridge.js` |
| **Python NLP/ML** | CLI engine (`AICareerEngine`) using `PyPDF2`, `python-docx`, `spaCy`, `NLTK`, and `scikit-learn` | `backend/utils/ai_career_engine.py`, `backend/utils/real_time_data.py` |

---

## 2. System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Frontend — React 18 SPA (Vercel)"]
        Pages["Pages: HomePage, Login, Register, Dashboard, Profile"]
        Components["Components: ResumeUpload, JobMatching, CareerPathSimulator,\nFutureSkillPredictor, BiasChecker, PortfolioGenerator,\nInterviewPractice, AIMentorChat, AuthCallbackHandler"]
        Storage["Browser localStorage: token, user, resumeData, theme"]
        ApiClient["Axios Client (src/services/api.js) + apiConfig.js"]
        Pages --> Components
        Components --> Storage
        Components --> ApiClient
    end

    subgraph Server["Backend — Node.js + Express (Render / Docker)"]
        ExpressApp["server.js (CORS, express.json, express-session, Passport)"]
        AuthRoutes["/api/auth (authRoutes.js, googleAuthRoutes.js)"]
        ResumeRoutes["/api/resume (resumeRoutes.js + Multer)"]
        CareerRoutes["/api/career & /api/trending"]
        AuthCtrl["authController.js + authMiddleware.js (JWT)"]
        ResumeCtrl["resumeController.js"]
        CareerCtrl["careerController.js"]
        Bridge["utils/python_bridge.js (child_process.spawn)"]

        ExpressApp --> AuthRoutes --> AuthCtrl
        ExpressApp --> ResumeRoutes --> ResumeCtrl --> Bridge
        ExpressApp --> CareerRoutes --> CareerCtrl --> Bridge
    end

    subgraph DataAndAI["Database, Identity & Python Engine"]
        Mongo[("MongoDB Atlas\nUser Collection")]
        GoogleOAuth["Google OAuth 2.0"]
        PyEngine["utils/ai_career_engine.py\n(spaCy, NLTK, TF-IDF, Cosine Similarity)"]
        MarketData["utils/real_time_data.py\n(Simulated Jobs, Trends, Salary + Pickle Cache)"]
    end

    ApiClient -->|"REST / JSON / Multipart"| ExpressApp
    AuthCtrl -->|"Mongoose ODM"| Mongo
    AuthCtrl <-->|"passport-google-oauth20"| GoogleOAuth
    Bridge -->|"CLI args & JSON stdout"| PyEngine
    PyEngine --> MarketData
```

---

## 3. Authentication & OAuth 2.0 Flow

```mermaid
sequenceDiagram
    participant U as User Browser (React)
    participant E as Express API (/api/auth)
    participant G as Google OAuth 2.0
    participant M as MongoDB (User Model)

    alt Email / Password Login or Register
        U->>E: POST /api/auth/register or /login
        E->>M: User.create() / User.findOne() + bcryptjs comparePassword()
        M-->>E: User document
        E-->>U: JSON { _id, name, email, token (JWT 30d) }
        U->>U: Store token & user in localStorage
    else Google OAuth 2.0
        U->>E: GET /api/auth/google
        E->>G: Redirect via passport-google-oauth20
        G-->>E: Callback /api/auth/google/callback
        E->>M: Find by googleId or link/create by email
        E-->>U: Redirect to CLIENT_URL/auth/callback?token=...&name=...&email=...
        U->>U: AuthCallbackHandler saves token & user in localStorage, navigates to /dashboard
    end
```

---

## 4. Frontend Architecture (`frontend/src/`)

- **Routing (`App.js`):**
  - Public routes: `/`, `/login`, `/register`, `/auth/callback`.
  - Guarded routes (checked client-side via `isAuthenticated()` inspecting `localStorage.getItem('token')` and `localStorage.getItem('user')`): `/dashboard`, `/profile`, `/resume-upload`, `/job-matching`, `/career-path`, `/future-skills`, `/bias-checker`, `/portfolio-generator`, `/interview-practice`, `/ai-mentor`.
- **State Sharing:**
  - `App.js` maintains `user`, `resumeData`, and `resumeSkills` in React state and syncs `resumeData` to `localStorage`.
  - `Sidebar.js` provides navigation across all 10 routes and handles logout (`localStorage` cleanup).
  - `ThemeToggle.js` toggles `dark-mode` on `document.body` and persists preference in `localStorage`.
- **API Layer (`src/config/apiConfig.js` & `src/services/api.js`):**
  - Base URL defaults to `process.env.REACT_APP_API_BASE_URL || 'http://localhost:5000/api'`.
  - `Login.js` and `Register.js` call `fetch(`${config.baseURL}/auth/...`)`, while feature components use the Axios instance in `src/services/api.js` (except `BiasChecker.js`, which uses `fetch` for PDF/DOCX pre-parsing via `/resume/upload`).

---

## 5. Backend Architecture (`backend/`)

### Express Server (`server.js`)
- Connects to MongoDB Atlas via `mongoose.connect(process.env.MONGODB_URI)`.
- Configures `express-session`, `passport`, and `passport-google-oauth20` (`GoogleStrategy`).
- Configures permissive CORS (`origin: '*'`, `credentials: true`), JSON/URL-encoded body parsing, and static serving of `/uploads`.
- Ensures `backend/uploads/` exists on startup and exposes `/health` (`{ status, timestamp, uptime }`).

### Database Layer (`models/User.js`)
- Schema fields:
  - `name`: `String`, required, trimmed
  - `email`: `String`, required, unique, trimmed, lowercase
  - `password`: `String`, optional (`required: false` for OAuth users), `minlength: 6`
  - `googleId`: `String`, `unique: true`, `sparse: true`
  - `isGoogleUser`: `Boolean`, default `false`
  - `timestamps: true` (`createdAt`, `updatedAt`)
- Pre-save hook hashes modified passwords with `bcryptjs` (`genSalt(10)`); instance method `comparePassword()` verifies login passwords.

### Python Bridge & AI/NLP Engine (`utils/python_bridge.js` & `utils/ai_career_engine.py`)
- `python_bridge.js` resolves the Python executable via `getPythonPath()` (`python3` / `/usr/bin/python3` in production/Render; Python 3.13 path on local Windows) and spawns `ai_career_engine.py` for 7 CLI operations:
  1. `parse <filePath> <fileType>` — PDF (`PyPDF2`), DOCX (`python-docx`), or text extraction + regex contact info + spaCy/NLTK skill/experience/education/project extraction.
  2. `match <resumeSkillsJson> <jobTitle>` — Skill overlap percentage + missing skills + location-adjusted salary range.
  3. `recommend <resumeSkillsJson>` — TF-IDF vectorization + cosine similarity ranking across job listings.
  4. `trending` — Returns market trending skill growth records.
  5. `predict_future <skillsJson>` — Skill-progression mapping + TF-IDF similarity analysis with trending skill data.
  6. `predict_questions <resumeDataJson>` — Generates skill-relevant Technical and Behavioral interview questions with difficulty and relevance scores.
  7. `ai_mentor <query> <resumeDataJson>` — spaCy-assisted intent classification (`learning`, `projects`, `career_advice`, `resources`, `general`) tailored to resume skills and experience.

### Implementation Boundaries (Active vs. Simulated / Rule-Based)
- **Active Python NLP/ML:** Resume parsing (`/api/resume/upload`), job role matching (`/api/resume/match`), job recommendations inside career path simulation (`/api/resume/simulate-career`), future skill prediction (`/api/trending/predict-skills`, `/api/career/predict-skills`), interview question generation (`/api/career/predict-interview-questions`), and AI mentor chat (`/api/career/ai-mentor`).
- **Node.js Rule/Template Logic:** Bias checking (`POST /api/career/check-bias` uses regex bias pattern matching and pronoun counting) and portfolio generation (`POST /api/career/generate-portfolio` parses project lines or selects templates and produces a demo portfolio URL).
- **Simulated / Client-Local Behavior:**
  - `RealTimeDataFetcher` (`backend/utils/real_time_data.py`) supplies simulated job listings, trending skills, and salary benchmarks cached in `job_data_cache.pkl`.
  - `ResumeUpload.js` renders 3 quick client-side role recommendations immediately after upload; `JobMatching.js` queries the Python backend for actual role match scoring.
  - `InterviewPractice.js` evaluates user answers client-side with simulated feedback messages.
  - `Profile.js` updates profile fields in browser `localStorage` only.

---

## 6. Environment Variables Inventory

### Backend (`backend/.env`)
- `PORT` — API port (default `5000`)
- `MONGODB_URI` — MongoDB / Atlas connection string
- `JWT_SECRET` — Secret key for signing 30-day JWTs
- `SESSION_SECRET` — Express session secret
- `BACKEND_URL` — Public backend base URL (used for Google OAuth callback)
- `FRONTEND_URL` — Local development frontend URL
- `CLIENT_URL` — Production frontend URL for OAuth redirects
- `GOOGLE_CLIENT_ID` — Google OAuth 2.0 client ID
- `GOOGLE_CLIENT_SECRET` — Google OAuth 2.0 client secret
- `GEMINI_API_KEY` — Gemini API key (used by standalone test scripts `test-gemini.js` / `list-gemini-models.js`)

### Frontend (`frontend/.env`)
- `REACT_APP_API_BASE_URL` — Backend API base URL (e.g., `http://localhost:5000/api` or deployed Render `/api` URL)

---

## 7. Security & Code Quality Observations

- **Security:**
  - Hardcoded MongoDB URI and Gemini API keys exist in `deploy.bat`, `deploy.sh`, `backend/test-gemini.js`, `backend/list-gemini-models.js`, and earlier Git commits (`33790d27`, `d29f6472`, `45aa0fb4`, `51849661`). Rotate exposed credentials and avoid hardcoding fallbacks.
  - `protect` JWT middleware is currently applied only to `GET /api/auth/profile`; `/api/resume/*`, `/api/career/*`, and `/api/trending/*` are unauthenticated.
  - `multer` upload middleware does not enforce server-side `fileSize` limits or `fileFilter` MIME checks, and uploaded files remain in `backend/uploads/`.
- **Code Quality:**
  - Legacy/prototype scripts (`resumeParser.js`, `real_resume_parser.py`, `job_matcher.py`) coexist with `ai_career_engine.py`.
  - `python_bridge.js` repeats `spawn` boilerplate across 7 functions; only the first 3 enforce a timeout.
  - `setup.bat` and `setup.sh` reference `requirements.txt` (a stub file) instead of `python_requirements.txt` and do not run `python -m spacy download en_core_web_sm`.
