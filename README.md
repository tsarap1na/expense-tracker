# Expense Tracker

Personal finance app: track income and expenses, set category budgets, automate
recurring payments, and review stats on a dashboard.

**Stack:** NestJS API (`server/`) · React + Vite client (`client/`) · PostgreSQL · Redis
(response cache + BullMQ queue for recurring transactions).

## Live demo

- Frontend: https://expense-tracker-kate18.vercel.app
- API / Swagger: https://expense-tracker-fbo4.onrender.com/api

> Backend runs on Render free tier — the first request after inactivity may take
> ~60 s (cold start). Warm it up by opening Swagger once.

## Features

- JWT auth (register / login / refresh)
- Categories, transactions, tags
- Monthly budgets with spent / remaining / usage %
- Recurring templates (daily / weekly / monthly)
  - Automatic generation every minute via BullMQ
  - Manual trigger: `POST /recurring/generate`
- Dashboard: period summary, monthly dynamics, top expense categories
- CSV / JSON import & export
- Redis cache (15 s TTL) for `GET /stats/*`, `GET /budgets/summary`, `GET /summary`

## Architecture

```
client (Vite, :5173) ──► API (NestJS, :3000) ──► PostgreSQL (:5433 host / :5432 in Docker)
                              │
                              └──► Redis (:6379)
                                    ├── cache (stats, budget summary, period summary)
                                    └── BullMQ queue `recurring`
```

## Prerequisites

- Node.js 20+ (API Docker image uses 22)
- Docker Desktop (Postgres, Redis, optionally the API)
- npm

## Quick start (Docker)

From the **repository root**, create a `.env` file — Compose reads **this** file,
not `server/.env`:

```env
PGHOST=localhost
PGPORT=5433
PGUSER=user
PGPASSWORD=password
PGDATABASE=expense_tracker
```

```bash
docker compose up --build -d
```

| Service    | Container               | Host port    |
|------------|-------------------------|--------------|
| API        | `expense_tracker_api`   | 3000         |
| PostgreSQL | `expense_tracker_db`    | 5433 → 5432  |
| Redis      | `expense_tracker_redis` | 6379         |

Always rebuild after code changes — Compose otherwise keeps the cached image:

```bash
docker compose up --build -d
```

> Credentials in `.env` must match the ones used when the volume was first
> created. Changing `PGUSER` / `PGPASSWORD` later without recreating the volume
> causes `password authentication failed`. Fix with `docker compose down -v`.


## Local development

Run only infrastructure in Docker, API and client on the host:

```bash
docker compose up -d db redis

# API
cd server
cp .env.example .env      # set JWT_SECRET / JWT_REFRESH_SECRET
npm ci
npm run start:dev

# Client (in another terminal)
cd client
npm ci
npm run dev
```

Vite dev server: http://localhost:5173 · Swagger: http://localhost:3000/api.
Inside Compose, the API uses `PGHOST=db` and `REDIS_HOST=redis` automatically.

## Deploy

| Layer      | Provider         | Required settings                                                                 |
|------------|------------------|-----------------------------------------------------------------------------------|
| Frontend   | Vercel           | Root Directory `client`, Build `npm run build`, Output `dist`, env `VITE_API_URL` |
| Backend    | Render (Docker)  | Root Directory `server`, env below                                                |
| PostgreSQL | Neon / Render PG | Connection via `PGHOST` / `PGUSER` / `PGPASSWORD` / `PGDATABASE` (SSL on)         |
| Redis      | Render Key Value | Free instance, same region as the backend                                         |


## Redis

```bash
# Cache keys (TTL 15 s)
docker exec -it expense_tracker_redis redis-cli KEYS "stats:*"
docker exec -it expense_tracker_redis redis-cli KEYS "budgets:summary:*"

# BullMQ queue metadata
docker exec -it expense_tracker_redis redis-cli KEYS "bull:recurring:*"
```

The worker registers a repeatable job `generate-due` every 60 s. To test
automation, create an active recurring template with `nextRunAt` in the past —
within a minute a row appears in `transactions` (linked via `transactions.recurringId`)
and the API logs `Generated N recurring transaction(s)`.

## API overview

All endpoints except auth require `Authorization: Bearer <accessToken>`.

| Area         | Base path       | Notes                                              |
|--------------|-----------------|----------------------------------------------------|
| Auth         | `/auth`         | `POST /register`, `/login`, `/refresh`             |
| Categories   | `/categories`   | CRUD                                               |
| Transactions | `/transactions` | CRUD, import, export                               |
| Budgets      | `/budgets`      | CRUD + `GET /budgets/summary?month=YYYY-MM`        |
| Recurring    | `/recurring`    | CRUD + `POST /recurring/generate`                  |
| Summary      | `/summary`      | Income / expense / balance                         |
| Stats        | `/stats`        | By category, monthly, top categories               |
| Tags         | `/tags`         | CRUD + stats                                       |

`POST /recurring/generate` returns `{ count, transactions }` for the **current
user**; the worker runs the same logic for **all users**.

## Scripts

| Scope   | Command              | Description          |
|---------|----------------------|----------------------|
| server  | `npm run start:dev`  | Watch mode           |
| server  | `npm run build`      | Compile              |
| server  | `npm run start:prod` | `node dist/main.js`  |
| server  | `npm test`           | Jest unit tests      |
| server  | `npm run test:e2e`   | e2e tests            |
| server  | `npm run lint`       | ESLint               |
| client  | `npm run dev`        | Vite dev server      |
| client  | `npm run build`      | Production build     |


## Project layout

```
expense-tracker/
├── docker-compose.yml
├── client/                 # React UI
└── server/                 # NestJS API
    ├── Dockerfile
    ├── .env.example
    └── src/
        ├── auth/  budgets/  categories/  common/  import-export/
        ├── recurring/     # CRUD + BullMQ processor/scheduler
        ├── stats/  summary/  tags/  transactions/  users/
```