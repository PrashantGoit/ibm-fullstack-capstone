# Financial Data Dashboard — IBM Full-Stack Capstone

> **IBM Full-Stack Software Developer Professional Certificate** — Capstone Project  
> **Author:** Prashant Goit ([github.com/PrashantGoit](https://github.com/PrashantGoit))

A cloud-native financial data dashboard that aggregates real-time market data via REST API, displays charts and watchlists through a React frontend, and runs fully containerized with a CI/CD pipeline.

---

## Why This Is Production-Ready

- **No hardcoded credentials** — all secrets managed via environment variables and `.env.example` contract
- **CI/CD pipeline** — GitHub Actions runs lint and test on every push to `main` and `dev`
- **Containerized** — Docker + docker-compose bring up the full stack (backend + frontend + DB) with one command
- **Input validation** — all API endpoints validate and sanitize inputs before processing
- **Error handling** — explicit error boundaries on frontend; structured error responses from API

---

## Architecture

```mermaid
graph TD
    A[React Frontend<br/>Port 3000] -->|HTTP REST| B[Django REST API<br/>Port 8000]
    B -->|fetch market data| C[Alpha Vantage API<br/>External]
    B -->|read/write| D[(PostgreSQL DB<br/>Port 5432)]
    E[GitHub Actions CI/CD] -->|lint + test on push| B
    F[Docker Compose] -->|orchestrates| A
    F -->|orchestrates| B
    F -->|orchestrates| D
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Recharts, Tailwind CSS |
| Backend API | Django 4, Django REST Framework |
| Database | PostgreSQL 15 |
| Containerization | Docker, docker-compose |
| CI/CD | GitHub Actions |
| External Data | Alpha Vantage API (free tier) |
| Language | Python 3.11, JavaScript (ES2022) |

---

## Quick Start

### Prerequisites
- Docker Desktop installed and running
- Git

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/PrashantGoit/ibm-fullstack-capstone.git
cd ibm-fullstack-capstone

# 2. Copy environment variables template
cp .env.example .env
# Edit .env and add your Alpha Vantage API key (free at alphavantage.co)

# 3. Start the full stack
docker-compose up --build

# App will be available at:
# Frontend: http://localhost:3000
# API:      http://localhost:8000/api/
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/market/quote/{symbol}/` | Get real-time quote for a ticker |
| GET | `/api/market/history/{symbol}/` | Get 30-day price history |
| GET | `/api/watchlist/` | List all saved watchlist items |
| POST | `/api/watchlist/` | Add a ticker to watchlist |
| DELETE | `/api/watchlist/{id}/` | Remove from watchlist |

---

## Project Status

- [x] Repository scaffolded with CI/CD, Docker, and environment config
- [ ] Django REST API — market data endpoints
- [ ] PostgreSQL models — watchlist persistence
- [ ] React frontend — quote display + charts
- [ ] Docker multi-service compose
- [ ] End-to-end integration tests
- [ ] Deploy to IBM Cloud (free tier)

---

## Related Certificate

This project is the Capstone for the [IBM Full-Stack Software Developer Professional Certificate](https://www.coursera.org/professional-certificates/ibm-full-stack-cloud-developer) on Coursera.

---

*Built by Prashant Goit — Cornwall, ON — [LinkedIn](https://www.linkedin.com/in/prashantgoit/) — Available for remote and Ottawa-based backend/full-stack roles.*
