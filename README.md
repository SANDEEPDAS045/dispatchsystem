<div align="center">

# ⚡ RoutePulse

**Real-time graph routing, atomic fleet dispatch, and live WebSocket GPS telemetry.**

[![Django](https://img.shields.io/badge/Django-6.0-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.17-A30000?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Celery](https://img.shields.io/badge/Celery-5.6-37814A?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![Redis](https://img.shields.io/badge/Redis-8.0-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)

[Quick Start](#-interactive-quick-start) · [Architecture](#-system-architecture) · [Dispatch Flow](#-how-dispatch-works) · [API Playground](#-interactive-api-playground) · [Project Map](#-project-map) · [Self-Check Quiz](#-test-your-understanding)

</div>

---

**RoutePulse** is a graph-based fleet routing and dispatch platform. Agents travel across a weighted graph of nodes and directed/bidirectional edges, dispatch tasks are created between an origin and destination node, and a Celery worker runs Dijkstra's shortest-path algorithm to atomically claim and route the nearest available agent. High-frequency GPS pings land in Redis (instead of hammering the relational database) and stream live to connected dashboards over WebSockets.

> [!TIP]
> **Interactive README:** Expand any `<details>` panel below to reveal step-by-step commands, copy-paste API payloads, architecture deep dives, and a quick self-check quiz.

---

## 🧭 System Architecture

```mermaid
flowchart LR
    UI["React 19 + Vite + Reagraph<br/>(Dashboard & Live Graph)"]
    API["Django 6 + DRF + Channels<br/>(Uvicorn ASGI)"]
    DB[("PostgreSQL / SQLite<br/>Nodes, Edges, Agents, Tasks")]
    R0[("Redis DB 0<br/>Celery Broker & Results")]
    R1[("Redis DB 1<br/>Live GPS Cache (30s TTL) & Rate Limit")]
    R2[("Redis DB 2<br/>Channels Layer")]
    Worker["Celery Worker<br/>(Dijkstra + Delivery Sim)"]

    UI <-- "REST + JWT" --> API
    UI <-- "WebSocket ws/fleet/" --> API
    API <-- "select_for_update()" --> DB
    API --> R1
    API <--> R2
    API -- "enqueue dispatch_task" --> R0
    R0 --> Worker
    Worker -- "assign & complete" --> DB
    Worker -- "record_location()" --> R1
    Worker -- "broadcast gps / agent / task" --> R2
```

<details>
<summary><strong>🔍 Click to inspect the Tech Stack & Redis DB Split</strong></summary>

| Layer | Technology | Role in RoutePulse |
| :--- | :--- | :--- |
| **Backend API** | Django `6.0.6`, Django REST Framework `3.17.1` | REST endpoints for graph, agents, tasks, and GPS ingestion |
| **Async / WebSockets** | Uvicorn `0.52.4` (ASGI), Django Channels `4.3.2` | Serves HTTP + WebSocket (`/ws/fleet/`) on a single port |
| **Task Queue** | Celery `5.6.3` | Runs Dijkstra dispatch and delivery tick simulation off the request path |
| **Auth** | `djangorestframework-simplejwt` `5.5.1` | JWT access (`30m`) and refresh (`1d`) tokens |
| **Database** | PostgreSQL (`psycopg` `3.3.4`) or SQLite fallback | Relational state (`Node`, `Edge`, `Agent`, `Task`) |
| **Cache / Broker** | Redis (`redis` `8.0.1`, `django-redis`, `channels_redis`) | Split across 3 DB indices so concerns never collide |
| **Frontend** | React `19.2.7`, Vite `8.1.1`, `reagraph`, `zustand`, `axios` | Interactive graph map, live panels, automatic JWT refresh |

**Redis Database Allocation:**
- **`db 0`** — Celery broker and result backend (`CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`)
- **`db 1`** — Ephemeral live agent GPS state (`30s` TTL) & ping rate limiter (`10` pings / `10s`)
- **`db 2`** — Django Channels pub/sub layer broadcasting to `"fleet_updates"`

</details>

---

## 🚀 Interactive Quick Start

Check off each milestone as you spin up **RoutePulse** locally. No Docker required — everything runs as local processes.

### Prerequisites
- [ ] **Python 3.13+** installed
- [ ] **Node.js 18+** & `npm` installed
- [ ] **Redis** running locally on `127.0.0.1:6379`
- [ ] *(Optional)* **PostgreSQL** — if `DB_NAME` is left unset in `backend/.env`, RoutePulse automatically falls back to `backend/db.sqlite3`

<details open>
<summary><strong>Step 1 — Configure & Install Backend</strong></summary>

Choose your shell below:

**macOS / Linux (`bash` / `zsh`)**
```bash
cd backend
cp .env.example .env
# Generate a secret key and paste it into DJANGO_SECRET_KEY in backend/.env:
python3 -c "from django.core.management.utils import get_random_secret_key as k; print(k())"

python3 -m venv venv
./venv/bin/pip install -r requirements.txt
./venv/bin/python manage.py migrate
./venv/bin/python manage.py createsuperuser
```

**Windows (`PowerShell`)**
```powershell
cd backend
Copy-Item .env.example .env
# Generate a secret key and paste it into DJANGO_SECRET_KEY in backend\.env:
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"

python -m venv venv
.\venv\Scripts\pip install -r requirements.txt
.\venv\Scripts\python manage.py migrate
.\venv\Scripts\python manage.py createsuperuser
```

> [!IMPORTANT]
> `DJANGO_SECRET_KEY` is **required** in `backend/.env` — Django intentionally refuses to start without it. Also, if you aren't running Postgres locally, comment out or clear `DB_NAME` in `backend/.env` to use the zero-config SQLite fallback.

</details>

<details>
<summary><strong>Step 2 — Configure & Install Frontend</strong></summary>

**macOS / Linux**
```bash
cd frontend
cp .env.example .env
npm install
```

**Windows (`PowerShell`)**
```powershell
cd frontend
Copy-Item .env.example .env
npm install
```

`frontend/.env.example` already targets `http://127.0.0.1:8000/api/` and `ws://127.0.0.1:8000/ws/fleet/`.

</details>

<details>
<summary><strong>Step 3 — Launch the 4 Processes (4 Terminals)</strong></summary>

Run each process in its own terminal tab:

| Terminal | Service | Command (macOS/Linux) | Command (Windows PowerShell) |
| :---: | :--- | :--- | :--- |
| **1** | **Redis** | `redis-server` | `redis-server` |
| **2** | **Celery Worker** | `cd backend && ./venv/bin/celery -A config worker -l info` | `cd backend; .\venv\Scripts\celery -A config worker -l info` |
| **3** | **Uvicorn (ASGI)** | `cd backend && ./venv/bin/uvicorn config.asgi:application --reload` | `cd backend; .\venv\Scripts\uvicorn config.asgi:application --reload` |
| **4** | **Vite Frontend** | `cd frontend && npm run dev` | `cd frontend; npm run dev` |

Once all four are running, open **http://localhost:5173** and sign in with the superuser you created in Step 1!

> [!NOTE]
> Nodes, edges, and agents are read-only over the REST API. Create your initial graph nodes, edges, and available agents in **Django Admin** (`http://127.0.0.1:8000/admin/`) before dispatching tasks.

</details>

---

## 🔄 How Dispatch Works

Every task flows through an asynchronous, concurrency-safe pipeline from creation to simulated delivery:

```mermaid
sequenceDiagram
    autonumber
    actor Dispatcher
    participant API as Django REST API
    participant Celery as Celery Worker
    participant DB as PostgreSQL / SQLite
    participant Redis as Redis (GPS + Channels)
    participant WS as WebSocket Clients

    Dispatcher->>API: POST /api/tasks/ (origin, destination)
    API->>DB: Create Task (status = pending)
    Dispatcher->>API: POST /api/tasks/{id}/dispatch/
    API-->>Dispatcher: 202 Accepted {celery_task_id, status: "queued"}
    API->>Celery: Enqueue dispatch_task(task_id)

    Celery->>DB: Load Edges -> build_adjacency()
    Note over Celery: Run reverse-graph Dijkstra from origin<br/>to score all "available" agents
    Celery->>DB: Transaction: select_for_update() on Agent & Task
    DB-->>Celery: Agent = busy, Task = assigned (+ pickup/delivery ETAs)
    Celery->>Redis: Broadcast "task" & "agent" events
    Redis-->>WS: Live update pushed to dashboards

    Celery->>Celery: Countdown DELIVERY_START_DELAY_SECONDS (default 3s)
    Celery->>DB: mark_delivery_started() -> status = in_progress
    loop Every DELIVERY_TICK_SECONDS (default 1.0s)
        Celery->>Redis: record_location(agent_id, lat, lng)
        Redis-->>WS: Broadcast "gps" tick
    end
    Celery->>DB: complete_delivery() -> Task completed, Agent available at destination
    Celery->>Redis: Broadcast final "task" & "agent" events
```

<details>
<summary><strong>⚙️ Under the Hood: Concurrency, Reverse Dijkstra & Simulation Tuning</strong></summary>

1. **Why reverse-graph Dijkstra?**
   Instead of running Dijkstra once per idle agent, `travel_times_to(origin_node_id)` reverses the adjacency list (`reverse_adjacency`) and runs a **single** Dijkstra pass backward from the pickup node. Every reachable `available` agent's travel cost is then an `O(1)` dictionary lookup.
2. **Race-free assignment with `select_for_update()`**
   `assign_task_to_agent()` in `backend/apps/tasks/services.py` wraps both the `Agent` and `Task` rows in `transaction.atomic()` with `select_for_update()`. Two simultaneous dispatch requests cannot double-book the same agent or double-assign the same task.
   *(Note: SQLite silently ignores `select_for_update()`, though RoutePulse configures SQLite with `IMMEDIATE` transactions and a `20s` timeout for local dev. Use PostgreSQL for true row-level locking.)*
3. **Simulation speed controls (`backend/.env`)**
   - `DELIVERY_START_DELAY_SECONDS=3` — pause between assignment and departure
   - `DELIVERY_TICK_SECONDS=1.0` — real-time seconds between GPS ticks
   - `DELIVERY_MINUTES_PER_STEP=1.0` — simulated travel minutes per interpolated waypoint (default = `60x` speed)

</details>

---

## 🧪 Interactive API Playground

All endpoints except GPS ingestion and WebSocket streaming require `Authorization: Bearer <access_token>`. Expand each section to test the live API with `curl`.

<details>
<summary><strong>1. Authenticate (Obtain & Refresh JWT)</strong></summary>

```bash
# Obtain access (30m) and refresh (1d) tokens
curl -X POST http://127.0.0.1:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-password"}'
```
Response:
```json
{
  "access": "<ACCESS_TOKEN>",
  "refresh": "<REFRESH_TOKEN>"
}
```
```bash
# Refresh an expired access token
curl -X POST http://127.0.0.1:8000/api/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "<REFRESH_TOKEN>"}'
```

</details>

<details>
<summary><strong>2. Inspect Graph & Fleet State (Read-Only)</strong></summary>

```bash
# List graph nodes & edges
curl http://127.0.0.1:8000/api/nodes/ -H "Authorization: Bearer <ACCESS_TOKEN>"
curl http://127.0.0.1:8000/api/edges/ -H "Authorization: Bearer <ACCESS_TOKEN>"

# List agents (includes live_location merged from Redis DB 1)
curl http://127.0.0.1:8000/api/agents/ -H "Authorization: Bearer <ACCESS_TOKEN>"
```

</details>

<details>
<summary><strong>3. Create & Dispatch a Task</strong></summary>

```bash
# Create a task between node 1 and node 5
curl -X POST http://127.0.0.1:8000/api/tasks/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"origin_node_fk": 1, "destination_node_fk": 5}'

# Enqueue Dijkstra dispatch on Celery (returns 202 Accepted)
curl -X POST http://127.0.0.1:8000/api/tasks/1/dispatch/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
Dispatch response:
```json
{
  "task_id": 1,
  "celery_task_id": "c9f7b1a0-...",
  "status": "queued"
}
```

</details>

<details>
<summary><strong>4. Simulate a Device GPS Ping (Open Endpoint, Rate-Limited)</strong></summary>

```bash
# Send a live GPS coordinate for agent 1 (max 10 pings per 10s, 30s Redis TTL)
curl -X POST http://127.0.0.1:8000/api/agents/1/location/ \
  -H "Content-Type: application/json" \
  -d '{"lat": 37.7749, "lng": -122.4194}'
```

Exceeding `GPS_RATE_LIMIT_MAX` (default `10`) within `GPS_RATE_LIMIT_WINDOW` (default `10s`) returns `429 Too Many Requests`.

</details>

<details>
<summary><strong>5. Watch Live WebSocket Events (<code>ws://127.0.0.1:8000/ws/fleet/</code>)</strong></summary>

Every event pushed over the `"fleet_updates"` channel includes a `kind` discriminator:
- `"gps"` — live latitude/longitude tick from `record_location()`
- `"agent"` — agent status or current node transitions (`available` ↔ `busy`)
- `"task"` — task lifecycle updates (`pending` → `assigned` → `in_progress` → `completed`)

</details>

---

## 🗺️ Project Map

<details>
<summary><strong>📂 Click to browse Backend & Frontend module layout</strong></summary>

```text
routepulse/
├── backend/
│   ├── config/
│   │   ├── settings/{base,development}.py   # Env config, JWT, Redis, DB fallback
│   │   ├── asgi.py                         # ProtocolTypeRouter: HTTP + WebSocket
│   │   ├── celery.py                       # Celery app setup
│   │   └── urls.py                         # /admin/, /api/*, /api/token/*
│   ├── apps/
│   │   ├── graph/      # Node, Edge models + build_adjacency() / reverse_adjacency()
│   │   ├── agents/     # Agent model + Redis live GPS cache & rate limiting
│   │   ├── tasks/      # Task model + select_for_update() atomic state transitions
│   │   └── routing/    # Dijkstra (algorithms.py), dispatch logic, Celery simulation tasks
│   └── consumers/
│       ├── location_consumer.py            # AsyncWebsocketConsumer -> "fleet_updates"
│       └── broadcast.py                    # send_fleet_event(kind, payload)
└── frontend/
    └── src/
        ├── App.jsx                         # Auth gate: Dashboard vs LoginPage
        ├── Dashboard.jsx                   # Main workspace & data bootstrap
        ├── lib/
        │   ├── config.js                   # Typed VITE_* environment variables
        │   ├── tokenStorage.js             # localStorage JWT persistence + listeners
        │   ├── apiClient.js                # Shared Axios client w/ auto 401 token refresh
        │   └── apiError.js                 # DRF error formatter
        └── features/                       # Feature slices (*.api.js / *.hooks.js / *.jsx)
            ├── auth/                       # Login flow
            ├── graph/                      # Reagraph interactive network canvas
            ├── agents/                     # Live agent roster & GPS status
            ├── tasks/                      # Task creation, dispatch & ETA tracking
            └── fleet/                      # WebSocket connection & reconnect hooks
```

</details>

---

## 🎯 Test Your Understanding

Think you've got the architecture down? Click each question to check your answer:

<details>
<summary><strong>Q1: Why does RoutePulse reverse the graph edges before finding the nearest agent?</strong></summary>

Because running Dijkstra *from* the task's `origin_node_fk` on the **reversed** graph (`reverse_adjacency`) computes the shortest travel time *to* the pickup point from **every** node in one pass — avoiding a separate Dijkstra run per available agent.

</details>

<details>
<summary><strong>Q2: What happens if two dispatch requests race for the last available agent?</strong></summary>

`assign_task_to_agent()` locks both the `Agent` and `Task` rows using `select_for_update()` inside `transaction.atomic()`. Only the first transaction sees `agent.status == "available"` and `task.status == "pending"`; the second raises `DispatchError` and exits cleanly without double-booking. *(Requires PostgreSQL for real row locks.)*

</details>

<details>
<summary><strong>Q3: Why don't GPS pings get written to PostgreSQL?</strong></summary>

High-frequency telemetry changes every second and only matters while fresh. Writing pings to **Redis DB 1** with a `30s` TTL (`GPS_STATE_TTL_SECONDS`) avoids relational write amplification while keeping `GET /api/agents/` and WebSocket broadcasts fast.

</details>

---

## ⚠️ Known Limitations

- **Unauthenticated GPS & WebSocket endpoints:** `POST /api/agents/{id}/location/` and `ws://127.0.0.1:8000/ws/fleet/` are currently `AllowAny` and do not verify that `agent_id` exists in the database — intended for device-level API-key auth in a future iteration.
- **No self-service registration:** Operator accounts are provisioned via `manage.py createsuperuser` or Django Admin (`/admin/`).
- **SQLite locking caveat:** SQLite is convenient for local setup when `DB_NAME` is unset, but ignores `select_for_update()`; use PostgreSQL for concurrent dispatch testing.
