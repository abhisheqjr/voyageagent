# VoyageAgent — AI-Powered Travel Planner

An intelligent, agentic travel planning application that uses **LLM-powered conversational AI** to build personalized travel itineraries with **real-time data** from flights, hotels, restaurants, and attractions.

Built with **Flask**, **LangChain/LangGraph**, **Groq LLM**, and **SerpAPI** — containerized with **Docker** and automated with **GitHub Actions CI/CD**.

---

## Architecture Overview

```
User (Browser)
     |
     v
+-----------+       +----------------+
|  Nginx    |------>|  Flask App     |
|  (Proxy)  |       |  (app.py)      |
+-----------+       +-------+--------+
                            |
               +------------+------------+
               v            v            v
         +----------+ +----------+ +----------+
         | Groq API | | SerpAPI  | | Supabase |
         | (LLM)    | | (Search) | | (DB)     |
         +----------+ +----------+ +----------+
```

**How it works:**
1. User chats naturally — "Plan a 3-day trip to Goa"
2. LangGraph agent extracts trip details (destination, dates, budget, interests)
3. SerpAPI fetches real-time flights, hotels, restaurants, and attractions
4. Groq LLM synthesizes everything into a structured day-by-day itinerary
5. Frontend renders the itinerary with interactive cards, timeline, and PDF export

---

## Features

- **Conversational Agentic AI:** Chat-based interface powered by LangGraph and Groq that dynamically gathers your destination, budget, trip duration, and interests.
- **Agent Memory:** Sliding conversation window (last 20 messages) plus background LLM summarization saved to Supabase for long-term memory.
- **Real-Time Search:** SerpAPI queries for live flights, hotel prices, restaurant ratings, and attraction details.
- **Day-by-Day Timelines:** Hour-by-hour schedules covering morning, lunch, afternoon, dinner, and evening.
- **PDF Export:** Downloadable styled PDF itinerary generated with ReportLab.
- **Secure Auth:** Supabase-backed authentication with email OTP verification via SMTP.
- **Graceful Degradation:** App works offline with in-memory fallback if Supabase is unavailable.

---

## Tech Stack

| Layer        | Technology                              | Purpose                            |
|--------------|-----------------------------------------|------------------------------------|
| **Frontend** | HTML, CSS, JavaScript                   | Dark-themed responsive dashboard   |
| **Backend**  | Flask (Python)                          | REST API + NDJSON streaming        |
| **AI/LLM**   | Groq (Qwen 3.8-27B) + LangChain        | Conversational agent + planning    |
| **Data**     | SerpAPI (Google Search)                 | Real-time flights, hotels, food    |
| **Database** | Supabase (PostgreSQL)                   | Users, sessions, chat history      |
| **Container**| Docker + Docker Compose                 | Containerization + orchestration   |
| **Proxy**    | Nginx                                   | Reverse proxy + security headers   |
| **CI/CD**    | GitHub Actions                          | Automated lint, build, push        |

---

## DevOps Implementation

### 1. Containerization (Docker)

**Why:** Ensures the app runs identically on any machine — eliminates "works on my machine" problems.

**What was done:**
- **Multi-stage Dockerfile** — Stage 1 installs dependencies in a builder image, Stage 2 copies only the runtime into a slim Python image. This reduces the final image size significantly.
- **Non-root user** — The container runs as `appuser`, not root, following the principle of least privilege.
- **`.dockerignore`** — Prevents secrets (`.env`), git history, and cache files from being copied into the image.

**Files:** `Dockerfile`, `.dockerignore`, `docker-compose.yml`

**How to run:**
```bash
# Build and start both services
docker-compose up --build

# App available at http://localhost (port 80 via Nginx)
# Direct Flask access at http://localhost:5000
```

---

### 2. Reverse Proxy (Nginx)

**Why:** In production, you never expose a Flask dev server directly. Nginx sits in front to handle:
- **Security headers** (X-Frame-Options, X-XSS-Protection, X-Content-Type-Options)
- **Static file caching** (7-day cache for CSS/JS/images)
- **Streaming support** (proxy_buffering off for NDJSON chat responses)
- **Future SSL/TLS termination** (HTTPS)

**Files:** `nginx/default.conf`, referenced in `docker-compose.yml`

---

### 3. CI/CD Pipeline (GitHub Actions)

**Why:** Automates code quality checks, security scanning, and Docker image builds on every push — catches bugs and vulnerabilities before they reach production.

**Pipeline stages:**

```
Push to GitHub
     |
     v
+------------------+   +------------------+   +------------------+
|  1. Lint & Check  |   |  2. Gitleaks     |   |  3. pip-audit    |
|  (Flake8)        |   |  (Secret Scan)   |   |  (Dep Vuln Scan) |
+--------+---------+   +--------+---------+   +--------+---------+
         |                       |                       |
         +----------+------------+-----------+-----------+
                    v                        v
           +------------------+     +------------------+
           |  4. Docker Build  |     |                  |
           |  (tagged w/ SHA) |     |                  |
           +--------+---------+     |                  |
                    |               |                  |
           +-------+-------+       |                  |
           v               v       |                  |
+------------------+ +------------------+
|  5. Trivy Scan   | |  6. Health Test   |
|  (Image CVEs)    | |  (curl /health)   |
+------------------+ +------------------+
```

- **Gitleaks** — Scans the entire git history for accidentally committed secrets (API keys, passwords, tokens)
- **pip-audit** — Checks all Python dependencies against the OSV vulnerability database
- **Trivy** — Scans the Docker image for CRITICAL and HIGH severity CVEs in OS packages and libraries

**On tag push (v1.0.0):**
- Builds the Docker image
- Pushes to Docker Hub with version tags
- Uses GitHub Actions cache for faster builds

**Files:** `.github/workflows/ci.yml`, `.github/workflows/docker-publish.yml`

---

### 4. Health Check Endpoint

**Why:** Monitoring and orchestration tools (Kubernetes, Docker, load balancers) need a way to check if the app is alive and its dependencies are reachable.

**Endpoint:** `GET /health`

**Response (healthy — 200):**
```json
{
  "status": "healthy",
  "timestamp": "2026-12-17T10:30:00Z",
  "checks": {
    "groq": { "status": "configured" },
    "serpapi": { "status": "configured" },
    "supabase": { "status": "connected" }
  }
}
```

**Response (degraded — 503):**
```json
{
  "status": "degraded",
  "timestamp": "2026-12-17T10:30:00Z",
  "checks": {
    "groq": { "status": "missing" },
    "serpapi": { "status": "configured" },
    "supabase": { "status": "unreachable" }
  }
}
```

- Used by Docker Compose's `healthcheck` directive to auto-restart unhealthy containers.

---

### 5. Salted Password Hashing

**Why:** Storing passwords in plaintext is a critical security vulnerability. If the database is breached, every user's password is exposed. Hashing with a unique salt per password prevents rainbow table attacks and ensures identical passwords produce different hashes.

**Implementation:**
- Each password is hashed with **SHA-256** using a cryptographically random 16-byte salt
- Stored format: `{salt}${hash}` — the salt is stored alongside the hash
- `hash_password(plain)` — generates a random salt and returns `salt$hash`
- `verify_password(plain, stored)` — extracts the salt, re-hashes, and compares
- Backward-compatible: if old plaintext passwords exist (no `$` separator), falls back to direct comparison

**Where it's used:** Registration, login, password reset, account settings update — every path that touches passwords.

---

### 6. Environment & Secrets Management

**Why:** API keys and credentials must never be hardcoded or committed to version control. The [12-Factor App](https://12factor.net/config) methodology says configuration should come from the environment.

**What was done:**
- **`.env`** — Contains real secrets, listed in `.gitignore` (never committed)
- **`.env.example`** — Template with placeholder values so new developers know what to configure
- **`docker-compose.yml`** — Uses `env_file: .env` to inject secrets into the container at runtime
- **GitHub Actions** — Uses `${{ secrets.* }}` for Docker Hub credentials

---

## Key DevOps Concepts Demonstrated

| Concept                    | Implementation                                        |
|----------------------------|-------------------------------------------------------|
| **Containerization**       | Multi-stage Dockerfile, non-root user, .dockerignore  |
| **WSGI Server**            | Gunicorn (production) instead of Flask dev server     |
| **Container Orchestration**| Docker Compose with health checks and networking      |
| **Reverse Proxy**          | Nginx with security headers, caching, streaming       |
| **CI/CD**                  | GitHub Actions — lint, build, scan, test, publish     |
| **Secret Scanning**        | Gitleaks — scans git history for leaked credentials   |
| **Dependency Scanning**    | pip-audit — checks Python packages for known CVEs     |
| **Image Scanning**         | Trivy — scans Docker image for OS/library vulnerabilities |
| **Health Monitoring**      | `/health` endpoint with dependency checks             |
| **Secrets Management**     | .env files, .gitignore, GitHub Secrets                |
| **Password Security**      | SHA-256 salted hashing for all stored passwords       |
| **12-Factor App**          | Config from environment, stateless processes          |
| **Infrastructure as Code** | docker-compose.yml, nginx config, CI YAML             |

---

## Project Structure

```
TRAVEL PLANNER/
├── .github/
│   └── workflows/
│       ├── ci.yml                  # CI pipeline (lint -> build -> test)
│       └── docker-publish.yml      # Push Docker image to Docker Hub
├── nginx/
│   └── default.conf                # Nginx reverse proxy config
├── static/
│   ├── css/style.css               # Dark-themed UI stylesheet
│   └── js/app.js                   # Frontend chat + itinerary rendering
├── templates/
│   ├── index.html                  # Main dashboard template
│   └── login.html                  # Authentication page
├── .dockerignore                   # Files excluded from Docker build
├── .env                            # Secrets (git-ignored)
├── .env.example                    # Template for environment variables
├── .gitignore                      # Files excluded from git
├── app.py                          # Flask backend (routes, AI agent, APIs)
├── docker-compose.yml              # Multi-container orchestration
├── Dockerfile                      # Multi-stage container build
├── requirements.txt                # Python dependencies
├── supabase_schema.sql             # Database schema
└── README.md                       # This file
```

---

## Getting Started

### Option 1: Run locally (development)

```bash
# 1. Clone the repository
git clone https://github.com/your-username/voyageagent.git
cd voyageagent

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env with your real API keys

# 5. Run the app
python app.py
# Open http://localhost:5000
```

### Option 2: Run with Docker (production-like)

```bash
# 1. Configure environment
cp .env.example .env
# Edit .env with your real API keys

# 2. Build and start
docker-compose up --build

# App at http://localhost (Nginx)
# Direct at http://localhost:5000 (Flask)
# Health at http://localhost/health
```

---

## API Endpoints

| Method | Endpoint                        | Description                    |
|--------|---------------------------------|--------------------------------|
| GET    | `/`                             | Main dashboard (requires auth) |
| GET    | `/login`                        | Login page                     |
| POST   | `/login`                        | Authenticate user              |
| POST   | `/chat`                         | Send message to AI agent       |
| GET    | `/health`                       | Service health check           |
| GET    | `/api/sessions`                 | List chat sessions             |
| POST   | `/api/sessions`                 | Create new session             |
| DELETE | `/api/sessions/<id>`            | Delete a session               |
| GET    | `/api/sessions/<id>/messages`   | Get session messages           |
| POST   | `/api/download-brochure`        | Generate PDF itinerary         |

---

## Deployment

This project supports multiple deployment targets:

- **Docker + Nginx** — `docker-compose up --build` (production-ready)
- **Vercel** — Configured via `vercel.json` for serverless deployment
- **Any VM/Cloud** — Pull the Docker image, inject `.env`, run with Compose
