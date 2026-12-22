# ADR-0008: Storage Architecture

- **Status:** Accepted (revised — staged to SQLite-for-MVP + ArcadeDB-for-production via GraphRepository abstraction; ADR-0021)
- **Date:** 2026-07-09 (revised 2026-07-10)

## Context

sinan must store three categories of data: (1) the property graph (nodes + edges + properties), (2) vector embeddings (for semantic retrieval / RAG), and (3) metadata (projects, sources, ingestion state, user data). A hard constraint from ADR-0001 is self-hosting simplicity — minimize the number of independent services to operate.

The RAG query pattern is: vector search for semantically relevant chunks → graph traversal for relationships and evidence chains. This favors storing vectors and graph in the same engine to avoid cross-database joins.

### Revision context (2026-07-10)

The original decision selected ArcadeDB as the sole engine. A critical review (ADR-0021) found that committing to a JVM-based multi-model database **before** the core value proposition (cross-source fusion) is validated front-loads operational complexity. The graph traversal and fusion logic that determines value can be validated against any storage backend behind a repository abstraction. This revision stages the decision: **SQLite for MVP** (zero-ops, single file), **ArcadeDB for production** (when scale demands it), unified by a `GraphRepository` interface so the upgrade is a configuration swap.

## Decision

### Tier 1 (MVP): SQLite behind a GraphRepository abstraction

The MVP uses **SQLite** as the storage engine — a single `*.db` file with no extra process to install or operate:

- **Graph** — `nodes` table + `edges` table (foreign-key adjacency). Traversal via recursive CTE (`WITH RECURSIVE`), supported since SQLite 3.8.
- **Vectors** — `sqlite-vec` (or `sqlite-vss`) extension for ANN, or pure-Python cosine over small sets. MVP chunk counts (thousands) make even brute-force cosine acceptable.
- **Metadata** — ordinary SQLite tables (projects, sources, ingestion logs).

MVP storage has known ceilings (see Consequences). These bind only after the core value is validated; at that point the Tier 2 upgrade is triggered.

### Tier 2 (production): ArcadeDB — the original analysis

When MVP scale ceilings are hit (traversal depth, write concurrency, chunk count — see ADR-0021 upgrade triggers), ArcadeDB becomes the production target. The original comparative analysis is preserved below as the justification for that upgrade.

#### Why ArcadeDB (over alternatives)

| Requirement | ArcadeDB | Neo4j Community | Postgres+AGE+pgvector | Memgraph | FalkorDB |
|---|---|---|---|---|---|
| Single engine (graph+vector+meta) | ✅ | ✅ (v5+) | ✅ | ❌ (no vectors) | ✅ |
| Self-host simplicity (1 service) | ✅ | ✅ | ✅ | ❌ (2-3 services) | ❌ (2 services) |
| License | Apache 2.0 | GPLv3 (limited) | Apache 2.0 | BSL 1.1 (not OSS) | Source-available |
| Multi-database (env isolation) | ✅ composite DBs | ❌ (Community) | ✅ (schemas) | ❌ | ❌ |
| Built-in MCP server | ✅ | ❌ | ❌ | ❌ | ❌ |
| Graph traversal performance | Native, strong | Native, strong | Table-join bounded | In-memory, fast | GraphBLAS |
| Data caps | None | None | None | RAM-bound | RAM-bound |

Key reasons:
1. **Self-host simplicity**: one engine, one process, one backup. Aligns with ADR-0001.
2. **Vectors in-graph**: the RAG query pattern (vector → graph traversal) executes without cross-database latency.
3. **Apache 2.0**: no BSL/source-available restrictions; aligns with "generic solution freely deployable".
4. **Multi-database**: supports DEV/QA/UAT/PROD logical isolation within one instance (see §Environment Isolation).
5. **Built-in MCP**: aligns with the MCP-first access model (ADR-0001).

#### Why not Postgres+AGE+pgvector (the strongest alternative)

This would be the pick for a Postgres-centric team. Two technical concerns:
1. AGE implements an **openCypher subset**, not full Cypher — complex graph queries may be unsupported.
2. AGE stores graph data as `agtype` (JSONB-based); multi-hop traversals compile to table joins. The TACO paper (arXiv:2302.05482) showed real spreadsheet formula graphs can reach 200k-edge paths — this depth risks poor performance under the table-join model.

ArcadeDB's native graph engine does not have this limitation. **Note (revised):** the 200k-edge scenario is a production-scale concern; it does not constrain the MVP, whose graph is bounded by a few test sources. The argument justifies the ArcadeDB upgrade, not the MVP storage choice.

#### Why not Neo4j Community

- Community Edition is GPLv3, single-instance, no RBAC, no clustering, no multi-database. The DEV/QA/UAT/PROD isolation requirement (need #9) likely needs multi-database or RBAC, which Community lacks.
- Enterprise is commercial; introduces licensing cost and complexity for a "generic solution".

### GraphRepository abstraction

Both tiers implement the same interface. The storage layer lives under `src/sinan/storage/` (packs must not import it — enforced by architecture gates). The interface contract:

```python
class GraphRepository(Protocol):
    def save_nodes(self, nodes: list[NodeModel]) -> None: ...
    def save_edges(self, edges: list[EdgeModel]) -> None: ...
    def traverse(
        self, start: str, hops: int, edge_types: list[EdgeType]
    ) -> list[NodeModel]: ...
    def vector_search(
        self, query_vec: list[float], top_k: int
    ) -> list[NodeModel]: ...
    # … query-template execution, provenance lookup, etc.
```

- **MVP implementation** — `SQLiteGraphRepository`: recursive CTE for traversal, sqlite-vec / cosine for vectors.
- **Production implementation** — `ArcadeGraphRepository`: native Cypher traversal, built-in vector index.
- **Switching** = change the repository binding (config). Business logic, packs, and query templates are storage-agnostic.

The `NodeModel` / `EdgeModel` shapes (ADR-0006) are storage-agnostic Pydantic models; they are identical across both implementations.

### Environment isolation (DEV/QA/UAT/PROD)

- **MVP** — each environment is a separate SQLite file (`sinan_dev.db`, `sinan_qa.db`, …). Simpler than a database server; zero additional process. Project-level isolation via `project_id` column filtering, same as production.
- **Production** — ArcadeDB composite databases (logical isolation, same instance): `sinan_dev`, `sinan_qa`, `sinan_uat`, `sinan_prod`. Migration between environments = export/import. If physical isolation is later required, per-environment ArcadeDB instances can be deployed without code changes — only deployment topology changes.

## Consequences

- **+** MVP runs with zero extra services — one Python process + one SQLite file. Maximum startup simplicity.
- **+** Value validation (cross-source fusion query accuracy) is decoupled from the storage-engine choice.
- **+** Upgrade path is reserved: the `GraphRepository` interface means the SQLite → ArcadeDB migration is a configuration swap, not a rewrite.
- **+** ArcadeDB analysis preserved as the production target — no design knowledge is lost.
- **+** (Production) one storage engine, vectors co-located with graph, Apache 2.0, multi-database isolation, built-in MCP.
- **−** MVP has scale ceilings: recursive-CTE traversal degrades at depth >5–6 hops; SQLite write-lock is database-level (concurrent ingestion contention); brute/cosine vector search slows beyond ~50k chunks. Accepted: these bind only after value is proven.
- **−** (Production) ArcadeDB is less battle-tested than Neo4j at very large scale. Mitigation: graph size per project is bounded by source codebase size (typical: 10k–100k nodes), within ArcadeDB's comfort zone.
- **−** (Production) smaller ecosystem (no APOC, no GDS). Mitigation: sinan needs graph traversal, not graph analytics (PageRank, community detection); simple algorithms (SCC for circular-dependency detection, fan-in/out for complexity) are implementable in Cypher.
- **−** Two repository implementations to maintain eventually. Mitigation: the SQLite implementation may be retained as a zero-ops default for small/single-user deployments even after ArcadeDB exists.
