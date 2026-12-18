# AI Career Platform

An AI-powered full-stack **MERN** career development and resume intelligence platform (**MongoDB, Express.js, React, Node.js**) augmented with a **Python NLP/ML** engine. The platform enables users to upload and parse resumes, compute job-role match scores and missing skill gaps, simulate multi-stage career paths, forecast emerging skills, check resumes for non-inclusive language, generate developer portfolios, practice tailored interviews, and consult an AI career mentor.

**Live Application:** https://ai-platform-lime-phi.vercel.app/  
**GitHub Repository:** https://github.com/manicharanreddy/ai-platform

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [Features](#4-features)
5. [Technology Stack](#5-technology-stack)
6. [MERN Architecture](#6-mern-architecture)
7. [System Architecture Diagram](#7-system-architecture-diagram)
8. [Folder Structure](#8-folder-structure)
9. [Installation Instructions](#9-installation-instructions)
10. [Environment Variable Configuration](#10-environment-variable-configuration)
11. [Instructions to Run Frontend and Backend](#11-instructions-to-run-frontend-and-backend)
12. [API Documentation](#12-api-documentation)
13. [Screenshots](#13-screenshots)
14. [Demo Video](#14-demo-video)
15. [Testing Documentation](#15-testing-documentation)
16. [Known Limitations](#16-known-limitations)
17. [Code0 AI Development Experience](#17-code0-ai-development-experience)
18. [Future Improvements](#18-future-improvements)
19. [Documentation & License](#19-documentation--license)

---

## 1. Project Overview

The **AI Career Platform** is a full-stack web application designed to support end-to-end job readiness. Users authenticate via email/password (JWT) or Google OAuth 2.0, upload a resume (`.pdf`, `.docx`, `.doc`), and explore eight integrated career tools powered by an Express REST API and a Python NLP/ML engine (`spaCy`, `NLTK`, `scikit-learn`).

---

## 2. Problem Statement

Job seekers and early-career developers often struggle with:
- Receiving little or no structured feedback on how well their resume matches a target role.
- Lacking clarity on missing skills required to bridge gaps for desired positions.
- Unstructured career planning without visibility into multi-year skill trends.
- Unintentional gendered, age-based, or non-inclusive wording in resumes.

---

## 3. Objectives

- Build an integrated **MERN stack** platform with secure user authentication (JWT + Google OAuth 2.0) persisted in MongoDB.
- Automate resume text extraction and NLP parsing to identify contact information, skills, experience, education, and projects.
- Provide quantitative job-role matching scores, missing skill gap identification, and salary benchmarks.
- Offer career progression simulation, future skill forecasting, inclusivity checking, portfolio generation, interview practice, and AI mentor chat in a single dashboard.

---

## 4. Features

1. **Authentication & User Profile Management**
   - Email/password registration and login (`bcryptjs` password hashing + 30-day JWT tokens).
   - Google OAuth 2.0 login/signup (`passport-google-oauth20`) with automatic account linking by email.
   - Protected dashboard routes, profile view/edit (persisted client-side), and light/dark theme toggle.
2. **Resume Upload & NLP Parsing**
   - Drag-and-drop upload for PDF, DOC, and DOCX resumes (`multer`, `PyPDF2`, `python-docx`).
   - Extracts contact info (name, email, phone), skills, work experience, education, and projects via Python (`spaCy` `en_core_web_sm`, `NLTK`, regex).
3. **Job Role Matching & Missing Skills Identification**
   - Compares extracted resume skills against target role requirements via the Python engine (`POST /api/resume/match`).
   - Displays a percentage match score, matching skills, missing skills to develop, and location-adjusted salary ranges.
4. **AI Career Path Simulator**
   - Combines Python TF-IDF/cosine-similarity job recommendations (`POST /api/resume/simulate-career`) with a 3-stage career progression roadmap (*Junior* → *Target Role* → *Senior*).
5. **Future Skill Predictor (2–5 Year Forecast)**
   - Forecasts high-growth emerging skills using skill-progression mappings, TF-IDF similarity, and market trend data (`POST /api/trending/predict-skills`).
6. **Bias & Inclusivity Checker**
   - Scans resume text for gendered, age-based, and cultural bias patterns, counts masculine/feminine pronouns, recommends neutral alternatives, and provides a downloadable corrected resume (`POST /api/career/check-bias`).
7. **AI Portfolio Generator**
   - Assembles parsed resume details and project entries (or skill-matched project templates) into a portfolio preview with a demo portfolio URL (`POST /api/career/generate-portfolio`).
8. **Interview Practice**
   - Generates tailored Technical and Behavioral interview questions with difficulty tags from resume data (`POST /api/career/predict-interview-questions`), alongside an interactive practice timer and score tracker.
9. **AI Mentor Chat**
   - Classifies user intent (`learning`, `projects`, `career_advice`, `resources`, `general`) with spaCy and responds using the uploaded resume context (`POST /api/career/ai-mentor`).

---

## 5. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18 (`react@^18.2.0`), React Router DOM (`v7.9.4`), Axios (`^1.6.0`), CSS3 (custom responsive styles + dark/light mode) |
| **Backend** | Node.js, Express.js (`^4.18.2`), Mongoose (`^8.19.2`), Passport.js (`passport-google-oauth20`), `express-session`, `jsonwebtoken`, `bcryptjs` / `bcrypt`, `multer`, `cors`, `dotenv` |
| **Database** | MongoDB (MongoDB Atlas via Mongoose ODM) |
| **AI / NLP / ML (Python)** | Python 3, `spaCy` (`en_core_web_sm`), `NLTK` (`punkt`, `stopwords`, `wordnet`, `omw-1.4`), `scikit-learn` (`TfidfVectorizer`, `cosine_similarity`, `KMeans`, `PCA`), `PyPDF2`, `python-docx`, `pandas`, `numpy`, `transformers`, `beautifulsoup4`, `requests` |
| **Hosting & Deployment** | Vercel (Frontend SPA), Render / Docker (Backend Node + Python runtime) |

---

## 6. MERN Architecture

The project follows a decoupled **MERN** architecture with a Python NLP/ML bridge:
- **React (`frontend/`)** renders the landing page, auth screens, and dashboard tools, managing user session state (`token`, `user`, `resumeData`) in React state and `localStorage`.
- **Node.js + Express (`backend/`)** serves the REST API, handles JWT and Google OAuth authentication, validates/stores uploaded files via `multer`, executes rule-based endpoints (bias check, portfolio generation), and spawns Python child processes (`backend/utils/python_bridge.js`).
- **MongoDB (`backend/models/User.js`)** stores registered user accounts (both email/password and Google OAuth accounts).
- **Python AI Engine (`backend/utils/ai_career_engine.py`)** handles NLP resume parsing, TF-IDF cosine-similarity job matching, future skill forecasting, interview question prediction, and AI mentor responses.

For a deeper architectural breakdown, see [docs/PROJECT_ARCHITECTURE.md](docs/PROJECT_ARCHITECTURE.md).

---

## 7. System Architecture Diagram

```mermaid
flowchart LR
    Browser["User Browser\n(React 18 SPA — Vercel)"] -->|"REST JSON / Multipart / OAuth"| Express["Node.js + Express API\n(server.js — Render)"]
    Express -->|"Mongoose ODM"| MongoDB[("MongoDB Atlas\nUsers Collection")]
    Express -->|"passport-google-oauth20"| Google["Google OAuth 2.0"]
    Express -->|"child_process.spawn"| Bridge["Python Bridge\n(python_bridge.js)"]
    Bridge -->|"CLI args & JSON stdout"| Python["Python AI Engine\n(ai_career_engine.py)"]
    Python -->|"Job & Trend Cache"| Data["Real-Time Data Fetcher\n(real_time_data.py)"]
```

---

## 8. Folder Structure

```text
ai-platform/
├── backend/
│   ├── controllers/
│   │   ├── authController.js       # Register, login, profile, Google OAuth callbacks
│   │   ├── careerController.js     # Predict skills, bias check, portfolio, interview questions, AI mentor
│   │   └── resumeController.js     # Resume upload, job matching, career path simulation
│   ├── middleware/
│   │   └── authMiddleware.js       # JWT Bearer token verification (protect)
│   ├── models/
│   │   └── User.js                 # Mongoose User schema (email/password + sparse googleId)
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth/register, /login, /profile
│   │   ├── googleAuthRoutes.js     # /api/auth/google, /google/callback, /callback
│   │   ├── resumeRoutes.js         # /api/resume/upload, /match, /simulate-career
│   │   ├── careerRoutes.js         # /api/career/*
│   │   └── trendingRoutes.js       # /api/trending/predict-skills
│   ├── utils/
│   │   ├── ai_career_engine.py     # Main Python NLP/ML CLI engine
│   │   ├── python_bridge.js        # Node.js child_process.spawn wrappers
│   │   ├── real_time_data.py       # Simulated job/trend/salary data + pickle cache
│   │   ├── real_resume_parser.py   # Legacy/standalone parser script
│   │   ├── job_matcher.py          # Legacy/standalone job matcher script
│   │   ├── resumeParser.js         # Legacy/mock JS parser utility
│   │   └── setup_nltk.py
│   ├── Dockerfile                  # Node 18 + Python 3.9 + NLP/ML dependencies
│   ├── package.json
│   ├── python_requirements.txt     # Python dependencies (PyPDF2, python-docx, nltk, spacy, scikit-learn, etc.)
│   ├── requirements.txt            # Render compatibility pointer to python_requirements.txt
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/             # AIMentorChat, AuthCallbackHandler, BiasChecker, CareerPathSimulator,
│   │   │                           # FutureSkillPredictor, InterviewPractice, JobMatching,
│   │   │                           # PortfolioGenerator, ResumeUpload, Sidebar, ThemeToggle
│   │   ├── config/apiConfig.js     # REACT_APP_API_BASE_URL configuration
│   │   ├── pages/                  # HomePage, Login, Register, Dashboard, Profile
│   │   ├── services/api.js         # Axios API client functions
│   │   ├── styles/                 # App.css, backgrounds.css, globals.css
│   │   ├── utils/authUtils.js      # OAuth URL parameter & localStorage helpers
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── vercel.json                 # Vercel static build + SPA rewrites
├── docs/
│   ├── code0/                      # Code0 (CodeZero) VS Code extension proof screenshots
│   ├── screenshots/                # Application UI screenshots
│   ├── CODE0_USAGE.md
│   ├── FRIGGA_SUBMISSION_CHECKLIST.md
│   ├── PROJECT_ARCHITECTURE.md
│   └── TESTING_REPORT.md
├── LICENSE
├── README.md
├── RENDER_SETUP.md
├── SETUP_GOOGLE_OAUTH.md
├── render.yaml
├── setup.bat
└── setup.sh
```

---

## 9. Installation Instructions

### Prerequisites
- **Node.js** (v18+ recommended) and **npm**
- **Python** (3.9+ recommended) and **pip**
- **MongoDB** (local instance or MongoDB Atlas cluster)
- *(Optional)* **Google OAuth 2.0** credentials (see [SETUP_GOOGLE_OAUTH.md](SETUP_GOOGLE_OAUTH.md))

### Clone & Install Dependencies

```bash
git clone https://github.com/manicharanreddy/ai-platform.git
cd ai-platform
```

#### Backend (Node.js + Python NLP/ML)
```bash
cd backend
npm install
```

Create a Python virtual environment and install packages from `python_requirements.txt` *(note: `requirements.txt` is a stub file; install from `python_requirements.txt`)*:

**Windows (PowerShell / CMD):**
```bat
python -m venv ai_career_env
ai_career_env\Scripts\activate
pip install -r python_requirements.txt
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('omw-1.4')"
python -m spacy download en_core_web_sm
```

**macOS / Linux:**
```bash
python3 -m venv ai_career_env
source ai_career_env/bin/activate
pip install -r python_requirements.txt
python3 -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('omw-1.4')"
python3 -m spacy download en_core_web_sm
```

> **Note:** On Windows local development, `backend/utils/python_bridge.js` (`getPythonPath()`) points to a system Python 3.13 path; ensure your local Python interpreter matches or has the `python_requirements.txt` packages installed.

#### Frontend (React)
```bash
cd ../frontend
npm install
```

---

## 10. Environment Variable Configuration

Create `backend/.env` and `frontend/.env` locally (both are excluded from Git via `.gitignore`). Never commit real credentials.

### `backend/.env`
```env
PORT=5000
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
SESSION_SECRET=<your-session-secret>
BACKEND_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000
CLIENT_URL=http://localhost:3000
GOOGLE_CLIENT_ID=<your-google-oauth-client-id>
GOOGLE_CLIENT_SECRET=<your-google-oauth-client-secret>
GEMINI_API_KEY=<your-gemini-api-key>
```

### `frontend/.env`
```env
REACT_APP_API_BASE_URL=http://localhost:5000/api
```

---

## 11. Instructions to Run Frontend and Backend

1. **Start Backend Server** (from `backend/`):
   ```bash
   npm start
   # or with nodemon:
   npm run dev
   ```
   Runs at `http://localhost:5000` (`GET /health` returns server status).

2. **Start Frontend Development Server** (in a second terminal, from `frontend/`):
   ```bash
   npm start
   ```
   Opens at `http://localhost:3000`.

---

## 12. API Documentation

Base URL: `http://localhost:5000/api` (or deployed backend `/api`)

| Method | Endpoint | Auth | Request Payload | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | — | API root banner (`{ message }`) |
| `GET` | `/health` | Public | — | Health check (`{ status, timestamp, uptime }`) |
| `POST` | `/api/auth/register` | Public | `{ name, email, password }` | Register user & return JWT |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | Authenticate user & return JWT |
| `GET` | `/api/auth/profile` | Bearer JWT | — | Fetch authenticated user profile |
| `GET` | `/api/auth/google` | Public | — | Initiate Google OAuth 2.0 flow |
| `GET` | `/api/auth/google/callback` | OAuth | — | Handle Google OAuth callback & redirect with JWT |
| `POST` | `/api/resume/upload` | Public* | `multipart/form-data` (`resume` file) | Upload & parse resume via Python NLP engine |
| `POST` | `/api/resume/match` | Public* | `{ jobRole, resumeSkills }` | Calculate match score, matching/missing skills, salary |
| `POST` | `/api/resume/simulate-career` | Public* | `{ skills, desiredRole }` | Simulate career path & fetch Python job recommendations |
| `POST` | `/api/trending/predict-skills` | Public* | `{ skills }` | Predict future in-demand skills (ML + trend fallback) |
| `POST` | `/api/career/predict-skills` | Public* | `{ skills }` | Predict future in-demand skills |
| `POST` | `/api/career/check-bias` | Public* | `{ resumeText }` | Detect bias terms/pronouns & return corrected text |
| `POST` | `/api/career/generate-portfolio` | Public* | `{ name, email, phone, skills, experience, education, projects }` | Generate structured portfolio preview & demo URL |
| `POST` | `/api/career/predict-interview-questions` | Public* | `{ skills, experience, education, projects, contact_info }` | Generate tailored interview questions via Python |
| `POST` | `/api/career/ai-mentor` | Public* | `{ query, resumeData }` | Get AI mentor guidance via Python spaCy intent engine |

*\*Note: Routes marked `Public*` are currently guarded on the frontend router; adding `protect` JWT middleware on the backend is noted as a recommended hardening improvement.*

---

## 13. Screenshots

| Dashboard Overview | Resume Upload & NLP Parsing |
| :---: | :---: |
| ![Dashboard Overview](docs/screenshots/dashboard.png) | ![Resume Parsing](docs/screenshots/resume-parsing.png) |

| Job Role Matching | AI Career Path Simulator |
| :---: | :---: |
| ![Job Matching](docs/screenshots/job-matching.png) | ![Career Path Simulator](docs/screenshots/career-path.png) |

| Future Skill Predictor | Bias & Inclusivity Checker |
| :---: | :---: |
| ![Future Skill Predictor](docs/screenshots/future-skills.png) | ![Bias Checker](docs/screenshots/bias-checker.png) |

| AI Portfolio Generator | AI Interview Practice |
| :---: | :---: |
| ![Portfolio Generator](docs/screenshots/portfolio-generator.png) | ![Interview Practice](docs/screenshots/interview-practice.png) |

---

## 14. Demo Video

- **Demo Video Link:** `[Add Hosted Demo Video Link Here (YouTube / Google Drive / Loom)]`
- *(A local application screen recording exists outside Git and should be uploaded and linked above prior to final submission.)*

---

## 15. Testing Documentation

- No automated unit/integration test suite (`Jest` / `Pytest`) is currently configured; `backend/` contains manual API/DB test scripts (`test-upload.js`, `test-bias-check.js`, `test-ai-mentor.js`, `test_login.js`, etc.).
- Safe read-only checks executed during assessment preparation verified:
  - **Live Frontend (`https://ai-platform-lime-phi.vercel.app/`):** HTTP `200`
  - **Live Backend Health (`https://ai-platform-2.onrender.com/health`):** HTTP `200` (`{"status":"OK",...}`)
  - **Python AI Engine CLI (`ai_career_engine.py`):** Passed `parse`, `match`, `recommend`, `predict_future`, `predict_questions`, and `ai_mentor` operations on sample data.

See [docs/TESTING_REPORT.md](docs/TESTING_REPORT.md) for observed CLI outputs and the 10-area manual/E2E testing checklist.

---

## 16. Known Limitations

- **Client-Local Resume & Profile State:** MongoDB persists `User` records, whereas `resumeData` and `Profile.js` edits are stored in browser `localStorage` rather than MongoDB.
- **Simulated Market & Feedback Layers:** `backend/utils/real_time_data.py` uses simulated job postings, trending skills, and salary benchmarks cached in `job_data_cache.pkl`. `InterviewPractice.js` evaluates submitted answers with simulated client-side feedback, and `PortfolioGenerator.js` generates a demo URL rather than hosting a live sub-site.
- **Backend Route Auth & Upload Hardening:** `protect` middleware is currently applied only to `GET /api/auth/profile`, and `multer` lacks server-side `fileSize`/`fileFilter` restrictions and post-parse cleanup.
- **`.doc` Parsing Fallback:** `application/msword` (`doc`) files fall through to plain UTF-8 file reading in `ai_career_engine.py`; `.pdf` and `.docx` are fully supported.
- **Security Hygiene Note:** Hardcoded placeholder-needing credentials exist in `deploy.bat`, `deploy.sh`, `backend/test-gemini.js`, `backend/list-gemini-models.js`, and earlier Git history commits; rotate any exposed keys before production submission.

---

## 17. Code0 AI Development Experience

As part of the **Frigga Cloud Software Developer Intern** technical assessment, I used the **Code0 (CodeZero) VS Code extension** to understand, review, and evaluate my existing AI Career Platform across five structured activities:

1. **Project Architecture Understanding:** Analyzed frontend, backend, MongoDB integration, and the Node.js–Python bridge (`resumeController.js` → `python_bridge.js` → `ai_career_engine.py`), verifying findings directly against the source files.
2. **React Component Review:** Reviewed component structure, state management, and API integration (e.g., `ResumeUpload.js`), identifying improvements in explicit loading/error states, inline validation, and resume shape normalization.
3. **Backend API Review:** Examined Express routes, controllers, input validation, and error handling across `/api/auth`, `/api/resume`, `/api/career`, and `/api/trending`.
4. **MongoDB Integration Review:** Evaluated Mongoose schema design (`backend/models/User.js`), password hashing, `sparse` `googleId` indexing, and OAuth user linking.
5. **Debugging and Testing:** Analyzed edge cases and test scenarios with Code0, then independently executed safe Python NLP/ML CLI tests and live health checks.

Detailed activity write-ups and proof screenshots (`docs/code0/1.png`, `docs/code0/2.png`) are documented in [docs/CODE0_USAGE.md](docs/CODE0_USAGE.md).

---

## 18. Future Improvements

- Persist parsed resumes, match history, and profile edits in MongoDB linked by `userId`.
- Enforce `protect` JWT middleware on `/api/resume/*`, `/api/career/*`, and `/api/trending/*`, and attach Bearer tokens in `frontend/src/services/api.js`.
- Add server-side `multer` file-type/size validation, filename sanitization, and temporary file cleanup after parsing.
- Replace simulated job/trend data in `real_time_data.py` with live job board APIs and integrate LLM-backed answer evaluation in `InterviewPractice.js`.
- Add automated `Jest` / `React Testing Library` and `Supertest` / `Pytest` suites with CI checks.

---

## 19. Documentation & License

- [Project Architecture & Audit](docs/PROJECT_ARCHITECTURE.md)
- [Testing Report & Checklist](docs/TESTING_REPORT.md)
- [Code0 Usage & Proofs](docs/CODE0_USAGE.md)
- [Frigga Submission Checklist](docs/FRIGGA_SUBMISSION_CHECKLIST.md)
- **License:** MIT License — see [LICENSE](LICENSE).
