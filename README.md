# 🦀 CRAB AI — Career Resume Assistant Bot

**An AI-powered career development platform for students, graduates and job seekers.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-181818?logo=supabase)
![GenAI](https://img.shields.io/badge/Generative%20AI-Gemini%20%7C%20Groq-blueviolet)

## Overview

CRAB AI brings resume optimization, job matching, interview preparation, skill development and portfolio creation into a single full-stack application. It combines large language model (LLM) APIs with rule-based analysis to provide actionable career guidance based on a user's resume, target role and career goals.

## Key Features

| Feature | Description |
| --- | --- |
| ATS Scoring | Analyze resume content, identify missing keywords and sections, and receive improvement suggestions. |
| Resume Matcher | Compare a resume against a job description or target role to identify matching and missing skills. |
| Resume Builder | Create resumes using Professional, Modern, Minimal and Creative templates. |
| AI Interview Preparation | Generate role-specific interview questions and receive feedback on submitted answers, with support for coding questions. |
| Skill Gap Analysis | Identify skills to develop based on existing skills and career goals. |
| Course Recommendations | Receive learning recommendations and explanations aligned with skill development needs. |
| Portfolio Generator | Create a professional portfolio using Modern, Minimal or Creative templates and AI-assisted content enhancement. |
| User Authentication | Sign up, log in and access protected application features using Supabase authentication. |

## AI Architecture

```mermaid
flowchart TD
    A[User] --> B[React and TypeScript Frontend]
    B <--> C[Supabase Authentication]
    B -->|Authenticated API requests| D[FastAPI Backend]
    D --> E[Resume and Career Services]
    D <--> F[(SQLite via SQLAlchemy)]
    E --> G[Document Text Extraction]
    E --> H[AI Service]
    G --> H
    H --> I[Groq / Google Gemini APIs]
    H --> J[Rule-based Fallback]
    I --> K[Analysis and Recommendations]
    J --> K
    K --> B
```

The diagram represents the application at a high level; individual features use different subsets of these components.

### How resume analysis works

1. The user uploads a PDF or DOCX resume, or provides resume text.
2. The backend extracts document text using PyPDF2 or python-docx.
3. The extracted content and, when provided, job requirements are passed to the analysis service.
4. LLM-based matching evaluates relevant skills and produces improvement recommendations when configured and applicable.
5. Rule-based analysis provides fallback functionality for supported workflows, including ATS scoring and resume matching.
6. Results are returned through the REST API and displayed in the frontend.

The ATS score is an application-generated estimate, not a score issued by a commercial applicant tracking system.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router |
| UI | Tailwind CSS, shadcn/ui, Radix UI, Lucide React |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Generative AI | Google Gemini API, Groq API, prompt-based generation |
| Database | SQLite, SQLAlchemy ORM |
| Authentication | Supabase Auth, JWT |
| Document processing | PyPDF2, python-docx |
| PDF and rendering libraries | jsPDF, html2canvas |
| HTTP and API | HTTPX, REST APIs, Swagger UI |

## Project Structure

```text
CRAB-AI/
├── CRAB AI BACKEND/
│   ├── app/
│   │   ├── api/          # Feature and authentication routes
│   │   ├── models/       # Database models
│   │   ├── schemas/      # Request and response schemas
│   │   ├── services/     # AI and application logic
│   │   ├── utils/        # File handling and security utilities
│   │   ├── config.py
│   │   ├── database.py
│   │   └── main.py
│   └── requirements.txt
├── CRAB AI FRONTEND/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── hooks/
│   │   ├── integrations/
│   │   ├── pages/
│   │   ├── services/
│   │   └── templates/
│   ├── supabase/
│   └── package.json
├── HOW_TO_RUN.md
└── README.md
```

## Getting Started

### Prerequisites

- Python and pip
- Node.js and npm
- A Supabase project
- A Gemini API key for AI-powered features

### 1. Clone the repository

```bash
git clone https://github.com/Mudduluru-Monisha/CRAB-AI.git
cd CRAB-AI
```

### 2. Configure environment variables

Create `CRAB AI BACKEND/.env`:

```dotenv
SUPABASE_URL=your_supabase_project_url
SUPABASE_JWT_SECRET=your_supabase_jwt_secret
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
GEMINI_API_KEY=your_gemini_api_key
```

Create `CRAB AI FRONTEND/.env`:

```dotenv
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_public_key
VITE_API_BASE_URL=http://localhost:8000
```

Obtain credentials from [Supabase](https://supabase.com/) and [Google AI Studio](https://aistudio.google.com/app/apikey). Keep private keys and service-role credentials on the backend only. Never commit `.env` files.

### 3. Start the backend

```bash
cd "CRAB AI BACKEND"
python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1
```

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 4. Start the frontend

Open another terminal from the repository root:

```bash
cd "CRAB AI FRONTEND"
npm install
npm run dev
```

| Service | Local URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8000 |
| Interactive API documentation | http://localhost:8000/docs |

See [HOW_TO_RUN.md](HOW_TO_RUN.md) for additional configuration and troubleshooting.

## Engineering Highlights

- Integration of external LLM APIs into a full-stack web application.
- Modular backend with separate routes, services, models and schemas.
- Hybrid LLM-based and rule-based resume analysis.
- Document text extraction and structured API responses.
- Authentication-protected API endpoints.
- Reusable frontend templates and components.

## Limitations and Responsible Use

- AI-generated feedback can be incomplete or inaccurate and should be reviewed by users.
- ATS scores and job-match percentages are indicative, not guarantees of hiring outcomes.
- Scanned or image-only resumes may require OCR, which is not established by the current text-extraction implementation.
- Resume content may be transmitted to configured external AI providers when AI analysis is used. Avoid submitting sensitive information without understanding the applicable privacy terms.

## Future Enhancements

- Add automated tests and evaluation datasets for resume matching and ATS scoring.
- Improve resume extraction with OCR support.
- Introduce semantic skill matching using embeddings.
- Add more robust monitoring, rate limiting and data privacy controls.
- Expand interview practice and personalized learning progress tracking.

## Author

**M. Monisha** — AI / Generative AI Enthusiast

[GitHub](https://github.com/Mudduluru-Monisha) | [LinkedIn](https://www.linkedin.com/in/m-monisha-9190a8272/) | [Portfolio](https://monisha-mudduluru-portfolio.netlify.app)

---

CRAB AI is a career assistance project designed to help users make more informed decisions about their professional development.
