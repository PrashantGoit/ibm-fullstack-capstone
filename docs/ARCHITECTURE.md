# Architecture — Financial Data Dashboard

## System Overview

The Financial Data Dashboard is a three-tier web application:

1. **Frontend** (React 18) — user interface, charts, watchlist management
2. **Backend API** (Django REST Framework) — business logic, data aggregation, persistence
3. **Database** (PostgreSQL 15) — watchlist persistence, cached quotes

All tiers run as Docker containers orchestrated by docker-compose.

## Architecture Diagram

```
+------------------+     REST/HTTP      +------------------+     SQL      +------------------+
|                  | ----------------> |                  | ----------> |                  |
|  React Frontend  |                   |   Django REST    |             |   PostgreSQL DB   |
|   (Port 3000)    | <---------------- |   (Port 8000)    |             |   (Port 5432)     |
|                  |   JSON responses  |                  |             |                  |
+------------------+                   +------------------+             +------------------+
                                               |
                                               | HTTPS
                                               v
                                   +------------------+
                                   |  Alpha Vantage   |
                                   |   Market API     |
                                   |  (External)      |
                                   +------------------+
```

## Data Flow

1. User opens the frontend at `localhost:3000`
2. Frontend requests market data from `GET /api/market/quote/{symbol}/`
3. Backend checks PostgreSQL cache (TTL: 60 seconds) for recent data
4. Cache miss: backend calls Alpha Vantage API with server-side API key
5. Response is cached in PostgreSQL and returned to frontend as JSON
6. Frontend renders chart using Recharts

## Security Design

- **No API keys in frontend code** — Alpha Vantage key lives only on the backend server
- **Environment variables** — all secrets injected at runtime via `.env` (never committed)
- **Input validation** — ticker symbols validated against regex `^[A-Z]{1,5}$` before API calls
- **CORS** — configured to allow only `localhost:3000` in development

## CI/CD Pipeline

```
Push to main or dev branch
         |
         v
  GitHub Actions
         |
  +------+------+
  |             |
  v             v
Backend      Frontend
Lint+Test    Lint
(flake8 +    (ESLint)
 Django test)
```
