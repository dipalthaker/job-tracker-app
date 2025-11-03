<h1 align="center">💼 Job Tracker</h1>

<p align="center" style="font-size:18px;">
A full-stack web application to organize, track, and analyze job applications.<br>
Built with <b>FastAPI</b> · <b>React (Vite)</b> · <b>PostgreSQL</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-Backend-brightgreen" />
  <img src="https://img.shields.io/badge/React-Frontend-blue" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-lightblue" />
  <img src="https://img.shields.io/badge/Alembic-Migrations-yellow" />
  <img src="https://img.shields.io/badge/Deploy%20Ready-Render%20|%20Vercel%20|%20Neon-orange" />
</p>

---

## 🧭 Overview

Searching and applying for jobs can get chaotic — this project simplifies that.  
The **Job Tracker** helps users manage their applications across stages such as
“Applied”, “Interviewing”, “Offer”, or “Rejected”, all in one centralized dashboard.

✨ **Highlights**
- ✅ Create, update, and delete job applications  
- 🔐 JWT-based user authentication (bcrypt password hashing)  
- 🧩 RESTful FastAPI backend with typed Pydantic models  
- 💾 PostgreSQL database + Alembic migrations  
- ⚛️ React frontend built with Vite (fast HMR, TS support)  
- 🌐 CORS configured for local dev (frontend ↔ backend)  
- 🧠 Clean modular architecture & env-based config  

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React (Vite), TypeScript, Axios, React Router, TailwindCSS |
| **Backend** | FastAPI, SQLAlchemy ORM, Alembic, Pydantic, Uvicorn, JWT |
| **Database** | PostgreSQL (Neon or local), async CRUD |
| **Infra/Dev** | Docker-ready, Render (API), Vercel (UI), Neon (DB) |

---

## 🧱 System Architecture

```
┌────────────────────┐       ┌────────────────────┐
│     React UI       │ <---> │    FastAPI API     │ <---> PostgreSQL (Neon/local)
│  (Frontend, Vite)  │       │ (Backend + Auth)   │
└────────────────────┘       └────────────────────┘
```

---

## 📁 Project Structure

```
job-tracker/
├─ backend/
│  ├─ app/
│  │  ├─ main.py            # FastAPI entrypoint
│  │  ├─ models.py          # SQLAlchemy models
│  │  ├─ schemas.py         # Pydantic models
│  │  ├─ routers/           # API routes (auth, jobs, notes, etc.)
│  │  └─ core/              # settings, security, db session
│  ├─ alembic/              # migrations
│  ├─ alembic.ini
│  └─ requirements.txt
├─ frontend/
│  ├─ src/                  # React + Vite + TS
│  ├─ index.html
│  └─ package.json
├─ screenshots/             # (add your UI/API screenshots here)
├─ Makefile                 # automation commands
└─ README.md
```

---

## ⚙️ Local Setup

### 🧠 Simplified Start (Recommended)

If you have `make` installed (macOS/Linux default):

```bash
make start
```

This command will:
1. Start the backend (FastAPI + Uvicorn)
2. Start the frontend (Vite dev server)
3. Automatically link frontend ↔ backend

> 💡 Perfect for local testing or capturing screenshots for your portfolio.

---

### 🛠️ Manual Setup (Alternative)

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/job-tracker-app.git
cd job-tracker-app
```

#### 2️⃣ Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate   # (Windows: venv\Scripts\activate)
pip install -r requirements.txt
```

Create a `.env` file:

```env
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@HOST:PORT/DB?sslmode=require
JWT_SECRET=your_secret_key
JWT_EXPIRE_MINUTES=10080
ALLOWED_ORIGINS=http://localhost:5173
LOG_LEVEL=info
```

Run Alembic migrations:

```bash
alembic upgrade head
```

Start backend manually:

```bash
uvicorn app.main:app --reload
# Docs: http://localhost:8000/docs
```

#### 3️⃣ Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
# App: http://localhost:5173
```

---

## 📤 Exporting Your Data (CSV / SQL)

Export data for analysis or backups.

### A) **Full SQL dump (backup/restore)**

```bash
brew install libpq
brew link --force libpq

export PGHOST=HOST
export PGPORT=5432
export PGUSER=USER
export PGPASSWORD=PASSWORD
export PGDATABASE=DB

pg_dump -h "$PGHOST" -U "$PGUSER" -p "$PGPORT" -d "$PGDATABASE"   --no-owner --no-privileges --format=plain --encoding=UTF8   --file=backup_$(date +%Y%m%d_%H%M%S).sql
```

### B) **Export to CSV**

```bash
psql "host=$PGHOST user=$PGUSER password=$PGPASSWORD dbname=$PGDATABASE port=$PGPORT sslmode=require"   -c "\copy applications TO 'applications_export.csv' CSV HEADER"
```

### C) **Python export (pandas + SQLAlchemy)**

```python
# export_data.py
import os
import pandas as pd
from sqlalchemy import create_engine

url = os.getenv("DATABASE_URL")
sync_url = url.replace("postgresql+asyncpg", "postgresql+psycopg2")

engine = create_engine(sync_url)
with engine.begin() as conn:
    pd.read_sql("SELECT * FROM applications ORDER BY created_at DESC", conn).to_csv("applications_export.csv", index=False)
```

---

## 🧾 Future Scope

### 🔐 Better Auth UX
- Refresh tokens & remember-me
- Password reset via email

### 🧾 AWS S3 Document Uploads
- Private S3 bucket, IAM least-privilege user  
- FastAPI route for **pre-signed PUT** → client uploads directly  
- Store `s3_key`, filename, size, content_type in a `documents` table  

### 📊 Analytics Dashboard
- Success rate by company/stage, time-to-offer, pipeline funnel

### 👥 Collaboration
- Multi-user sharing / team boards

---

## 👩‍💻 Author

**Dipal Thaker**  
🎓 MS in Information Management @ University of Illinois Urbana-Champaign  
🔗 [LinkedIn](https://linkedin.com/in/dipalthaker2) · [GitHub](https://github.com/dipalthaker) · [Mail] (dipalat2@illinois.edu)
