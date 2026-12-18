<div align="center">

# RoutePulse

**Graph-Based Fleet Routing, Atomic Task Dispatch, and Real-Time WebSocket Telemetry**

[![Django](https://img.shields.io/badge/Django-6.0-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.17-A30000?style=flat-square&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Celery](https://img.shields.io/badge/Celery-5.6-37814A?style=flat-square&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![Redis](https://img.shields.io/badge/Redis-8.0-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)

[Architecture](#system-architecture) | [Quick Start](#setup-and-execution) | [Dispatch Lifecycle](#dispatch-lifecycle) | [API Reference](#api-reference) | [Repository Structure](#repository-structure) | [Architecture Review](#architecture-review)

</div>

---

**RoutePulse** is a distributed fleet routing and dispatch platform. Agents operate across a weighted graph of nodes and directed or bidirectional edges. Dispatch requests specify an origin and destination node, and an asynchronous Celery worker executes Dijkstra's shortest-path algorithm to atomically claim and route the nearest available agent. High-frequency GPS telemetry is written to Redis rather than the relational database and broadcast to connected clients via WebSockets.

> [!NOTE]
> Expand any collapsible section below to inspect environment-specific setup instructions, concurrency internals, executable API examples, and architectural verification notes.

---

## System Architecture

```mermaid
flowchart LR
    UI["React 19 + Vite + Reagraph<br/>(Dashboard and Graph Visualization)"]
    API["Django 6 + DRF + Channels<br/>(Uvicorn ASGI Server)"]
    DB[("PostgreSQL / SQLite<br/>Nodes, Edges, Agents, Tasks")]
    R0[("Redis DB 0<br/>Celery Broker and Result Backend")]
    R1[("Redis DB 1<br/>Live GPS Cache (30s TTL) and Rate Limiter")]
    R2[("Redis DB 2<br/>Channels Pub/Sub Layer")]
    Worker["Celery Worker<br/>(Dijkstra Routing and Delivery Simulation)"]

    UI <-- "REST + JWT" --> API
    UI <-- "WebSocket (/ws/fleet/)" --> API
    API <-- "select_for_update()" --> DB
    API --> R1
    API <--> R2
    API -- "Enqueue dispatch_task" --> R0
    R0 --> Worker
    Worker -- "Atomic state transitions" --> DB
    Worker -- "record_location()" --> R1
    Worker -- "Broadcast gps / agent / task" --> R2
```

<details>
<summary><strong>Technology Stack and Redis Database Allocation</strong></summary>

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Backend API** | Django `6.0.6`, Django REST Framework `3.17.1` | REST endpoints for graph topology, agents, tasks, and GPS ingestion |
| **ASGI & WebSockets** | Uvicorn `0.52.4`, Django Channels `4.3.2` | Serves HTTP and WebSocket (`/ws/fleet/`) traffic on a single port |
| **Task Queue** | Celery `5.6.3` | Executes Dijkstra dispatch and waypoint simulation asynchronously |
| **Authentication** | `djangorestframework-simplejwt` `5.5.1` | Issues JWT access (`30m`) and refresh (`1d`) tokens |
| **Database** | PostgreSQL (`psycopg` `3.3.4`) or SQLite fallback | Persists `Node`, `Edge`, `Agent`, and `Task` records |
| **Cache & Messaging** | Redis (`redis` `8.0.1`, `django-redis`, `channels_redis`) | Segregated across three Redis DB indices by workload |
| **Frontend** | React `19.2.7`, Vite `8.1.1`, `reagraph`, `zustand`, `axios` | Graph visualization, fleet panels, and transparent JWT refresh |

**Redis Index Allocation:**
- **`db 0`** — Celery broker and result backend (`CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`)
- **`db 1`** — Ephemeral live GPS state (`30s` TTL) and per-agent rate limiter (`10` requests per `10s`)
- **`db 2`** — Django Channels layer broadcasting events to the `"fleet_updates"` group

</details>

---

## Setup and Execution

All components execute as local processes without containerization. Complete the following checklist to initialize the environment.

### Prerequisites
- [ ] **Python 3.13+** installed
- [ ] **Node.js 18+** and `npm` installed
- [ ] **Redis** server available on `127.0.0.1:6379`
- [ ] *(Optional)* **PostgreSQL** instance — if `DB_NAME` is unset in `backend/.env`, Django falls back to `backend/db.sqlite3`

<details open>
<summary><strong>Step 1: Backend Environment and Database Initialization</strong></summary>

**macOS / Linux (`bash` / `zsh`)**
```bash
cd backend
cp .env.example .env
# Generate a secret key and assign it to DJANGO_SECRET_KEY in backend/.env:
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
# Generate a secret key and assign it to DJANGO_SECRET_KEY in backend\.env:
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"

python -m venv venv
.\venv\Scripts\pip install -r requirements.txt
.\venv\Scripts\python manage.py migrate
.\venv\Scripts\python manage.py createsuperuser
```

> [!IMPORTANT]
> `DJANGO_SECRET_KEY` is mandatory in `backend/.env`; Django will refuse to start if it is omitted. If PostgreSQL is not configured locally, clear or comment out `DB_NAME` in `backend/.env` to activate the SQLite fallback.

</details>

<details>
<summary><strong>Step 2: Frontend Environment and Dependencies</strong></summary>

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

By default, `frontend/.env.example` targets `http://127.0.0.1:8000/api/` for REST requests and `ws://127.0.0.1:8000/ws/fleet/` for live telemetry.

</details>

<details>
<summary><strong>Step 3: Start Runtime Processes (Four Terminals)</strong></summary>

| Process | Service | macOS / Linux | Windows PowerShell |
| :---: | :--- | :--- | :--- |
| **1** | **Redis** | `redis-server` | `redis-server` |
| **2** | **Celery Worker** | `cd backend && ./venv/bin/celery -A config worker -l info` | `cd backend; .\venv\Scripts\celery -A config worker -l info` |
| **3** | **Uvicorn (ASGI)** | `cd backend && ./venv/bin/uvicorn config.asgi:application --reload` | `cd backend; .\venv\Scripts\uvicorn config.asgi:application --reload` |
| **4** | **Vite Dev Server** | `cd frontend && npm run dev` | `cd frontend; npm run dev` |

Once all four processes are active, navigate to **http://localhost:5173** and authenticate using the superuser credentials created in Step 1.

> [!NOTE]
> Nodes, edges, and agents are exposed as read-only resources on the REST API. Populate initial `Node`, `Edge`, and `Agent` records via Django Admin (`http://127.0.0.1:8000/admin/`) prior to dispatching tasks.

</details>

---

## Dispatch Lifecycle

Each dispatch request executes through an asynchronous, transaction-safe workflow:

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant API as Django REST API
    participant Celery as Celery Worker
    participant DB as PostgreSQL / SQLite
    participant Redis as Redis (Cache + Channels)
    participant WS as WebSocket Clients

    Operator->>API: POST /api/tasks/ (origin_node_fk, destination_node_fk)
    API->>DB: Persist Task (status = pending)
    Operator->>API: POST /api/tasks/{id}/dispatch/
    API-->>Operator: 202 Accepted {celery_task_id, status: "queued"}
    API->>Celery: Enqueue dispatch_task(task_id)

    Celery->>DB: Load Edge table -> build_adjacency()
    Note over Celery: Execute reverse-graph Dijkstra from origin<br/>to evaluate all available agents
    Celery->>DB: Transaction: select_for_update() on Agent and Task
    DB-->>Celery: Agent = busy, Task = assigned (with pickup and delivery ETAs)
    Celery->>Redis: Broadcast "task" and "agent" payloads
    Redis-->>WS: Deliver state updates to subscribed clients

    Celery->>Celery: Wait DELIVERY_START_DELAY_SECONDS (default 3s)
    Celery->>DB: mark_delivery_started() -> status = in_progress
    loop Every DELIVERY_TICK_SECONDS (default 1.0s)
        Celery->>Redis: record_location(agent_id, lat, lng)
        Redis-->>WS: Broadcast "gps" coordinate update
    end
    Celery->>DB: complete_delivery() -> Task completed, Agent available at destination
    Celery->>Redis: Broadcast final "task" and "agent" payloads
```

<details>
<summary><strong>Technical Internals: Reverse-Graph Routing, Row Locking, and Simulation Controls</strong></summary>

1. **Single-Pass Reverse Dijkstra (`apps/routing/services.py`)**
   Rather than executing Dijkstra independently for every idle agent, `travel_times_to(origin_node_id)` constructs `reverse_adjacency(adjacency)` and executes a single shortest-path pass backward from the origin node. Reachable `available` agents are then evaluated in `O(1)` lookup time.
2. **Atomic Concurrency Control (`apps/tasks/services.py`)**
   `assign_task_to_agent()` locks both the `Agent` and `Task` rows with `select_for_update()` inside `transaction.atomic()`. Concurrent dispatch attempts cannot double-allocate an agent or re-assign an already claimed task.
   *(Note: SQLite silently ignores `select_for_update()`, although RoutePulse configures SQLite with `IMMEDIATE` transactions and a `20s` timeout for local development. PostgreSQL is required for strict row-level locking.)*
3. **Simulation Tuning Parameters (`backend/.env`)**
   - `DELIVERY_START_DELAY_SECONDS=3` — Delay between task assignment and agent departure
   - `DELIVERY_TICK_SECONDS=1.0` — Interval in seconds between simulated GPS updates
   - `DELIVERY_MINUTES_PER_STEP=1.0` — Simulated travel minutes per interpolated waypoint (`60x` real-time speed by default)

</details>

---

## API Reference

All REST endpoints require a valid `Authorization: Bearer <access_token>` header except agent GPS ingestion and the WebSocket stream.

| Endpoint | Authentication | Description |
| :--- | :--- | :--- |
| `POST /api/token/` | None | Obtain JWT `{access, refresh}` pair |
| `POST /api/token/refresh/` | None | Exchange refresh token for a new access token |
| `GET /api/nodes/`, `GET /api/edges/` | JWT (Read-Only) | Retrieve graph nodes and edges |
| `GET /api/agents/` | JWT (Read-Only) | Retrieve agents merged with Redis `live_location` |
| `GET/POST/PUT/PATCH/DELETE /api/tasks/` | JWT | Manage tasks (`origin_node_fk`, `destination_node_fk`) |
| `POST /api/tasks/{id}/dispatch/` | JWT | Enqueue `dispatch_task` on Celery (`202 Accepted`) |
| `POST /api/agents/{id}/location/` | None (Rate-Limited) | Record GPS ping in Redis (`30s` TTL, max `10` pings / `10s`) |
| `ws://127.0.0.1:8000/ws/fleet/` | None | Subscribe to live `gps`, `agent`, and `task` events |

### Interactive Request Examples

<details>
<summary><strong>1. Authentication (Token Issuance and Refresh)</strong></summary>

```bash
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
curl -X POST http://127.0.0.1:8000/api/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "<REFRESH_TOKEN>"}'
```

</details>

<details>
<summary><strong>2. Graph Topology and Fleet State Inspection</strong></summary>

```bash
curl http://127.0.0.1:8000/api/nodes/ -H "Authorization: Bearer <ACCESS_TOKEN>"
curl http://127.0.0.1:8000/api/edges/ -H "Authorization: Bearer <ACCESS_TOKEN>"
curl http://127.0.0.1:8000/api/agents/ -H "Authorization: Bearer <ACCESS_TOKEN>"
```

</details>

<details>
<summary><strong>3. Task Creation and Asynchronous Dispatch</strong></summary>

```bash
# Create a pending task between node 1 and node 5
curl -X POST http://127.0.0.1:8000/api/tasks/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"origin_node_fk": 1, "destination_node_fk": 5}'

# Enqueue Dijkstra dispatch
curl -X POST http://127.0.0.1:8000/api/tasks/1/dispatch/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
Response (`202 Accepted`):
```json
{
  "task_id": 1,
  "celery_task_id": "c9f7b1a0-...",
  "status": "queued"
}
```

</details>

<details>
<summary><strong>4. Agent GPS Ingestion</strong></summary>

```bash
curl -X POST http://127.0.0.1:8000/api/agents/1/location/ \
  -H "Content-Type: application/json" \
  -d '{"lat": 37.7749, "lng": -122.4194}'
```
Requests exceeding `GPS_RATE_LIMIT_MAX` (`10`) within `GPS_RATE_LIMIT_WINDOW` (`10` seconds) receive `429 Too Many Requests`.

</details>

<details>
<summary><strong>5. WebSocket Event Schema (<code>ws://127.0.0.1:8000/ws/fleet/</code>)</strong></summary>

Messages published to the `"fleet_updates"` channel group include a `kind` discriminator:
- `"gps"` — Live coordinate payload emitted by `record_location()`
- `"agent"` — Agent status or node placement changes (`available`, `busy`)
- `"task"` — Task lifecycle transitions (`pending`, `assigned`, `in_progress`, `completed`)

</details>

---

## Repository Structure

<details>
<summary><strong>Expand Backend and Frontend Directory Layout</strong></summary>

```text
routepulse/
├── backend/
│   ├── config/
│   │   ├── settings/{base,development}.py   # Environment configuration, JWT, Redis, DB fallback
│   │   ├── asgi.py                         # ProtocolTypeRouter (HTTP + WebSocket)
│   │   ├── celery.py                       # Celery application instance
│   │   └── urls.py                         # Root URL routing (/admin/, /api/*, /api/token/*)
│   ├── apps/
│   │   ├── graph/      # Node and Edge models; build_adjacency() and reverse_adjacency()
│   │   ├── agents/     # Agent model; Redis GPS state cache and rate limiting
│   │   ├── tasks/      # Task model; atomic state transitions using select_for_update()
│   │   └── routing/    # Dijkstra implementation, nearest-agent lookup, Celery tasks
│   └── consumers/
│       ├── location_consumer.py            # AsyncWebsocketConsumer bound to "fleet_updates"
│       └── broadcast.py                    # send_fleet_event(kind, payload)
└── frontend/
    └── src/
        ├── App.jsx                         # Authentication router (Dashboard vs LoginPage)
        ├── Dashboard.jsx                   # Primary layout and initial data loading
        ├── lib/
        │   ├── config.js                   # Typed VITE_* environment configuration
        │   ├── tokenStorage.js             # JWT persistence in localStorage with listeners
        │   ├── apiClient.js                # Shared Axios instance with 401 refresh interceptor
        │   └── apiError.js                 # DRF error normalizer
        └── features/                       # Domain modules (*.api.js / *.hooks.js / *.jsx)
            ├── auth/                       # Operator login flow
            ├── graph/                      # Reagraph network renderer
            ├── agents/                     # Fleet roster and live telemetry state
            ├── tasks/                      # Task creation, dispatch, and ETA display
            └── fleet/                      # WebSocket client and reconnection hooks
```

</details>

---

## Architecture Review

Expand each prompt below to verify key design decisions in the implementation:

<details>
<summary><strong>1. Why does nearest-agent discovery reverse the graph edges before running Dijkstra?</strong></summary>

Reversing the adjacency list (`reverse_adjacency`) and running Dijkstra backward from `origin_node_fk` computes the shortest travel time to the pickup location from every node in a single pass, avoiding `O(N)` separate Dijkstra executions across `N` available agents.

</details>

<details>
<summary><strong>2. How does the system prevent race conditions during concurrent dispatch requests?</strong></summary>

`assign_task_to_agent()` acquires row-level locks on both the target `Agent` and `Task` records via `select_for_update()` inside `transaction.atomic()`. Only the first committing transaction observes `agent.status == "available"` and `task.status == "pending"`; competing transactions raise `DispatchError` and abort cleanly. *(Requires PostgreSQL for strict row-level locking.)*

</details>

<details>
<summary><strong>3. Why is live GPS telemetry stored in Redis rather than PostgreSQL?</strong></summary>

High-frequency positional updates are transient state. Storing coordinates in Redis DB 1 with a `30s` TTL (`GPS_STATE_TTL_SECONDS`) eliminates continuous relational write amplification while supporting low-latency reads in `GET /api/agents/` and WebSocket broadcasts.

</details>

---

## Known Limitations

- **Unauthenticated Telemetry Endpoints:** `POST /api/agents/{id}/location/` and `ws://127.0.0.1:8000/ws/fleet/` permit unauthenticated access (`AllowAny`) and do not validate whether `agent_id` exists in the relational database. Production deployments should introduce per-device credentials (for example, API keys per `Agent`).
- **No Self-Service Registration:** Operator accounts must be provisioned via `manage.py createsuperuser` or Django Admin (`/admin/`).
- **SQLite Concurrency Behavior:** While SQLite provides zero-configuration local execution when `DB_NAME` is unset, it ignores `select_for_update()`; PostgreSQL is required to enforce row-level locking under concurrent dispatch load.
