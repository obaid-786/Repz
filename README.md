# Repz

A full-stack workout logging and analytics web app.

[![CI](https://github.com/obaid-786/Repz/actions/workflows/ci.yml/badge.svg)](https://github.com/obaid-786/Repz/actions/workflows/ci.yml)

| | URL |
|---|---|
| **App** | https://repz-beryl.vercel.app |
| **API docs** | https://repz-api-j5x7.onrender.com/docs |
| **API health** | https://repz-api-j5x7.onrender.com/health |

> The API runs on a free plan and sleeps when idle, so the first request can take about a minute.

## Features

- Workout logging with sets, reps, weight and RPE, plus a rest timer
- Reusable routines
- Exercise library with 1,300+ exercises and custom entries
- Dashboard, calendar, volume and muscle distribution reports
- Personal records and achievements
- Body metric tracking
- Email/password and Google sign-in
- Offline set logging that syncs when you reconnect (best effort)

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Nuxt 4, Vue 3, Pinia, Tailwind CSS |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2 (async), Alembic, APScheduler |
| Data | PostgreSQL 16, Redis |
| Auth | Firebase Authentication |
| Hosting | Vercel, Render, Neon, Upstash |
| CI/CD | GitHub Actions |

## Architecture

```mermaid
flowchart LR
    U[Browser] --> V[Nuxt app on Vercel]
    U -->|sign in| F[Firebase Auth]
    U -->|REST + ID token| A[FastAPI on Render]
    A -->|verify token| F
    A --> P[(Neon Postgres)]
    A --> R[(Upstash Redis)]
```

## Project structure

```
Repz/
├── repz-client-main/   # Nuxt frontend
├── repz-server-main/   # FastAPI backend
├── .github/workflows/  # CI pipeline
└── render.yaml         # Render Blueprint
```

## Run locally

You need Docker, Node 22.19+ and a Firebase project.

### 1. Firebase

- Enable **Email/Password** and **Google** sign-in, and add `localhost` to the authorized domains.
- Copy the web app config for the frontend.
- Generate a service account key and save it as `repz-server-main/repz-local-firebase-adminsdk-key.json`.

Never commit this key.

### 2. Backend

```bash
git clone https://github.com/obaid-786/Repz.git
cd Repz/repz-server-main
cp .env.example .env
```

In `.env`, set:

```
FIREBASE_CREDENTIALS_PATH=./repz-local-firebase-adminsdk-key.json
```

Start the API, PostgreSQL and Redis:

```bash
docker compose up --build
```

In a second terminal, in the same folder, load the exercises once:

```bash
docker compose exec api python scripts/seed_exercises.py
```

API docs: http://localhost:8000/docs

### 3. Frontend

From the `Repz` folder:

```bash
cd repz-client-main
cp .env.example .env    # fill in the NUXT_PUBLIC_FIREBASE_* values
npm install
npm run dev
```

App: http://localhost:3000

For a setup without Docker, see the [backend README](repz-server-main/README.md).

## Tests

```bash
# Backend (from repz-server-main)
pytest

# Frontend (from repz-client-main)
npm run typecheck
npm run test
```

## CI/CD

1. Work on the `stage` branch and open a pull request into `main`.
2. GitHub Actions tests the backend and builds the frontend.
3. After the merge, Render and Vercel deploy from `main`.

## Deployment

| Service | Setting |
|---|---|
| Render | `DATABASE_URL`, `REDIS_URL`, `FIREBASE_CREDENTIALS_JSON` |
| Vercel | Root directory `repz-client-main`, `NUXT_PUBLIC_API_BASE`, `NUXT_PUBLIC_FIREBASE_*` |
| Firebase | Add the Vercel domain to authorized domains |

Before first use of a new database, run this from `repz-server-main` with `DATABASE_URL` pointing to it:

```bash
alembic upgrade head
python scripts/seed_exercises.py
```

## Limitations

- Exercise GIFs stored on Render's free plan are lost on restart.
