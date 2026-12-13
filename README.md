# PrepWise AI — Intelligent Interview Preparation Platform

PrepWise AI is a local-first, full-stack smart interview preparation platform built with **React + TypeScript + Vite + Tailwind CSS + Recharts** on the frontend, and **FastAPI + SQLAlchemy + Alembic + PyMuPDF + python-docx + ReportLab** on the backend.

## Architecture Overview
- **Frontend (`frontend/`)**: Responsive dark-navy SaaS interface with light/dark theme toggle, 11-section sidebar navigation, interactive Recharts analytics, WebSocket/REST interview room, microphone recording, and downloadable PDF reports.
- **Backend (`backend/`)**: Modular FastAPI REST + WebSocket APIs, JWT + bcrypt authentication, per-user ownership checks, SQLite database (PostgreSQL-ready via `DATABASE_URL` and Alembic migrations), and ReportLab PDF generation.
- **Multi-Agent Engine (`backend/app/agents/`)**: Central orchestrator coordinating 8 specialized agents (`resume_agent`, `career_agent`, `question_generator_agent`, `interviewer_agent`, `evaluation_agent`, `speech_agent`, `coding_agent`, `mentor_agent`) over one shared local Ollama runtime with execution logging (`agent_execution_logs`) and clearly-labelled rule-based fallbacks when local models are unavailable.

## Local AI & Model Recommendations
No paid API keys are required. Features are divided clearly into:

1. **Works immediately without external AI downloads (Rule-Based / Deterministic)**:
   - User authentication, PDF/DOCX resume extraction & structural completeness diagnostics
   - TF-IDF cosine role matching & skill-gap analysis
   - Adaptive mock interview workflow, 7-rubric heuristic answer evaluation, STAR element detection, Answer Improvement Simulator scaffolding
   - Measurable communication delivery metrics (WPM, filler-word breakdown, sentence structure)
   - Isolated SQLite subprocess execution for SQL & Python/C/C++/Java static analysis
   - Personalized roadmap generation, Recharts analytics, explainable readiness formula, ReportLab PDF reports

2. **Enhanced with Optional Local Model Downloads**:
   - **Ollama LLM** (recommended for 16 GB RAM CPU-only laptops: `ollama pull qwen2.5:3b` or `qwen2.5:1.5b` when free RAM < 6 GB): natural follow-up interviews, deeper answer evaluation & improved examples, AI coding review, custom roadmap generation.
   - **Sentence Transformers** (`all-MiniLM-L6-v2` via optional `ai` dependency group): dense semantic embeddings for resume-to-JD matching.
   - **Faster-Whisper** (`base` via optional `ai` dependency group): local browser-audio speech-to-text transcription.

## Running Locally

### Backend
```powershell
cd backend
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```
API docs: `http://127.0.0.1:8000/docs`

### Frontend
```powershell
cd frontend
npm.cmd run dev
```
App URL: `http://localhost:5173`

## Automated Tests
```powershell
# Backend Pytest suite
cd backend
.\.venv\Scripts\python.exe -m pytest -v

# Frontend TypeScript + Vitest + Vite build
cd frontend
npm.cmd test
npm.cmd run build
```
