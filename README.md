# 💼 Job Tracker App

A **full‑stack web application** to manage and track job applications. Built as a portfolio project to demonstrate end‑to‑end development with **FastAPI**, **React + Vite**, and **PostgreSQL (Neon)**. The app runs locally (screenshots recommended for portfolio), with optional cloud deployment paths.

---

## 🚀 Overview

The **Job Tracker App** centralizes your job‑hunt: store roles, companies, statuses, notes, and reminders—backed by a real database and a typed React UI.

> This repo is set up to run locally. Screenshots of the UI and API docs can be added under `/screenshots`.

---

## 🧩 Features

### 👤 Authentication
- JWT‑based login/registration
- Password hashing via `bcrypt`

### 📂 Application Management
- CRUD for applications (company, role, location, status, source, notes, etc.)
- Timestamps and last‑updated tracking

### 🗒️ Notes & Reminders
- Per‑application notes
- Reminder stubs (extendable to notifications/scheduler)

### 🧮 Data Layer
- **PostgreSQL (Neon)** as the primary datastore
- **SQLAlchemy** models + **Alembic** migrations

### 📎 Documents (Planned)
- Future integration with **AWS S3** for uploads (resumes, offer letters, interview prep docs)

---

## 🧠 Tech Stack

| Layer        | Technology                                              |
|--------------|----------------------------------------------------------|
| Frontend     | React + Vite + TypeScript + Tailwind CSS                |
| Backend      | FastAPI (Uvicorn), Pydantic, SQLAlchemy, Alembic        |
| Database     | PostgreSQL (Neon Serverless)                            |
| Auth         | JWT tokens + `bcrypt` password hashing                   |
| Tooling      | npm, Node, Python 3, Axios                              |

---

## 🖥️ Local Setup

### 1) Clone
```bash
git clone git@github.com:dipalthaker/job-tracker-app.git
cd job-tracker-app
```

### 2) Backend (FastAPI)
```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create `.env` in **backend/** (adjust the connection string):
```
DATABASE_URL=postgresql+asyncpg://USER:PASSWORD@HOST:PORT/DB?sslmode=require
JWT_SECRET=change_me_long_random
JWT_EXPIRE_MINUTES=10080
ALLOWED_ORIGINS=http://localhost:5173
LOG_LEVEL=info
```

Run DB migrations (if Alembic is configured):
```bash
alembic upgrade head
```

Run API:
```bash
uvicorn app.main:app --reload
# Swagger: http://localhost:8000/docs
```

### 3) Frontend (React + Vite)
```bash
cd ../frontend
npm install
npm run dev
# App: http://localhost:5173
```

> If the frontend needs the API URL at build/dev time, create **frontend/.env**:
```
VITE_API_URL=http://localhost:8000
```

---

## 📸 Screenshots

Place screenshots under `/screenshots` and reference them here:
- Login / Register
- Applications list & detail
- Notes / Reminders
- FastAPI Swagger (`/docs`)

---

## 🔮 Future Scope

### 🧾 AWS S3 Integration (Documents)
- Add S3 bucket (private), IAM user with least‑privilege policy
- Backend: `boto3` integration for uploads + pre‑signed URLs
- Endpoint flow:
  1) Client requests pre‑signed PUT URL (`/documents/upload-url`)
  2) Client uploads directly to S3 using that URL
  3) Backend stores `s3_key`, filename, metadata in `documents` table
- Optional: virus scanning hook / file type validation

Example FastAPI snippet (outline):
```python
import uuid
import boto3

from fastapi import APIRouter

router = APIRouter()
s3 = boto3.client("s3", region_name="us-east-1")
BUCKET = "your-bucket-name"

@router.post("/documents/upload-url")
def create_upload_url(filename: str, content_type: str):
    key = f"docs/{uuid.uuid4()}_{filename}"
    url = s3.generate_presigned_url(
        ClientMethod="put_object",
        Params={"Bucket": BUCKET, "Key": key, "ContentType": content_type},
        ExpiresIn=60 * 5,  # 5 minutes
    )
    return {"upload_url": url, "key": key}
```

---

## 📤 Exporting Your Backend Data (CSV / SQL)

Sometimes you want to analyze or back up data outside the app. Here are three reliable approaches.

### Option A — **Dump the entire database to `.sql` (recommended for backups)**
> Produces a single SQL file you can restore with `psql` or load elsewhere.

```bash
# Install Postgres client tools if needed (macOS):
brew install libpq
brew link --force libpq

# Use your Neon connection string (without the sqlalchemy driver prefix)
export PGDATABASE=DBNAME
export PGUSER=USER
export PGPASSWORD=PASSWORD
export PGHOST=HOST
export PGPORT=5432

pg_dump -h "$PGHOST" -U "$PGUSER" -p "$PGPORT" -d "$PGDATABASE"   --no-owner --no-privileges --format=plain --encoding=UTF8   --file=backup_$(date +%Y%m%d_%H%M%S).sql
```

Restore later with:
```bash
psql -h "$PGHOST" -U "$PGUSER" -p "$PGPORT" -d "$PGDATABASE" -f backup_YYYYMMDD_HHMMSS.sql
```

### Option B — **Export specific tables to CSV using `\copy`**
> Great for ad‑hoc analysis in Excel/Sheets or Python.

```bash
# One-liner, replace table name (e.g., applications, notes, users)
psql "host=$PGHOST user=$PGUSER password=$PGPASSWORD dbname=$PGDATABASE port=$PGPORT sslmode=require"   -c "\copy applications TO 'applications_export.csv' CSV HEADER"
```

You can also export with a query:
```bash
psql "host=$PGHOST user=$PGUSER password=$PGPASSWORD dbname=$PGDATABASE port=$PGPORT sslmode=require"   -c "\copy (SELECT id, company, title, status, created_at FROM applications ORDER BY created_at DESC) TO 'applications_export.csv' CSV HEADER"
```

### Option C — **Export with Python (SQLAlchemy + pandas)**
> Flexible and scriptable; useful for notebooks and custom filters.

```python
# export_data.py
import os
import pandas as pd
from sqlalchemy import create_engine

DATABASE_URL = os.getenv("DATABASE_URL")  # same as backend .env
# If using asyncpg in DATABASE_URL, switch to 'postgresql+psycopg2' for pandas/SQLAlchemy sync engine
sync_url = DATABASE_URL.replace("postgresql+asyncpg", "postgresql+psycopg2")

engine = create_engine(sync_url)

with engine.begin() as conn:
    df = pd.read_sql("SELECT * FROM applications ORDER BY created_at DESC", conn)
    df.to_csv("applications_export.csv", index=False)
    # export other tables similarly...
    # pd.read_sql("SELECT * FROM notes", conn).to_csv("notes_export.csv", index=False)
```

Run it:
```bash
pip install pandas psycopg2-binary SQLAlchemy
export DATABASE_URL="postgresql+psycopg2://USER:PASSWORD@HOST:5432/DB?sslmode=require"
python export_data.py
```

> **Tip:** Neon provides your credentials in the **“Connect”** panel. Copy the plain Postgres URL and adapt as shown.

---

## 🧪 Quick API Smoke Tests

After starting the backend (`uvicorn app.main:app --reload`):

```bash
# Register
curl -X POST http://localhost:8000/auth/register   -H "Content-Type: application/json"   -d '{"email":"demo@example.com","password":"secret"}'

# Login (form or JSON depending on your implementation)
curl -X POST http://localhost:8000/auth/login   -H "Content-Type: application/json"   -d '{"email":"demo@example.com","password":"secret"}'
```

---

## 🧑‍💻 Author

**Dipal Thaker**  
MS in Information Management @ UIUC  
- GitHub: https://github.com/dipalthaker
- Email: dipalthaker@users.noreply.github.com

---

## 🪄 Acknowledgements
- FastAPI • Vite • Tailwind CSS • Neon • SQLAlchemy • Alembic
- Optional infra explored: Render (API), Vercel (UI)

---

> ⭐ If you find this useful or want to collaborate on the AWS S3 doc pipeline, feel free to open an issue or reach out!
