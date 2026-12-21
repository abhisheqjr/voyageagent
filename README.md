# VoyageAgent — AI-Powered Travel Planner

An intelligent, agentic travel planning application that uses **LLM-powered conversational AI** to build personalized travel itineraries with **real-time data** from flights, hotels, restaurants, and attractions.

Built with **Flask**, **LangChain/LangGraph**, **Gemini Flash + Groq LLM** (dual-model architecture), and **SerpAPI** — containerized with **Docker** and automated with **GitHub Actions CI/CD**.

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
         +----------+ +----------+ +----------+ +------------+
         | Gemini   | | Groq API | | SerpAPI  | | Supabase   |
         | (Itin.)  | | (Chat)   | | (Search) | | (DB)       |
         +----------+ +----------+ +----------+ +------------+
```

**How it works:**
1. User chats naturally — "Plan a 3-day trip to Goa"
2. LangGraph agent (Groq Qwen 3) extracts trip details (destination, dates, budget, interests)
3. SerpAPI fetches real-time flights, hotels, restaurants, and attractions — all in parallel
4. Gemini Flash generates the day-by-day itinerary in parallel chunks (Groq as fallback)
5. Frontend renders the itinerary with interactive cards, timeline, and PDF export
6. All prices displayed in USD ($) for international users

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

## AI Agent Architecture (Deep Dive)

The agent uses a **two-phase agentic design** — Phase 1 gathers information conversationally, Phase 2 executes a deterministic tool pipeline.

### Phase 1: Conversational Info-Gathering

```
User Message
     |
     v
+----------------------------+
|  LangChain ChatGroq        |
|  (with TripDetails tool)   |
|  System prompt: gather 7   |
|  fields via conversation   |
+-------------+--------------+
              |
         +----+----+
         |         |
   Still missing   All 7 fields
   fields? Ask     collected?
   follow-up       Call TripDetails
         |         structured output
         v              |
   Return text          v
   to user        Return gathered_info
                  → show Confirmation Card
```

**How it works (`run_agent` in `app.py`):**
1. The system prompt instructs the LLM to gather 7 required fields: origin, destination, duration_days, budget, interests, travel_dates, travelers
2. `ChatGroq` is bound with a `TripDetails` Pydantic tool — when the LLM has all 7 fields, it calls this tool via LangChain's structured output
3. The LLM never sees any SerpAPI tools in Phase 1 — it cannot hallucinate flight data or hotel prices
4. Budget is classified into tiers (low/mid/luxury) using a secondary LLM call (`_classify_budget_tier`)
5. Interests are enhanced with a brief AI interpretation for the planning phase
6. Date validation rejects past dates and catches duration/date mismatches

**Key design decision:** Separating gathering from planning prevents the LLM from skipping ahead and fabricating data before tools are called.

**Retry Logic for Malformed Tool Calls:**
The Qwen model occasionally generates malformed tool calls (e.g., calling `Trip trends` instead of `TripDetails`, or using wrong XML parameter format). The system handles this with:
1. **Up to 3 automatic retries** — when a `tool_use_failed` error is caught, corrective messages are injected into the conversation asking the LLM to use the correct `TripDetails` tool with all required fields
2. **Specific error messages** — instead of a generic "server busy" message, users see:
   - "Groq rate limit reached" for 429 errors (with wait suggestion)
   - "AI generated a malformed response" for tool validation failures (with retry suggestion)
   - "Groq servers busy" only for actual server-side errors

### Phase 2: Deterministic Tool Pipeline (LangGraph StateGraph)

```
START
  |
  v
+-------------------------------------------------------+
|              ALL DATA (parallel)                      |
|                                                       |
|  Thread 1: Feasibility → Transport                    |
|            (flights, trains, buses, ferry in parallel) |
|  Thread 2: Accommodations (Google Hotels)             |
|  Thread 3: Restaurants (Google Maps)                  |
|  Thread 4: Attractions (Google Maps)                  |
+-------------------------------------------------------+
  |
  v
+-------------------------------------------------------+
|  Itinerary Generation (Gemini Flash, Groq fallback)   |
|  10-day chunks, 2 parallel via ThreadPoolExecutor     |
|  Validation: exactly 1..N days, retry missing days    |
+-------------------------------------------------------+
  |
  v
 END → Return to frontend
```

**How it works (`run_phase_2` in `app.py`):**
1. `StateGraph` from LangGraph defines 2 nodes: `all_data` (parallel fetch) → `itinerary` (chunked generation)
2. `all_data` uses `ThreadPoolExecutor(max_workers=4)` to run feasibility+transport, stays, food, and attractions simultaneously
3. Transport sub-queries (outbound flights, return flights, trains, buses, ferry) also run in parallel within their thread
4. `node_itinerary` generates the plan in 10-day chunks using **Gemini Flash** (primary) with **Groq** as fallback, 2 chunks in parallel
5. After merging, validation ensures days 1..N are present — missing days are regenerated (up to 3 retries)
6. The pipeline is **deterministic** — the same inputs always trigger the same tool sequence, unlike a ReAct agent

**Why StateGraph instead of ReAct:**
- ReAct agents can skip tools, call them in wrong order, or loop endlessly
- StateGraph guarantees all data sources are queried every time
- More predictable, debuggable, and cost-efficient (fewer LLM reasoning tokens)

**Dual-Model Architecture:**
- **Gemini 3.5 Flash Lite** — primary itinerary generator (fast, generous free tier, no OTPM bottleneck)
- **Groq Qwen 3 (27B)** — Phase 1 conversational agent + fallback itinerary generator
- Auto-fallback: Gemini (4 retries with backoff) → Groq (3 retries with rate limit handling)
- 30-day trip generates in ~3 minutes (down from ~15 minutes with Groq alone)

### SerpAPI Tool Implementations

| Tool | SerpAPI Engine | What it fetches |
|------|---------------|-----------------|
| `tool_check_route_feasibility` | `google_maps_directions` | Whether flights/trains/buses/ferries exist between two cities |
| `tool_fetch_transport_options` | `google_flights` | Real flight prices, airlines, durations, connections |
| `tool_fetch_accommodations` | `google_hotels` | Hotel names, prices per night, ratings, amenities |
| `tool_fetch_restaurants` | `google_maps` | Restaurant names, ratings, cuisine types, addresses |
| `tool_fetch_attractions` | `google_maps` | Tourist spots, ratings, entry fees, descriptions |
| `tool_search_travel_info` | `google` | Visa info, weather, local customs, currency |
| `tool_generate_detailed_plan` | Gemini Flash + Groq fallback | Day-by-day itinerary in parallel 10-day chunks |

**IATA Resolver (`_resolve_iata`):** Converts city names to airport codes. Uses a 50+ city lookup table first, then falls back to a SerpAPI Google search with regex extraction from snippets. Handles metropolitan codes (NYC→JFK, LON→LHR) via `METRO_TO_AIRPORT` mapping.

**Multi-City Destination Parsing (`_extract_first_city`):** When the LLM sends compound destinations like `"USA (New York, Washington D.C., San Francisco)"`, the resolver extracts the first city (`"New York"`) using regex before IATA lookup. This runs in `_resolve_iata`, `tool_check_route_feasibility`, and `tool_fetch_transport_options` — without it, all transport searches would fail for multi-city trips.

**Currency:** All SerpAPI queries (Google Flights, Google Hotels) use `currency: USD` and `gl: us`, so prices are returned in US Dollars ($). Flight prices are formatted with the $ symbol and comma separators (e.g., `$1,450`). Budget estimation prompts also use USD amounts.

### Agent Memory & Context Management

```
User sends message
     |
     v
+---------------------------+
| Sliding Window Buffer     |  ← Last 20 messages from chat history
| (k=10 turns = 20 msgs)   |
+---------------------------+
     +
+---------------------------+
| Background LLM Summary    |  ← Groq generates 50-word summary
| (stored in Supabase)      |     of full conversation history
+---------------------------+
     |
     v
Combined context sent to LLM
```

- **Sliding window:** Only the last 20 messages are sent to Groq, keeping the prompt within token limits
- **Background summarization:** A separate thread (`update_chat_metadata`) runs after each response — queries the last 10 messages from Supabase, asks Groq to generate a title + summary, and saves it back
- **Summary injection:** On the next user message, the saved summary is injected into the system prompt so the LLM remembers context beyond the 20-message window

---

## Backend Architecture (Deep Dive)

### NDJSON Streaming Response

The `/chat` endpoint uses **Newline-Delimited JSON (NDJSON)** streaming instead of a single JSON response:

```python
def generate():
    yield json.dumps({"type": "text", "content": "Planning your trip..."}) + "\n"
    yield json.dumps({"type": "gathered_info", "content": {...}}) + "\n"
    yield json.dumps({"type": "itinerary", "content": {...}}) + "\n"

return Response(generate(), mimetype='application/x-ndjson')
```

**Why NDJSON:**
- Phase 2 tool calls take 30-60 seconds total — NDJSON lets the frontend show progress updates as each tool completes
- The browser reads the stream with `response.body.getReader()` and processes each JSON line as it arrives
- If the connection drops mid-stream, the frontend has whatever data was already received

**Message types streamed:**
| Type | Content | When |
|------|---------|------|
| `text` | Display message | Every response |
| `gathered_info` | Trip details object | Phase 1 completion |
| `itinerary` | Full travel plan JSON | Phase 2 completion |
| `tool_call` | Tool name + args | During Phase 2 |
| `assistant_message` | Message to save to history | Every response |

### Session & Chat Persistence

```
Supabase Tables:
+------------------+     +------------------+
| users            |     | chat_sessions    |
|------------------|     |------------------|
| id (UUID, PK)    |<----| user_id (FK)     |
| username         |     | id (UUID, PK)    |
| email (unique)   |     | title            |
| password_hash    |     | summary          |
| created_at       |     | travel_plan      |
+------------------+     | gathered_info    |
                         | created_at       |
                         +--------+---------+
                                  |
                         +--------+---------+
                         | messages         |
                         |------------------|
                         | id (UUID, PK)    |
                         | session_id (FK)  |
                         | role (user/bot)  |
                         | content          |
                         | created_at       |
                         +------------------+
```

- Each user can have multiple chat sessions (trip plans)
- Messages are stored per session with role and timestamp
- `travel_plan` stores the full itinerary JSON for reload
- `gathered_info` stores confirmed trip parameters

### Graceful Degradation (Offline Fallback)

```python
if SUPABASE_URL and SUPABASE_KEY:
    try:
        _sb = create_client(SUPABASE_URL, SUPABASE_KEY)
        _sb.table("users").select("id").limit(1).execute()  # Probe connection
        supabase = _sb
    except Exception:
        supabase = None  # Fall back to in-memory storage
```

When Supabase is unavailable:
- `_local_users` dict stores user accounts in memory
- `_local_sessions` dict stores chat sessions in memory
- All routes check `if supabase:` before every database call and fall back to the local dict
- The app remains fully functional — data is just not persisted across restarts

### LLM Result Compression

Groq has strict Tokens-Per-Minute (TPM) limits. The `compress_tool_result_for_llm` function reduces SerpAPI responses before sending them to the LLM:

- Flights: Keep only top 2, strip to name/price/duration
- Hotels: Keep name/price/rating/stars only
- Restaurants: Keep name/dish/rating only
- Attractions: Keep name/rating/highlights only
- General: Truncate any result over 600 characters

This prevents TPM 429 errors when the final itinerary generation prompt includes all tool results.

---

## Authentication Flow (Deep Dive)

### Registration with Email OTP

```
1. User enters email + username + password
2. POST /register/send-otp
   → Check email not already registered
   → Generate 6-digit OTP (random.randint)
   → Send styled HTML email via SMTP (Gmail)
   → Store OTP + expiry (10 min) in Flask session
3. User enters OTP from email
4. POST /register/verify-otp
   → Validate OTP matches and hasn't expired
   → Hash password with bcrypt
   → Insert user into Supabase
   → Log user in (set session cookie)
```

### Password Reset Flow

```
1. POST /forgot-password/send-otp → sends OTP to registered email
2. POST /forgot-password/verify-otp → validates OTP
3. POST /forgot-password/reset → hashes new password, updates Supabase
```

### Account Settings Update

```
1. POST /api/account/send-otp → sends OTP to verify identity
2. POST /api/account/verify-otp → validates OTP, applies username/password changes
```

**Security measures:**
- OTPs expire after 10 minutes
- Passwords are never stored in plaintext — always bcrypt-hashed
- Flask session cookies are signed with `FLASK_SECRET_KEY`
- Login errors return generic "Invalid email or password" (no user enumeration)
- Session ownership is verified on every `/chat` request

---

## Frontend Architecture (Deep Dive)

### Chat UI (`app.js`)

The frontend is a single-page application with two panels:

```
+---------------------------+--------------------------------------+
|  Left Sidebar (27%)       |  Right Panel (73%)                   |
|---------------------------|--------------------------------------|
|  VoyageAgent header       |  Empty state: "Your Travel Board"    |
|  Chat history toggle      |  After plan: Itinerary timeline      |
|  Bot welcome message      |               Hotel cards            |
|  User/bot chat bubbles    |               Restaurant cards       |
|  Confirmation card        |               Attraction cards       |
|  Chat input + send btn    |               PDF download button    |
+---------------------------+--------------------------------------+
```

**NDJSON Stream Reader:**
```javascript
const reader = response.body.getReader();
const decoder = new TextDecoder();
while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    // Parse each newline-delimited JSON chunk
    const lines = decoder.decode(value).split("\n");
    for (const line of lines) {
        const data = JSON.parse(line);
        if (data.type === "gathered_info") renderConfirmationCard(data.content);
        if (data.type === "itinerary") renderItinerary(data.content);
    }
}
```

### Confirmation Card

When the agent collects all 7 trip details, a form card renders in the chat:
- 2-column CSS grid with editable fields (origin, destination, dates, budget, interests, travelers)
- Duration auto-calculates from start/end dates
- User can edit any field before confirming
- "Confirm & Plan" triggers Phase 2; "Reject & Start Fresh" clears the session

### Itinerary Rendering

The right panel renders the Phase 2 results as:
- **Timeline board:** Day-by-day accordion with morning/lunch/afternoon/dinner/evening slots
- **Hotel cards:** Image, name, price, rating, stars, amenities, Google Maps link
- **Restaurant cards:** Image, name, rating, cuisine, famous dish, Maps link
- **Attraction cards:** Image, name, rating, highlights, entry fee, Maps link
- **Transport section:** Flight options with airlines, prices, durations, booking links

### PDF Export (`ReportLab`)

The `/download-pdf` endpoint generates a styled PDF brochure:
- Cover page with trip metadata
- Day-by-day itinerary with time slots
- Hotel, restaurant, and attraction summaries
- Generated server-side with ReportLab's Platypus layout engine

---

## Tech Stack

| Layer        | Technology                              | Purpose                            |
|--------------|-----------------------------------------|------------------------------------|
| **Frontend** | HTML, CSS, JavaScript                   | Dark-themed responsive dashboard   |
| **Backend**  | Flask (Python)                          | REST API + NDJSON streaming        |
| **AI/LLM**   | Gemini Flash + Groq Qwen 3 + LangChain | Dual-model: itinerary + chat agent |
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

### 5. Password Hashing (bcrypt)

**Why:** Storing passwords in plaintext is a critical security vulnerability. If the database is breached, every user's password is exposed. bcrypt is an adaptive hashing algorithm designed specifically for passwords — it is intentionally slow and resistant to brute-force and rainbow table attacks.

**Implementation:**
- Each password is hashed with **bcrypt** using an automatically generated salt and configurable work factor
- `hash_password(plain)` — generates a bcrypt hash with a random salt
- `verify_password(plain, stored)` — securely compares the plaintext against the stored bcrypt hash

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
| **Password Security**      | bcrypt adaptive hashing for all stored passwords      |
| **Dual-Model Failover**    | Gemini primary → Groq fallback with adaptive retries  |
| **Parallel Processing**    | ThreadPoolExecutor for concurrent API calls and chunks|
| **N/A Data Filtering**     | Backend + frontend filter out unavailable services    |
| **Error Resilience**       | LLM retry logic (4 Gemini + 3 Groq attempts)         |
| **Input Parsing**          | Multi-city destination extraction for IATA resolution |
| **Localization**           | USD currency for flights, hotels, and budget prompts  |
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

| Method | Endpoint                        | Description                    | Auth |
|--------|---------------------------------|--------------------------------|------|
| GET    | `/`                             | Main dashboard                 | Yes  |
| GET    | `/login`                        | Login page                     | No   |
| POST   | `/login`                        | Authenticate user              | No   |
| POST   | `/register/send-otp`            | Send registration OTP email    | No   |
| POST   | `/register/verify-otp`          | Verify OTP and create account  | No   |
| POST   | `/forgot-password/send-otp`     | Send password reset OTP        | No   |
| POST   | `/forgot-password/verify-otp`   | Verify reset OTP               | No   |
| POST   | `/forgot-password/reset`        | Set new password               | No   |
| GET    | `/api/account/details`          | Get current user info          | Yes  |
| POST   | `/api/account/send-otp`         | Send OTP for account changes   | Yes  |
| POST   | `/api/account/verify-otp`       | Verify OTP and apply changes   | Yes  |
| GET    | `/logout`                       | End session                    | Yes  |
| POST   | `/chat`                         | Send message to AI agent       | Yes  |
| GET    | `/api/sessions`                 | List user's chat sessions      | Yes  |
| POST   | `/api/sessions`                 | Create new chat session         | Yes  |
| DELETE | `/api/sessions/<id>`            | Delete a chat session          | Yes  |
| GET    | `/api/sessions/<id>/messages`   | Get session message history    | Yes  |
| POST   | `/download-pdf`                 | Generate PDF itinerary         | Yes  |
| GET    | `/health`                       | Service health check           | No   |

---

## Deployment

This project supports multiple deployment targets:

- **Docker + Nginx** — `docker-compose up --build` (production-ready)
- **Vercel** — Configured via `vercel.json` for serverless deployment
- **Any VM/Cloud** — Pull the Docker image, inject `.env`, run with Compose
