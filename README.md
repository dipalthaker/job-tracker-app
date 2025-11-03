<h1 align="center">💼 Job Tracker</h1>

<p align="center" style="font-size:18px;">
A full-stack web application to organize, track, and analyze job applications.<br>
Built locally with <b>FastAPI</b> · <b>React (Vite)</b> · <b>PostgreSQL</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-Backend-brightgreen" />
  <img src="https://img.shields.io/badge/React-Frontend-blue" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-lightblue" />
  <img src="https://img.shields.io/badge/Alembic-Migrations-yellow" />
</p>

---

## 🧭 Overview

Managing multiple job applications can get overwhelming — this app simplifies it.  
The **Job Tracker** helps users manage all their applications in one place, organized by stage:  
“Applied”, “Interviewing”, “Offer”, or “Rejected”.

✨ **Highlights**
- ✅ CRUD operations for job applications  
- 🔐 JWT-based user authentication (bcrypt hashing)  
- 🧩 RESTful FastAPI backend with Pydantic validation  
- 💾 Local PostgreSQL database with Alembic migrations  
- ⚛️ React frontend built with Vite and TailwindCSS  
- 🧠 Clear modular architecture, easy to extend for future features  

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React (Vite), TypeScript, Axios, TailwindCSS |
| **Backend** | FastAPI, SQLAlchemy ORM, Alembic, Pydantic, JWT |
| **Database** | PostgreSQL (local setup) |
| **Infra / Dev Tools** | Makefile, Python venv, Node.js, npm |

---

## 🧱 System Architecture

```
┌────────────────────┐       ┌────────────────────┐
│     React UI       │ <---> │    FastAPI API     │ <---> PostgreSQL (Local)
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
│  │  ├─ routers/           # API routes (auth, applications, notes, etc.)
│  │  └─ core/              # settings, db session, auth utils
│  ├─ alembic/              # database migrations
│  └─ requirements.txt
├─ frontend/
│  ├─ src/                  # React + Vite + TypeScript
│  ├─ index.html
│  └─ package.json
├─ screenshots/             # (add your UI/API screenshots here)
├─ Makefile                 # shortcuts to start project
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
3. Ensure both connect properly on local ports  

> 💡 Ideal for quick demos and screenshots.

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

Create a `.env` file in `backend/`:

```env
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost:5432/job_tracker_db
JWT_SECRET=your_secret_key
JWT_EXPIRE_MINUTES=10080
ALLOWED_ORIGINS=http://localhost:5173
LOG_LEVEL=info
```

Run migrations:
```bash
alembic upgrade head
```

Start backend:
```bash
uvicorn app.main:app --reload
# Docs available at: http://localhost:8000/docs
```

#### 3️⃣ Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
# App runs at: http://localhost:5173
```

---

## 🧪 API Endpoints (Sample)

| Method | Endpoint | Description |
|--------|-----------|-------------|
| `POST` | `/auth/register` | Register a user |
| `POST` | `/auth/login` | Login and get JWT token |
| `GET`  | `/applications` | Get all job applications |
| `POST` | `/applications` | Add a new application |
| `PUT`  | `/applications/{id}` | Update an application |
| `DELETE` | `/applications/{id}` | Delete an application |

---

## 📸 Screenshots

Add images to `/screenshots` and reference them here for your portfolio:

```md
![Login Page](screenshots/login.png)
![Dashboard](screenshots/dashboard.png)
![Swagger Docs](screenshots/docs.png)
```

---

## 📤 Exporting Your Data (CSV / SQL)

### Option A — Full SQL Backup

```bash
pg_dump -h localhost -U postgres -d job_tracker_db -f backup.sql
```

### Option B — Export a Table to CSV

```bash
psql -h localhost -U postgres -d job_tracker_db -c "\copy applications TO 'applications.csv' CSV HEADER"
```

### Option C — Export via Python

```python
# export_data.py
import os
import pandas as pd
from sqlalchemy import create_engine

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql+psycopg2://postgres:password@localhost:5432/job_tracker_db")
engine = create_engine(DATABASE_URL)

with engine.begin() as conn:
    df = pd.read_sql("SELECT * FROM applications ORDER BY created_at DESC", conn)
    df.to_csv("applications_export.csv", index=False)
```

Run it:
```bash
pip install pandas psycopg2-binary SQLAlchemy
python export_data.py
```

---

## 🔮 Future Scope

### 🧾 AWS S3 Document Uploads
- Private bucket for resume & offer letter storage  
- FastAPI presigned URL endpoint for secure uploads  
- Metadata stored in `documents` table  
- Optional virus scanning & size validation

### 📊 Analytics Dashboard
- Track success rates, rejection trends, and interview pipeline visualization

### 👥 Collaboration (Long-term)
- Multi-user boards for team job tracking

---

## 👩‍💻 Author

**Dipal Thaker**  
🎓 MS in Information Management @ University of Illinois Urbana-Champaign  
🔗 [LinkedIn](https://linkedin.com/in/dipalthaker2) · [GitHub](https://github.com/dipalthaker)

---

## 🪄 Notes
This project is currently set up for **local development only**.  
All cloud deployments (Render, Vercel, Neon) are **optional future integrations**.
