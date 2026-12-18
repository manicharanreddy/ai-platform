# AI Career Platform

An AI-powered full-stack career development and resume intelligence platform built with **React**, **Node.js/Express**, **MongoDB**, and a **Python NLP/ML engine**. The platform helps job seekers parse and evaluate their resumes, calculate job-role match scores, simulate career progression paths, forecast emerging skills, detect non-inclusive language, generate developer portfolios, practice tailored interviews, and chat with a context-aware AI career mentor.

---

## Features and Functionality

1. **Authentication & User Profile Management**
   - Email/password registration and login using `bcryptjs` password hashing and JSON Web Tokens (`jsonwebtoken`).
   - **Google OAuth 2.0** sign-in (`passport-google-oauth20`) with automatic account linking for matching email addresses.
   - Protected dashboard routes, profile management, and light/dark theme switching.

2. **Resume Upload & NLP Parsing**
   - Drag-and-drop upload for **PDF**, **DOC**, **DOCX**, and text resumes (`multer`, `PyPDF2`, `python-docx`).
   - Automated extraction of contact details (name, email, phone), technical/soft skills, work experience, education, and project sections using **spaCy** (`en_core_web_sm`), **NLTK**, and regex pipelines.

3. **Job Role Matching & Recommendations**
   - Calculates a percentage match score against target job roles by comparing extracted resume skills with role requirements.
   - Highlights matching vs. missing skills and provides location-adjusted salary estimates.
   - Ranks recommended roles using **TF-IDF vectorization** and **cosine similarity** (`scikit-learn`).

4. **AI Career Path Simulator**
   - Generates a multi-step career progression roadmap (e.g., *Junior* → *Target Role* → *Senior*) with estimated timeframes, required skills, and recommended skills to acquire.

5. **Future Skill Predictor (2–5 Year Forecast)**
   - Predicts high-demand upcoming skills based on a candidate's current skill set using skill-progression mappings, TF-IDF similarity analysis, and industry growth trend data.

6. **Bias & Inclusivity Checker**
   - Scans resume content for gendered, age-based, and cultural bias terms along with masculine/feminine pronoun usage counts.
   - Suggests neutral alternatives and generates a downloadable corrected version of the resume.

7. **AI Portfolio Generator**
   - Parses project entries, contact info, and skills from the uploaded resume (or falls back to skill-matched project templates) to assemble a structured portfolio preview and shareable demo URL.

8. **Interview Practice**
   - Predicts tailored **Technical** and **Behavioral** interview questions (tagged by difficulty) from the user's resume data, complete with an interactive practice timer, answer box, and score tracking.

9. **AI Mentor Chat**
   - Conversational career assistant that analyzes user intent (learning guidance, project ideas, career advice, learning resources) using spaCy and generates tailored responses grounded in the user's uploaded resume.

---

## Technologies Used

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router DOM v7, Axios, CSS3 (custom responsive UI + dark/light theme) |
| **Backend API** | Node.js, Express.js, Mongoose (MongoDB), Passport.js (`passport-google-oauth20`), `express-session`, `jsonwebtoken`, `bcryptjs` / `bcrypt`, `multer`, `cors`, `dotenv` |
| **AI / ML / NLP (Python)** | Python 3, `spaCy` (`en_core_web_sm`), `NLTK` (tokenization, stopwords, WordNet lemmatization), `scikit-learn` (`TfidfVectorizer`, `cosine_similarity`, `KMeans`, `PCA`), `PyPDF2`, `python-docx`, `pandas`, `numpy`, `transformers`, `beautifulsoup4`, `requests` |
| **Deployment** | Docker (`backend/Dockerfile`), Render (`render.yaml`), Vercel (`frontend/vercel.json`) |

---

## Application Architecture

The platform uses a **three-tier decoupled architecture** where the React frontend communicates with the Express REST API, and Express delegates compute-heavy NLP/ML operations to the Python AI engine through a Node.js `child_process.spawn` bridge.

```mermaid
flowchart LR
    User["User Browser (React 18 SPA)"] -->|REST / JSON & OAuth| API["Node.js + Express Server (server.js)"]
    API -->|Mongoose ODM| DB[("MongoDB Atlas")]
    API -->|Google OAuth 2.0| Google["Google Identity"]
    API -->|child_process.spawn| Bridge["Python Bridge (python_bridge.js)"]
    Bridge -->|CLI Operations & JSON stdout| Engine["Python AI Engine (ai_career_engine.py)"]
    Engine -->|spaCy / NLTK / scikit-learn| Data["Real-Time Data & Cache (real_time_data.py)"]
```

### Project Structure

```text
ai-platform/
├── backend/
│   ├── controllers/         # authController.js, careerController.js, resumeController.js
│   ├── middleware/          # authMiddleware.js (JWT verification)
│   ├── models/              # User.js (email/password + sparse googleId schema)
│   ├── routes/              # authRoutes.js, googleAuthRoutes.js, resumeRoutes.js, careerRoutes.js, trendingRoutes.js
│   ├── utils/
│   │   ├── ai_career_engine.py   # Core Python NLP/ML engine (CLI interface)
│   │   ├── python_bridge.js      # Node.js child_process.spawn wrappers
│   │   ├── real_time_data.py     # Job market, salary, and trending skill data + caching
│   │   ├── real_resume_parser.py
│   │   ├── job_matcher.py
│   │   └── setup_nltk.py
│   ├── Dockerfile
│   ├── package.json
│   ├── python_requirements.txt
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/      # ResumeUpload, JobMatching, CareerPathSimulator, FutureSkillPredictor,
│   │   │                    # BiasChecker, PortfolioGenerator, InterviewPractice, AIMentorChat, Sidebar, ThemeToggle
│   │   ├── config/          # apiConfig.js
│   │   ├── pages/           # HomePage, Login, Register, Dashboard, Profile
│   │   ├── services/        # api.js (Axios client)
│   │   └── App.js
│   ├── package.json
│   └── vercel.json
├── docs/
│   └── screenshots/         # Application demo screenshots
├── render.yaml
├── setup.bat / setup.sh
└── README.md
```

### Core API Endpoints

- **Auth**: `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/profile`, `GET /api/auth/google`, `GET /api/auth/google/callback`
- **Resume & Matching**: `POST /api/resume/upload`, `POST /api/resume/match`, `POST /api/resume/simulate-career`
- **Career Tools**: `POST /api/trending/predict-skills`, `POST /api/career/predict-skills`, `POST /api/career/check-bias`, `POST /api/career/generate-portfolio`, `POST /api/career/predict-interview-questions`, `POST /api/career/ai-mentor`
- **Health**: `GET /health`

---

## Setup and Installation Instructions

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **Python** (3.9+ recommended) and **pip**
- **MongoDB** (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas) URI)
- *(Optional)* **Google OAuth 2.0** Client ID and Secret (see [SETUP_GOOGLE_OAUTH.md](SETUP_GOOGLE_OAUTH.md))

### 1. Clone the Repository

```bash
git clone https://github.com/manicharanreddy/ai-platform.git
cd ai-platform
```

### 2. Backend Setup (Node.js + Python NLP/ML)

```bash
cd backend
npm install
```

Create and activate a Python virtual environment, then install Python dependencies and NLP models:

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

> **Note:** `backend/utils/python_bridge.js` locates the Python executable via `getPythonPath()`. Ensure your active Python environment matches the configured path for local development.

Create a `backend/.env` file with your credentials:

```env
PORT=5000
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
SESSION_SECRET=<your-session-secret>
BACKEND_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000
CLIENT_URL=http://localhost:3000
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>
GEMINI_API_KEY=<your-gemini-api-key>
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

Create a `frontend/.env` file:

```env
REACT_APP_API_BASE_URL=http://localhost:5000/api
```

---

## Instructions to Run the Application

1. **Start the Backend Server** (from `backend/`):
   ```bash
   npm start
   # or for auto-reload during development:
   npm run dev
   ```
   The API server starts on `http://localhost:5000` (health check at `http://localhost:5000/health`).

2. **Start the Frontend Development Server** (in a second terminal, from `frontend/`):
   ```bash
   npm start
   ```
   The React application opens at `http://localhost:3000`.

### Cloud Deployment

- **Backend (Render + Docker)**: Configured via [`backend/Dockerfile`](backend/Dockerfile) and [`render.yaml`](render.yaml) — see [RENDER_SETUP.md](RENDER_SETUP.md).
- **Frontend (Vercel)**: Configured via [`frontend/vercel.json`](frontend/vercel.json) with SPA rewrites. Set `REACT_APP_API_BASE_URL` to your deployed backend URL.

---

## Screenshots and Demonstration

Below is a walkthrough of the core features captured from the running application:

### Dashboard Overview
![Dashboard Overview](docs/screenshots/dashboard.png)

### Resume Upload & NLP Parsing
![Resume Parsing Results](docs/screenshots/resume-parsing.png)

### Job Role Matching
![Job Role Matching](docs/screenshots/job-matching.png)

### AI Career Path Simulator
![AI Career Path Simulator](docs/screenshots/career-path.png)

### Future Skill Predictor (2–5 Year Forecast)
![Future Skill Predictor](docs/screenshots/future-skills.png)

### Bias & Inclusivity Checker
![Bias and Inclusivity Checker](docs/screenshots/bias-checker.png)

### AI Portfolio Generator
![AI Portfolio Generator](docs/screenshots/portfolio-generator.png)

### AI Interview Practice
![Interview Practice](docs/screenshots/interview-practice.png)

---

## AI Development Experience with Code0

Building a polyglot application that combines a **React** frontend, an **Express/MongoDB** backend, and a **Python NLP/ML** engine required coordinating multiple runtimes, data schemas, and error boundaries. Using **Code0** as an AI development partner significantly accelerated implementation and debugging—especially at the seam where Node.js invokes Python scripts and parses structured ML outputs.

Instead of manually boilerplate-coding repetitive regex extractors, subprocess handlers, and controller wrappers, Code0 helped iterate rapidly from initial prototypes to a robust multi-operation Python CLI engine and Node.js bridge, while catching edge cases around process timeouts, JSON serialization, and cross-environment Python paths.

### Specific Tasks Where Code0 Was Used During Development

1. **Building the Python NLP/ML Career Engine (`backend/utils/ai_career_engine.py`)**
   - Used Code0 to structure the `AICareerEngine` class with `PyPDF2` and `python-docx` text extraction, `spaCy` (`en_core_web_sm`) entity recognition, `NLTK` tokenization/lemmatization, and `scikit-learn` TF-IDF + cosine similarity scoring across 7 CLI operations (`parse`, `match`, `recommend`, `trending`, `predict_future`, `predict_questions`, `ai_mentor`).

2. **Implementing and Debugging the Node.js–Python Bridge (`backend/utils/python_bridge.js`)**
   - Used Code0 to build the `child_process.spawn` wrapper functions (`parseResume`, `matchJob`, `getJobRecommendations`, `getTrendingSkills`, `predictFutureSkillsML`, `predictInterviewQuestions`, `getAIMentorResponse`), handle `stdout`/`stderr` JSON parsing, manage OS-specific Python paths (`getPythonPath`), and debug process timeout behavior when running heavier NLP workloads.

3. **Developing Skill Forecasting & Job Recommendation Pipelines (`ai_career_engine.py` & `real_time_data.py`)**
   - Used Code0 to implement `calculate_match_score`, `get_job_recommendations`, and `predict_future_skills_ml`, combining skill-overlap metrics, TF-IDF vector matching, and skill-progression graphs with cached market/salary data (`RealTimeDataFetcher`).

4. **Connecting Express Controllers to the Python Engine (`backend/controllers/resumeController.js` & `careerController.js`)**
   - Used Code0 to wire Express endpoints (`uploadResume`, `getJobMatch`, `simulateCareerPath`, `predictFutureSkills`, `predictInterviewQuestions`, `getAIMentorResponse`) to the Python bridge, sanitize incoming `resumeData` payloads before serialization, and return structured fallback/error responses to the React UI.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
