# Job Matcher

A career platform for tech job seekers and recruiters. Candidates build a profile, create resumes from templates, practice interviews and coding with AI feedback, follow learning paths, and apply to jobs. Recruiters post jobs and manage applicants.

## Features

**Candidates**
- Register / log in, with session-based auth
- Profile with skills, experience, education; resume upload and parsing
- Resume builder with multiple templates and AI-assisted wording
- Job browsing (including remote jobs) and application tracking
- Interview practice by topic (data structures, languages, React, etc.) with AI-generated questions
- Programming practice with in-browser code execution and AI feedback
- Learning Hub with skill-based path suggestions

**Recruiters**
- Separate recruiter dashboard and profile
- Create, edit, and manage job postings
- Review applications and update their status
- Candidate and interview tools

**ML demo**
- Optional FastAPI + scikit-learn service (`python_backend/`) reached via `/api/ml/train` and `/api/ml/predict`. It is trained on synthetic data, so treat it as an integration demo, not a real ranking model.

## Tech stack

- **Frontend:** Next.js 15 (App Router), React 19, Tailwind CSS, lucide-react
- **Backend:** Next.js route handlers, MongoDB with Mongoose, bcryptjs for password hashing
- **AI:** Groq chat completions API (OpenAI-compatible)
- **Code execution:** JDoodle API
- **ML service:** FastAPI, scikit-learn, pandas, NumPy
- **PDF parsing:** pdfjs-dist

## Project structure

```
app/                 Pages and API routes (App Router)
  api/               auth, jobs, applications, profile, recruiter, ai, code, ml
  learning/ interview/ programming/ resume/ jobs/ recruiter/ ...
components/          UI components, grouped by area
config/connect.js    Cached MongoDB connection
lib/                 Auth/session, AI client, ML proxy, helpers, topic data
middleware.js        Route protection
python_backend/      FastAPI ML service
```

## Getting started

### Prerequisites
- Node.js 18.18+ (20+ recommended)
- A MongoDB database (local or Atlas)
- Python 3.9+ (only if you want the ML service)

### 1. Install

```bash
npm install
```

### 2. Configure environment

Copy `.env.example` to `.env.local` and fill it in:

| Variable | Required | Description |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB connection string |
| `AUTH_SECRET` | Yes | 32+ random characters used to sign sessions |
| `GROQ_API_KEY` | For AI features | Groq API key |
| `GROQ_MODEL` | No | Defaults to `openai/gpt-oss-120b` |
| `JDOODLE_CLIENT_ID` / `JDOODLE_CLIENT_SECRET` | For code runner | JDoodle credentials |
| `ML_SERVICE_URL` | No | Defaults to `http://localhost:8000` |

Generate an auth secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Never commit `.env.local`.

### 3. Run the app

```bash
npm run dev
```

Open http://localhost:3000.

### 4. (Optional) Run the ML service

```bash
cd python_backend
pip install -r requirements.txt
python main.py
```

It listens on http://localhost:8000. If it isn't running, the ML routes return a clear 503 message and the rest of the app works normally.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the dev server (Turbopack) |
| `npm run build` | Production build |
| `npm start` | Run the production build |
| `npm run lint` | Lint the project |

## Notes

- The **Interactive courses** section on the Learning page is hidden. Set `SHOW_INTERACTIVE_COURSES` to `true` in `app/learning/page.js` to show it again.
- AI output (resume text, interview feedback) should be reviewed by the user before use.
- ML predictions must not be used for real hiring decisions.

## Deployment

Deploy to any Node host, such as Vercel. Set the environment variables above in the host's settings. The FastAPI service, if used, must be hosted separately and exposed via `ML_SERVICE_URL`.
