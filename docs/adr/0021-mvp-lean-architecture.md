# ADR-0021: MVP Lean Architecture

- **Status:** Accepted
- **Date:** 2026-07-10

## Context

Sinan's design documentation (ADRs 0001–0020) describes the full vision: a multi-source knowledge-graph platform with ArcadeDB, Celery/Redis, an 8-stage ingestion pipeline, multi-step RAG, and an Angular/Cytoscape Web UI. The governance system (iron laws, architecture-gate tests, three-layer defense) is mature.

However, a critical review surfaced a **timing inversion**: the project currently has ~350 lines of code (a type system + ABCs + gate tests) protecting a governance regime for a system with zero functional implementation, while the documented architecture front-loads operational complexity (4+ Docker services, JVM database, task broker) **before** the core value proposition has been validated.

The core value — **cross-source knowledge-graph fusion (code + docs + Excel + data lineage) with evidence-backed answers** — can be validated without ArcadeDB, without Celery/Redis, and without a Web UI. Validating it with the minimum viable infrastructure is faster, cheaper to operate, and easier for early users to try. If the value holds, the documented mature architecture (preserved in the revised ADRs) is the upgrade path.

This ADR does **not** reject the original architectural decisions. It **stages them**: define what is needed to validate value now (MVP), preserve the original analysis as the production target, and make the upgrade path cheap via abstraction.

### Principle alignment

ADR-0019 establishes the project-wide priority: **Quality > Maintainability > Cost**. This ADR is consistent with that principle. The leanness here targets **operational and developmental overhead**, not output quality. In particular, the LLM efficiency optimizations (ADR-0012 revised) reduce token cost *without* reducing answer quality, because answer quality is determined by the final synthesis step, which is preserved.

## Decision

Sinan adopts a **two-tier architecture**: an MVP form optimized for fast startup and value validation, and a production form (the original vision) as the scale-driven upgrade path. Four architectural decisions are revised to reflect this staging:

### 1. Storage — SQLite for MVP, ArcadeDB for production (ADR-0008 revised)

MVP uses SQLite (single file, zero extra service) behind a `GraphRepository` abstraction. ArcadeDB remains the production target when scale demands it. Migration = swap the repository implementation; business code is unchanged. See ADR-0008 (revised).

### 2. Background tasks — FastAPI BackgroundTasks for MVP, Celery+Redis for production (ADR-0013 revised)

MVP uses in-process `BackgroundTasks` with a SQLite-backed job table. Celery+Redis is introduced only when concurrent multi-user ingestion or distributed workers are actually needed. See ADR-0013 (revised).

### 3. RAG pipeline — Template-first query (ADR-0014 revised)

The query path is reordered: deterministic Cypher templates (parameter-filled, 0 LLM) serve structural queries by default; LLM Cypher generation is the fallback only when no template matches. Intent classification is replaced by keyword/regex rules (0 LLM). This cuts query-path token usage on structural queries (60–70% of expected traffic) by ~38%, with no quality loss. See ADR-0014 (revised).

### 4. LLM efficiency — Six optimization levers (ADR-0012 revised)

Without reducing output quality: deterministic-first (never use an LLM where code suffices), prompt caching, model tiering (strong model only at final synthesis), structured output, batched ingest-time tasks, and a hard evidence-token budget (4000 tokens). Combined: ~40–50% query-token reduction, ~60%+ cost reduction, quality preserved. See ADR-0012 (revised).

## MVP component inventory

The MVP runs as **one Python process + one SQLite file**:

| Layer | MVP form | Production form (upgrade) |
|---|---|---|
| Storage | SQLite (`*.db` file) + sqlite-vec / in-memory cosine | ArcadeDB (graph + vectors + metadata) |
| Task queue | FastAPI `BackgroundTasks` + SQLite job table | Celery + Redis |
| Backend | FastAPI (single process) | FastAPI + Celery worker |
| Query | Template-first Cypher (0 LLM) + LLM synthesis | + LLM Cypher fallback + vector supplement |
| LLM | LiteLLM SDK, orchestrator (strong) + embedding | + per-task role config |
| Access | MCP endpoint + CLI | + Angular/Cytoscape Web UI |

MVP runtime dependencies: FastAPI, Pydantic, LiteLLM, a tree-sitter binding, an OOXML parser, sqlite-vec. **No JVM, no Redis, no separate worker process.**

## Production-upgrade triggers

The upgrade from MVP to production form is triggered by **observed need**, not assumption:

| Trigger | Upgrade |
|---|---|
| Multi-hop traversal slow at depth >5, or node count >10k | SQLite → ArcadeDB (swap repository) |
| Concurrent multi-user ingestion (write-lock contention) | BackgroundTasks → Celery + Redis |
| Semantic search over >50k chunks (brute cosine too slow) | sqlite-vec → ArcadeDB vector index (or ANN) |
| Need human-facing graph visualization | Add Angular + Cytoscape UI |
| Template library no longer covers query variety | Enable LLM Cypher generation as primary path |

Each trigger is observable and reversible. The repository and task abstractions ensure the upgrade is a configuration swap, not a rewrite.

## Consequences

- **+** Value can be validated in days, not weeks — one process, one file, no ops overhead.
- **+** Early users can try sinan without installing ArcadeDB, Redis, or Docker Compose.
- **+** LLM cost is minimized at the validation stage (template-first + efficiency levers).
- **+** The original architectural analysis is preserved as the production target; nothing is discarded.
- **+** Upgrade is configuration-driven via the `GraphRepository` interface, not a rewrite.
- **−** MVP has scale ceilings (traversal depth, write concurrency, chunk count). Accepted: these bind only after value is proven, at which point the production architecture is ready.
- **−** Two storage implementations must eventually be maintained (SQLite + ArcadeDB). Mitigation: the SQLite implementation is small and may be retained as a zero-ops default for small/single-user deployments even after ArcadeDB exists.
