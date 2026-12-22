# ADR-0013: Deployment and UI Tech Stack

- **Status:** Accepted (revised — BackgroundTasks for MVP, Celery+Redis for production; ADR-0021)
- **Date:** 2026-07-10 (revised 2026-07-10)

## Context

User requirements: (1) support both Docker and direct Linux CLI launch; (2) Web UI in Angular. Remaining stack choices need industry-best-practice recommendations.

### Revision context (2026-07-10)

The original decision specified Celery + Redis for background ingestion. A review (ADR-0021) found this premature for the MVP: introducing a broker service + worker process before concurrent multi-user ingestion is an actual requirement adds operational weight that obstructs the "easy startup" goal. This revision stages the task-queue decision: **FastAPI `BackgroundTasks` + SQLite job table for MVP**, **Celery + Redis for production** (when concurrency demands it).

## Decision

### 1. Deployment: dual-mode (Docker Compose + direct CLI)

**Mode A: Docker Compose (primary, production)**
- A `docker-compose.yml` bundles all sinan components: backend API, ArcadeDB, Web UI (served as static files), background ingestion workers.
- One command to start: `docker compose up`.
- Industry consensus ([ServerFault](https://serverfault.com/questions/1152947/install-services-with-a-script-or-use-docker-compose), [Dev.to self-hosting guide](https://dev.to/jhot/is-this-the-ultimate-self-hosting-setup-i-think-so-15on)) favors Compose for multi-service stacks: declarative, reproducible, handles volumes/networking/dependencies.
- Integrates with systemd for production ([Glukhov.org guide](https://www.glukhov.org/developer-tools/containers/docker-compose-as-systemd-service/).

**Mode B: Direct Linux CLI (MVP-friendly)**
- A single entrypoint script/binary (`sinan serve`) starts the backend + serves the UI + uses local SQLite storage. Zero external services required for MVP.
- For production Mode B, ArcadeDB may be installed locally (or accessed remotely).
- systemd unit file provided for running as a service.
- Same config file (`sinan.yaml`) drives both modes.

Both modes share identical config and code paths; only the process orchestration differs.

### 2. Backend: Python (FastAPI)

- **Python** because: tree-sitter Python bindings are mature, ArcadeDB has a Python client (production), LiteLLM is Python-native, and the entire ML/LLM ecosystem is Python-first.
- **FastAPI** for the REST API: async, type-safe (Pydantic), auto-generated OpenAPI docs, industry standard for Python web services. Critically for the MVP, FastAPI ships built-in `BackgroundTasks` (§4).
- The backend serves both the REST API (for Web UI) and the MCP endpoint (for AI dev IDEs). They share the same query layer.

### 3. Frontend: Angular + Cytoscape.js

- Angular (latest) for the Web UI.
- Graph visualization: **Cytoscape.js** with the **cytoscape-dagre** layout extension.
  - Rationale: [2026 comparison](https://www.pkgsearch.com/guides/cytoscape-vs-vis-network-vs-sigma-graph-visualization-2026) shows Cytoscape.js is the richest all-in-one graph toolkit with excellent large-graph performance. dagre provides directed-graph layout (ideal for call graphs, dependency graphs, lineage chains). vis-network is faster to start but sluggish at scale; Cytoscape handles sinan's potentially large graphs (10k-100k nodes) better.
  - Angular integration via a thin wrapper component around Cytoscape core (no heavyweight third-party wrapper needed).
- Progressive disclosure UI: graph view → document section view → code/data slice view, each layer drilldown-able.

**Note:** the Web UI is part of the product form, not the MVP value-validation form (ADR-0021). The MCP endpoint + CLI suffice to validate query accuracy and value; the UI is built once value is confirmed. Cytoscape's selection rationale (above) is retained for when the UI is built.

### 4. Background ingestion: staged task queue (revised)

#### Tier 1 (MVP): FastAPI `BackgroundTasks` + SQLite job table

MVP ingestion runs **in-process** via FastAPI's built-in `BackgroundTasks`, with a SQLite table tracking job state (source_id, stage, progress, status). No broker, no worker process.

- **Progress visibility** — the job table is queryable (`GET /status/{job_id}`); the CLI or (later) Web UI reads it.
- **Failure handling** — ingestion stages are idempotent (deterministic stages re-runnable, LLM stage delete-and-rebuild); a failed job is re-triggered manually.
- **Why sufficient for MVP** — single-user, single-source, sequential ingestion has no need for a distributed broker.

#### Tier 2 (production): Celery + Redis

When **concurrent multi-user ingestion** or **distributed workers** become real requirements (ADR-0021 upgrade trigger), upgrade to Celery + Redis:
- **Celery** (Python task queue) + **Redis** (broker) for background ingestion jobs.
- Industry standard for Python async task processing; supports progress tracking, retries, job priority.
- ArcadeDB remains the sole data store (graph + vectors + metadata); Redis is only a transient task broker, not a data store.

The migration is low-cost: the per-stage functions are already pure functions (ADR-0014); wrapping them as Celery tasks is mechanical. The BackgroundTasks handler and the Celery task call the same stage functions.

## Component inventory (staged)

### MVP-1 (value validation)

| Component | Technology | Service | Purpose |
|---|---|---|---|
| Backend API + MCP | Python + FastAPI | `sinan` (single process) | REST API, MCP endpoint, query layer, BackgroundTasks ingestion |
| Storage | SQLite + sqlite-vec | (embedded file) | Graph + vectors + metadata |
| LLM gateway | LiteLLM (SDK, in-process) | (embedded) | Universal model access |
| Access | MCP endpoint + CLI | (in `sinan`) | Query + evidence-backed answers |

**One Python process + one SQLite file. No JVM, no Redis, no separate worker, no Docker required.**

### Production (after upgrade triggers)

| Component | Technology | Docker service | Purpose |
|---|---|---|---|
| Backend API + MCP | Python + FastAPI | `sinan-api` | REST API, MCP endpoint, query layer |
| Web UI | Angular + Cytoscape.js | `sinan-ui` (served by API) | Project/source management, graph browser, chat |
| Ingestion workers | Python + Celery | `sinan-worker` | Background parsing, LLM association |
| Task broker | Redis | `sinan-redis` | Celery broker (transient) |
| Storage | ArcadeDB | `sinan-db` | Graph + vectors + metadata |
| LLM gateway | LiteLLM (SDK, in-process) | (embedded in api/worker) | Universal model access |

## Consequences

- **+** MVP deploys as one process + one file — genuinely easy startup, no ops overhead.
- **+** Docker Compose = one-command deploy for production; direct CLI = no-Docker environments. Both covered.
- **+** Python backend aligns with tree-sitter/ArcadeDB/LiteLLM/ML ecosystem.
- **+** Cytoscape.js + dagre handles large directed graphs with drilldown (matches progressive-disclosure requirement).
- **+** BackgroundTasks → Celery migration is mechanical (same stage functions); no rewrite when upgrading.
- **−** (MVP) in-process ingestion blocks on process crash (job state lost). Mitigation: ingestion is idempotent; re-trigger manually.
- **−** (Production) 4 Docker services (api, worker, redis, db) — more than a single binary, but each is independently scalable and debuggable.
- **−** (Production) Redis as an additional component. Justified only at production scale: Celery needs a broker; Redis is lightweight and standard. Not a data store — only transient task state.
