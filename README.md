# 🚀 ReachInbox Hiring Assignment – Full-stack Email Job Scheduler

Full-stack email campaign scheduler and live dashboard, built for the **ReachInbox.ai** (Outbox Labs) hiring assignment.

**🌐 Live demo:** https://outbox-scheduler-web.onrender.com

Schedule a campaign for an exact time, space out every email, and stay under per-sender hourly limits. Every email is a BullMQ delayed job backed by Redis and PostgreSQL — **no cron jobs** — so scheduled emails survive server restarts.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Implemented Features](#-implemented-features)
  - [Backend Features](#backend-features)
  - [Frontend Features](#frontend-features)
- [Architecture Overview](#-architecture-overview)
- [How Scheduling Works](#-how-scheduling-works)
- [Persistence Across Restart](#-persistence-across-restart)
- [Rate Limiting and Concurrency](#-rate-limiting-and-concurrency)
- [Prerequisites](#-prerequisites)
- [Environment Variables](#-environment-variables)
- [Ethereal Email Setup](#-ethereal-email-setup)
- [Running Locally](#-running-locally)
- [Render Deployment Guide](#️-render-deployment-guide-free-tier)
- [Demo Instructions](#-demo-instructions)
- [Demo Video](#-demo-video)
- [Assumptions, Shortcuts, and Trade-offs](#-assumptions-shortcuts-and-trade-offs)

---

## 🎯 Overview

At ReachInbox, reliable email dispatching at scale is mission-critical. This application addresses the core challenges of cold outreach job scheduling:

1. **Zero Cron Dependency**: All scheduling is handled natively via **BullMQ delayed jobs** backed by **Redis** persistence.
2. **Survives Infrastructure Restarts**: When the server or worker crashes and restarts, future scheduled emails still fire at their exact timestamps without losing state or duplicating sends.
3. **Worker Concurrency**: Multi-threaded background worker processes jobs in parallel with configurable concurrency (`WORKER_CONCURRENCY=5`).
4. **Per-Sender Atomic Rate Limiting**: Enforces strict hourly limits per sender across multiple worker instances using atomic Redis Lua scripts without dropping jobs.
5. **Real SMTP Delivery**: Live dispatch via **Nodemailer** using **Ethereal Email** with clickable audit preview URLs.
6. **Modern Public Landing & Dashboard**: A public landing page with Canvas 2D animations, Clerk Google OAuth authentication, CSV lead parser, and live 3s polling telemetry.

---

## ✨ Implemented Features

### Backend Features
- **Scheduler**: BullMQ delayed jobs with millisecond-precision timing (`delay = scheduledAt - now`), completely free of cron polling.
- **Relational Persistence**: PostgreSQL schema managed via Prisma ORM with relational models for `Campaign` and `Email` records.
- **Per-Sender Rate Limiting**: Atomic token-bucket algorithm executed in Redis via Lua scripts, partitioning quotas per sender address across hourly windows.
- **Worker Concurrency**: Dedicated worker daemon supporting configurable parallel execution threads (`WORKER_CONCURRENCY=5`).
- **Retry Handling & Backoff**: Automatic exponential backoff (`attempts: 4`, `5s -> 10s -> 20s`) for transient SMTP failures.
- **Bulk Queue Processing**: High-throughput `emailQueue.addBulk()` pipeline scheduling 1,000+ recipients in a single atomic database & queue transaction.
- **Email Provider Abstraction**: Pluggable `IEmailProvider` architecture with **Ethereal SMTP** as the required default, and an optional HTTP adapter for cloud environments.

### Frontend Features
- **Authentication / Login**: Seamless Google OAuth login powered by Clerk with JWT session tokens securing backend API calls.
- **Public Landing Page (`/`)**: Canvas 2D particle sphere, dynamic rotating headline, interactive process diagrams, live telemetry, and bidirectional tech stack marquees.
- **Interactive Dashboard (`/dashboard`)**: KPI metric cards, recent campaign progress, real-time BullMQ queue strip, and quick navigation.
- **Campaign Creation Wizard**:
  - Manual multiline email input with instant count validation.
  - CSV Drag-and-Drop parser with automatic column mapping (`email`, `recipient`, `mail`), regex email verification, and deduplication.
  - Real-time schedule timing calculator projecting completion time ($T_{\text{end}}$) based on lead count, start time, and stagger delay.
- **Email Delivery Logs & Audit**: Paginated delivery table with status filtering (`ALL`, `PENDING`, `PROCESSING`, `SENT`, `FAILED`), search, clickable Ethereal preview URLs, and full error tooltips.
- **Campaign Inspector Modal**: Detailed audit timeline displaying sent/pending/failed progress bars and per-recipient status history.
- **BullMQ Queue Monitor**: Live Redis job counters (`Active`, `Delayed`, `Waiting`, `Completed`, `Failed`, `Concurrency`).
- **Live Frontend Polling**: 3-second automatic UI refetching for active campaigns that cleanly terminates when all emails reach terminal states.

---

## 🏗️ Architecture Overview

```mermaid
flowchart TD
    subgraph Client ["Client Layer (React + Vite)"]
        Visitor["Visitor / Operator"]
        LP["Public Landing Page (/)"]
        Auth["Clerk Google OAuth (/sign-in)"]
        Dash["Interactive Dashboard (/dashboard)"]
    end

    subgraph Backend ["Backend API Layer (Express + TypeScript)"]
        API["Express REST API (:5000)"]
        AuthMid["Clerk JWT Authentication Middleware"]
        CampService["Campaign Service (Zod Validation)"]
        QueueService["BullMQ Queue Service (addBulk)"]
    end

    subgraph Storage ["State & Storage Layer"]
        PG[("PostgreSQL 16\n(Prisma ORM)")]
        Redis[("Redis 7\n(BullMQ Delayed Jobs + Lua Rate Limits)")]
    end

    subgraph WorkerLayer ["Execution Layer (Dedicated Process)"]
        Worker["Dedicated Email Worker (npm run worker)"]
        RateLimiter["Redis Lua Token-Bucket Rate Limiter"]
        EmailService["EmailService Facade"]
        Factory["EmailProviderFactory"]
        Ethereal["EtherealEmailProvider (Default SMTP)"]
        Resend["ResendEmailProvider (Optional HTTP)"]
        EtherealServer["Ethereal SMTP Server"]
    end

    Visitor --> LP
    LP -->|"Sign In"| Auth
    Auth -->|"JWT Session"| Dash
    Dash -->|"REST API Calls"| API
    API --> AuthMid
    AuthMid --> CampService
    CampService -->|"Persist Campaign & Emails"| PG
    CampService -->|"Atomic Bulk Enqueue"| QueueService
    QueueService -->|"Delayed Jobs"| Redis

    Worker -->|"Consume Due Jobs"| Redis
    Worker -->|"Check Per-Sender Quota"| RateLimiter
    RateLimiter -->|"Atomic Lua Check"| Redis
    Worker -->|"If Limit Exceeded: Reschedule"| Redis
    Worker -->|"If Allowed: Dispatch Mail"| EmailService
    EmailService --> Factory
    Factory -->|"EMAIL_PROVIDER=ethereal"| Ethereal
    Factory -->|"EMAIL_PROVIDER=resend"| Resend
    Ethereal -->|"Pooled SMTP TLS"| EtherealServer
    Worker -->|"Update Status: SENT / FAILED"| PG
    Dash -->|"Live Polling (3s)"| API
```

---

## 🔄 How Scheduling Works

```
[ User Submits Campaign via UI / API ]
                 ↓
    1. Express Controller validates payload schema with Zod.
                 ↓
    2. CampaignService persists Campaign and N Email records into PostgreSQL with status = PENDING.
                 ↓
    3. CampaignService calculates per-email scheduled timestamp:
       scheduledAt = startTime + (index * delaySeconds * 1000)
                 ↓
    4. Enqueues all jobs atomically into BullMQ via emailQueue.addBulk() with:
       - delay = scheduledAt - Date.now()
       - jobId = email.id (ensures strict idempotency)
                 ↓
[ Redis BullMQ Delayed Sorted Set ] (bull:email-sending:delayed)
                 ↓
[ Timestamp Reached: Job transitions from Delayed -> Waiting ]
                 ↓
[ Dedicated BullMQ Worker Process ] (Consumes job with active concurrency slot)
                 ↓
    5. Updates PostgreSQL email status -> PROCESSING.
                 ↓
    6. Executes Atomic Redis Lua script to check per-sender hourly quota.
       ├── If Limit Exceeded: Reschedules job to next hour window (+delayUntilResetMs) -> status remains PENDING.
       └── If Quota Available: Consumes token and proceeds.
                 ↓
    7. Dispatches email via Nodemailer Pooled SMTP to Ethereal Email.
       ├── Success: Updates DB status -> SENT (stores sentAt and previewUrl).
       └── Failure: BullMQ retries up to 4x with exponential backoff (5s, 10s, 20s).
           If all 4 retries fail -> DB status marked FAILED (stores errorMessage).
```

---

## 🛡️ Persistence Across Restart

The system is architected for **zero in-memory state loss** across server or worker crashes:

1. **PostgreSQL Relational State**: Every email record is persisted to disk upon campaign creation. The state (`PENDING`, `PROCESSING`, `SENT`, `FAILED`) is permanently tracked in the relational database.
2. **Redis BullMQ Delayed Sets**: BullMQ serializes delayed jobs into Redis sorted sets (`zset`) with the scheduled execution timestamp as the score. Redis persists this data structure to disk (RDB/AOF).
3. **Server Crash / Restart Scenario**: If the Express API server crashes or restarts, all existing scheduled emails remain in Redis and will execute normally.
4. **Worker Crash / Restart Scenario**: If the worker daemon is stopped (e.g. during deployment or unexpected termination) and restarted:
   - Any job scheduled for the future remains in the Redis delayed set and will fire at its exact timestamp.
   - Any job whose scheduled time passed while the worker was offline is picked up immediately upon worker restart as an overdue job and processed safely.
5. **Idempotency Protection**: BullMQ jobs are assigned an explicit `jobId = email.id`. Even if an enqueue operation is re-attempted, BullMQ deduplicates the job key, preventing duplicate sends. Additionally, the worker performs a status check (`if (email.status === SENT) return;`) before dispatching SMTP traffic.

---

## ⚡ Rate Limiting and Concurrency

### 1. Application-Level Per-Sender Rate Limiting (Redis Lua)
- Rate limiting is enforced **per sender email address** across all active campaigns created by that sender.
- The state is partitioned into 1-hour window buckets: `ratelimit:sender:{normalizedEmail}:{windowTimestamp}`.
- Evaluation and token increments are executed atomically in a single Redis round-trip via a custom Lua script:
  ```lua
  local current = redis.call('GET', KEYS[1])
  if current and tonumber(current) >= tonumber(ARGV[1]) then
      return 0 -- Limit exceeded
  else
      local new_val = redis.call('INCR', KEYS[1])
      if new_val == 1 then
          redis.call('EXPIRE', KEYS[1], tonumber(ARGV[2]))
      end
      return 1 -- Allowed
  end
  ```
- **Zero Dropped Jobs**: When a sender hits their limit (e.g. 100/hr), jobs are **not failed**. The worker calculates the exact millisecond delay until the next hour window (`delayUntilResetMs`) and re-enqueues the job with that delay, keeping the email in `PENDING` status.

### 2. Dedicated Worker Concurrency
- Configured via `WORKER_CONCURRENCY=5` in `backend/src/workers/email.worker.ts`.
- BullMQ spawns 5 parallel asynchronous job consumers within the dedicated worker process without blocking the Node.js event loop.

### 3. SMTP Transport-Level Pooling & Burst Throttling
- Nodemailer is configured with connection pooling (`pool: true`, `maxConnections: 3`, `maxMessages: 100`, `rateDelta: 1000`, `rateLimit: 3`).
- This buffers outgoing emails and prevents Ethereal SMTP `429 Too Many Requests` burst errors during high worker concurrency.

---

## 📋 Prerequisites

- **Node.js**: `v18.0.0+` or `v20.0.0+`
- **Docker & Docker Compose**: Installed and running (for local PostgreSQL & Redis)
- **npm** or **pnpm**

---

## 🔒 Environment Variables

### Backend (`backend/.env`)
| Variable | Required | Description | Example / Default |
| :--- | :--- | :--- | :--- |
| `PORT` | Optional | Express API server listening port | `5000` |
| `DATABASE_URL` | **Required** | PostgreSQL connection string | `postgresql://postgres:postgres@localhost:5432/email_scheduler?schema=public` |
| `REDIS_URL` | **Required** | Redis connection string | `redis://localhost:6379` |
| `FRONTEND_URL` | Optional | Single allowed CORS origin (backward compatible) | `http://localhost:5173` |
| `FRONTEND_URLS` | Optional | Comma-separated allowed frontend origins | `http://localhost:5173,http://localhost:5174` |
| `WORKER_CONCURRENCY` | Optional | Worker concurrency threads | `5` |
| `RATE_LIMIT_WINDOW_MS`| Optional | Rate limit window in milliseconds | `3600000` (1 hour) |
| `CLERK_PUBLISHABLE_KEY`| **Required** | Clerk public key | `pk_test_...` |
| `CLERK_SECRET_KEY` | **Required** | Clerk secret key | `sk_test_...` |
| `EMAIL_PROVIDER` | Optional | Active email provider (`ethereal` / `resend`) | `ethereal` (Default) |
| `SMTP_HOST` | Optional | Ethereal SMTP host | `smtp.ethereal.email` |
| `SMTP_PORT` | Optional | Ethereal SMTP port | `587` |
| `SMTP_SECURE` | Optional | TLS secure flag | `false` |
| `SMTP_USER` | Optional | Ethereal username (auto-generated if empty)| `your_user@ethereal.email` |
| `SMTP_PASS` | Optional | Ethereal password (auto-generated if empty)| `your_password` |
| `SMTP_FROM` | Optional | Default from address | `"ReachInbox Scheduler <noreply@reachinbox.ai>"` |
| `RESEND_API_KEY` | Optional | Optional Resend API key (if `EMAIL_PROVIDER=resend`)| `re_...` |

### Frontend (`frontend/.env`)
| Variable | Required | Description | Example / Default |
| :--- | :--- | :--- | :--- |
| `VITE_CLERK_PUBLISHABLE_KEY` | **Required** | Clerk publishable key for Google OAuth | `pk_test_...` |
| `VITE_API_URL` | **Required** | Backend API base URL | `http://localhost:5000` |

---

## 📧 Ethereal Email Setup

> **Important**: **Ethereal SMTP is the default email provider used for assignment evaluation and demonstration.**
>
> On Render's free tier outbound SMTP is blocked, so the hosted deployment uses `EMAIL_PROVIDER=resend` (see the Render Deployment Guide).

### Option A: Automatic Test Account Generation (Zero-Config Default)
If you leave `SMTP_USER` and `SMTP_PASS` blank in `backend/.env`, the worker automatically creates a new Ethereal test account on startup via `nodemailer.createTestAccount()` and logs the credentials:
```
📧 Ethereal Test Account Generated Automatically:
   User: csxgoopfit2e6l5k@ethereal.email
   Host: smtp.ethereal.email:587
```

### Option B: Persistent Ethereal Account (Recommended for Multi-Day Testing)
To accumulate all sent emails in one permanent test inbox across restarts:
1. Visit [https://ethereal.email/create](https://ethereal.email/create) to generate a free test account.
2. Add the generated credentials to `backend/.env`:
   ```env
   SMTP_USER=your_username@ethereal.email
   SMTP_PASS=your_password
   ```
3. Keep `EMAIL_PROVIDER=ethereal`.
4. Inspect sent test emails using the preview URLs logged in the worker console or clickable directly from the Frontend Delivery Logs table.

---

## 🚀 Running Locally (4-Terminal Setup)

### Terminal 1 — Infrastructure (PostgreSQL & Redis)
```bash
# In project root:
docker compose up -d
docker compose ps
```
> Starts PostgreSQL on port `5432` and Redis on port `6379`.

### Terminal 2 — Backend REST API
```bash
cd backend
npm install
npx prisma generate
npx prisma db push
npm run dev
```
> Express REST API listening on `http://localhost:5000` (does not start worker).

### Terminal 3 — Dedicated BullMQ Email Worker
```bash
cd backend
npm run worker
```
> Dedicated BullMQ consumer listening on `email-sending` queue with `5` concurrent execution slots.

### Terminal 4 — Frontend Dashboard
```bash
cd frontend
npm install
npm run dev
```
> React + Vite UI running on `http://localhost:5173`.

---

## ☁️ Render Deployment Guide (Free Tier)

Frontend, API, worker and Redis are defined in [`render.yaml`](render.yaml) and run on Render's free tier. PostgreSQL is a free Supabase project:

| Service | Render type | URL |
| :--- | :--- | :--- |
| `outbox-scheduler-web` | Static site (React/Vite) | `https://outbox-scheduler-web.onrender.com` |
| `outbox-scheduler-api` | Web service (Express API + BullMQ worker in one process) | `https://outbox-scheduler-api-oj4g.onrender.com` |
| `outbox-scheduler-redis` | Key Value (Redis, `noeviction`) | internal |
| `outbox-email-scheduler` (Supabase) | PostgreSQL | Session pooler, port 5432 |

### Deploy
1. Open **https://render.com/deploy?repo=https://github.com/chakradhar91085/outbox-email-scheduler** (or Dashboard → **New → Blueprint** → pick this repo).
2. Fill in the secret values when prompted: `DATABASE_URL` (Supabase Session pooler string), `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `RESEND_API_KEY`, `VITE_CLERK_PUBLISHABLE_KEY`.
3. Click **Apply**. Prisma migrations run automatically on each API start (`prisma migrate deploy`).

### Free-tier notes
- **Email**: free web services block outbound SMTP, so production uses `EMAIL_PROVIDER=resend` (HTTPS API). Without a verified domain, Resend only delivers to your own Resend account email.
- **Worker**: free tier has no background workers, so `RUN_WORKER_IN_API=true` starts the BullMQ worker inside the API process. Locally, `npm run worker` still runs it separately.
- **Sleep**: free web services sleep after 15 min idle; `.github/workflows/keep-alive.yml` pings `/health/db` every 10 min so scheduled jobs fire on time and the database stays awake.
- **Database**: free Render PostgreSQL expires 30 days after creation, so the database lives on Supabase's free plan instead. Supabase pauses free projects after a week without activity; the keep-alive ping prevents that.
- **Service names**: if Render assigns a suffixed URL (name taken), update `FRONTEND_URL` / `VITE_API_URL` in the dashboard and the keep-alive URL.

---

## 📹 Demo Instructions

Follow these steps to record the assignment demo video:

1. **Sign In**: Navigate to `http://localhost:5173`, click **Start Free Trial** / **Sign In**, and sign in via Google OAuth with Clerk.
2. **Create Scheduled Campaign**:
   - Go to **Schedule Campaign**.
   - Paste 3–5 recipient emails (or upload a CSV).
   - Set a start time (or click **+30s** / **+1m**) with a **5-second stagger delay**.
   - Click **Schedule Campaign**.
3. **Demonstrate Scheduled State**:
   - The UI automatically opens the Campaign Audit & Timeline modal and initiates live 2-second polling.
   - Show all emails in `PENDING` status with their exact chronological scheduled timestamps.
4. **Demonstrate Restart Persistence**:
   - In Terminal 3, stop the worker daemon (`Ctrl + C`).
   - Show that the API server and Redis remain healthy while the worker is offline.
   - Wait until the scheduled start time is reached.
   - Restart the worker daemon (`npm run worker`).
   - Observe that the worker immediately resumes, processes the due jobs, and dispatches them sequentially with the 5s delay without creating duplicates.
5. **Demonstrate Sent State & Previews**:
   - Show the dashboard updating live via 2s polling as emails move from `PENDING` $\rightarrow$ `PROCESSING` $\rightarrow$ `SENT`.
   - Click an Ethereal preview link in the Delivery Logs table to view the rendered HTML email in Ethereal's web viewer.
6. **Bonus (Rate Limiting Demonstration)**:
   - Create a campaign with an hourly limit of `2` emails/hr for a specific sender.
   - Observe that the first 2 emails send immediately, and subsequent emails are automatically rescheduled to the next hourly window without failing.

---

## 🎥 Demo Video

> **Demo video**: To be added before final submission.

---

## 💡 Architecture & Key Design Decisions

1. **Deterministic Stagger Scheduling**: Scheduled timestamps are computed as $T_{\text{effective}} + i \times \text{delayMs}$. If a requested start time is in the past, $T_{\text{effective}}$ is anchored to `Date.now()` so stagger spacing between recipients is always preserved.
2. **Dedicated Worker Daemon**: Decoupled from the Express REST API into a separate process (`npm run worker`) so that heavy SMTP network I/O never degrades API responsiveness.
3. **Smart 2-Second Live Polling**: The UI polls every 2 seconds with in-flight request guarding (preventing overlapping fetches) and automatically terminates polling when all emails reach terminal states (`SENT` / `FAILED`).
4. **Ethereal Test SMTP**: Used for safe email testing and preview URL generation without spamming real inboxes.
5. **Idempotency & Deduplication**: Each BullMQ job is keyed with `jobId: email.id`. In the worker, emails already marked `SENT` in PostgreSQL are safely skipped, preventing duplicate deliveries during retries or restarts.

---

## 👤 Author & Submission Details

- **Candidate**: Chakradhar Reddy
- **Repository**: [https://github.com/chakradhar91085/outbox-email-scheduler](https://github.com/chakradhar91085/outbox-email-scheduler) (Private)
- **Collaborators Invited**: `Mitrajit`, `Yadav036`
- **Target Company**: ReachInbox.ai / Outbox Labs
