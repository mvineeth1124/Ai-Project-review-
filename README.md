# AI Project Review Board

> **"Build Better Projects. Think Like Experts. Deliver With Confidence."**

An AI-powered engineering project mentoring, multi-agent technical review, team coordination, and academic quality management platform built for college project teams and faculty guides.

## Architecture & Current Status

- **Current Phase:** **Phase 1 — Foundation** (Authentication, Student & Faculty Roles, Project Workspaces, Team & Faculty Management, Audit Logs, Notifications, Dark UI Shell).
- **Roadmap & Architecture:** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/IMPLEMENTATION_CHECKLIST.md](docs/IMPLEMENTATION_CHECKLIST.md).

## Tech Stack

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, React Router, React Hook Form, Zod, TanStack Query.
- **Backend:** Python, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic.
- **Database:** PostgreSQL in production (`DATABASE_URL=postgresql+psycopg://...`); SQLite (`sqlite:///./data/review_board.db`) supported zero-config for local development.

## Local Setup

### 1. Environment Configuration
Copy `.env.example` to `backend/.env` and customize `JWT_SECRET_KEY` (and `DATABASE_URL` if using PostgreSQL).

### 2. Backend Setup
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```
*(Note: If using MSYS2 Python on Windows, venv binaries live under `.venv\bin\python.exe` instead of `.venv\Scripts\python.exe`.)*

### 3. Frontend Setup
```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```
Open `http://localhost:5173`. FastAPI interactive API docs are available at `http://localhost:8000/docs`.

### 4. Running Tests
Backend:
```powershell
cd backend
pytest -v
```
Frontend:
```powershell
cd frontend
npm.cmd run build
npm.cmd test
```
