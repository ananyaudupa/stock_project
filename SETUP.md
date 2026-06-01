# Portfolio Tracker — Setup Guide

## Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+

---

## 1. Database Setup

Create the PostgreSQL database:

```sql
CREATE USER portfolio_user WITH PASSWORD 'portfolio_pass';
CREATE DATABASE portfolio_db OWNER portfolio_user;
GRANT ALL PRIVILEGES ON DATABASE portfolio_db TO portfolio_user;
```

---

## 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment config
copy .env.example .env
# Edit .env with your DB credentials if needed

# Start the API server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API will be running at: http://localhost:8000  
Swagger docs: http://localhost:8000/docs

---

## 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the dev server
npm start
```

Frontend will open at: http://localhost:3000

---

## 4. First Use

1. Open http://localhost:3000
2. Click **"Create one"** to register an account
3. Log in with your credentials
4. Go to **Brokers** → Add your trading platforms (e.g., Zerodha, IIFL)
5. Go to **Add Entry** → Select broker + date and fill in your portfolio details
6. Visit the **Dashboard** to see your portfolio summary and charts

---

## 5. Docker (Optional)

```bash
# Run everything with Docker Compose
docker-compose up --build
```

---

## Pages Overview

| Page | Description |
|------|-------------|
| Dashboard | Summary cards, broker table, profit/growth charts |
| Brokers | Add/Edit/Delete trading platforms |
| Add Entry | Enter daily portfolio values per broker |
| Historical Data | Filter, view, edit, delete past entries |
| Reports | Daily / Monthly / Broker-wise reports with charts |
| Export | Download data as Excel (.xlsx) |
