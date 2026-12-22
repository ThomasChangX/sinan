# SQLite Graph Storage & Traversal Patterns

> Concrete SQL for the SQLiteGraphRepository MVP (ADR-0008). Schema, indexes, recursive-CTE traversal, cycle detection, and honest performance limits.

Sources: `dpapathanasiou/simple-graph` `schema.sql` + `traverse.template` (MIT), `justintout/go-sqlite-graph` typed-column refinement (BSD-3), SQLite forum recursive-CTE guidance, `sqlite.org/lang_with.html`.

---

## Schema (vendorable baseline from simple-graph, refined)

The `simple-graph` project uses a minimal 2-table property-graph (JSON-body nodes + edge table). sinan adopts the `go-sqlite-graph` refinement: typed columns for queryable keys + JSON overflow for the rest.

```sql
-- Nodes: typed identity columns + JSON properties
CREATE TABLE IF NOT EXISTS nodes (
    id              TEXT PRIMARY KEY,          -- UUID or qualified_name
    project         TEXT NOT NULL,             -- project-scoping (first-class)
    node_type       TEXT NOT NULL,             -- NodeType enum value
    qualified_name  TEXT,                      -- stable lookup key
    source          TEXT,                      -- which ingest source produced this
    props_json      TEXT NOT NULL DEFAULT '{}',-- JSON: all node-specific properties
    created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX IF NOT EXISTS idx_node_project_type ON nodes(project, node_type);
CREATE UNIQUE INDEX IF NOT EXISTS idx_node_qn ON nodes(project, qualified_name) WHERE qualified_name IS NOT NULL;
CREATE INDEX IF NOT EXISTS idx_node_source ON nodes(project, source);

-- Edges: typed columns + JSON properties
CREATE TABLE IF NOT EXISTS edges (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    project         TEXT NOT NULL,
    src_id          TEXT NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    dst_id          TEXT NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    edge_type       TEXT NOT NULL,             -- EdgeType enum value
    props_json      TEXT NOT NULL DEFAULT '{}',
    created_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

-- THE critical traversal indexes: both directions of every edge, project-scoped
CREATE INDEX IF NOT EXISTS idx_edge_src ON edges(project, src_id, edge_type);
CREATE INDEX IF NOT EXISTS idx_edge_dst ON edges(project, dst_id, edge_type);
CREATE UNIQUE INDEX IF NOT EXISTS idx_edge_unique ON edges(project, src_id, dst_id, edge_type);

-- Vector embeddings (sqlite-vec or equivalent)
CREATE VIRTUAL TABLE IF NOT EXISTS node_vectors USING vec0(
    node_id TEXT PRIMARY KEY,
    embedding FLOAT[1536]                       -- dimension depends on embedding model
);
```

**Why these indexes:** recursive CTEs join `edges` on `src_id` (forward) or `dst_id` (reverse). A composite `(project, src_id, edge_type)` makes the join an index seek. This is the single biggest performance lever.

---

## Upsert (MERGE semantics — code-graph-rag pattern)

```sql
-- Upsert node by (project, qualified_name)
INSERT INTO nodes (id, project, node_type, qualified_name, source, props_json)
VALUES (:id, :project, :node_type, :qualified_name, :source, :props_json)
ON CONFLICT(project, qualified_name) DO UPDATE SET
    node_type = excluded.node_type,
    source = excluded.source,
    props_json = excluded.props_json;

-- Upsert edge by (project, src_id, dst_id, edge_type)
INSERT INTO edges (project, src_id, dst_id, edge_type, props_json)
VALUES (:project, :src_id, :dst_id, :edge_type, :props_json)
ON CONFLICT(project, src_id, dst_id, edge_type) DO UPDATE SET
    props_json = excluded.props_json;
```

---

## Multi-hop traversal (recursive CTE with cycle guard)

```sql
-- All nodes reachable from :start via :edge_type edges, up to :max_depth hops
WITH RECURSIVE reachable(node_id, depth, path) AS (
    SELECT :start, 0, '/' || :start || '/'
    UNION
    SELECT e.dst_id, r.depth + 1, r.path || e.dst_id || '/'
    FROM reachable r
    JOIN edges e ON e.src_id = r.node_id
    WHERE e.project = :project
      AND e.edge_type = :edge_type
      AND r.depth < :max_depth
      AND instr(r.path, '/' || e.dst_id || '/') = 0   -- cycle guard
)
SELECT DISTINCT n.*, r.depth
FROM reachable r
JOIN nodes n ON n.id = r.node_id
ORDER BY r.depth;
```

The `path` string is the **cycle guard** — the only portable approach in SQLite (no array type). Standard pattern confirmed by SQLite forum.

---

## Impact analysis (multi-edge-type downstream reachability)

```sql
-- "If I change node X, what's affected?" — follow CALLS + COMPUTES_FROM downstream
WITH RECURSIVE downstream(node_id, depth, path, via) AS (
    SELECT :start, 0, '/' || :start || '/', NULL
    UNION
    SELECT e.dst_id, d.depth + 1, d.path || e.dst_id || '/', e.edge_type
    FROM downstream d
    JOIN edges e ON e.src_id = d.node_id
    WHERE e.project = :project
      AND e.edge_type IN ('CALLS','COMPUTES_FROM')
      AND instr(d.path, '/' || e.dst_id || '/') = 0
      AND d.depth < :max_depth
)
SELECT n.qualified_name, n.node_type, d.depth, d.via
FROM downstream d
JOIN nodes n ON n.id = d.node_id
WHERE d.node_id != :start
ORDER BY d.depth, n.qualified_name;
```

---

## Cycle detection (circular dependencies)

```sql
-- Find all nodes involved in directed cycles
WITH RECURSIVE walk(start_id, node_id, path) AS (
    SELECT id, id, '/' || id || '/' FROM nodes WHERE project = :project
    UNION
    SELECT w.start_id, e.dst_id, w.path || e.dst_id || '/'
    FROM walk w
    JOIN edges e ON e.src_id = w.node_id
    WHERE e.project = :project
      AND e.edge_type IN ('IMPORTS','DEPENDS_ON')
      AND instr(w.path, '/' || e.dst_id || '/') = 0
)
SELECT DISTINCT start_id AS node_in_cycle
FROM walk w
JOIN edges e ON e.src_id = w.node_id AND e.dst_id = w.start_id AND e.project = :project;
```

> **For full SCC enumeration:** pull the subgraph into Python and use `networkx.simple_cycles` or Tarjan's algorithm. SQL is the wrong tool past a few thousand nodes. HyperFormula's `TopSort.ts` (`handsontable/hyperformula`, MIT) provides a production-grade iterative Tarjan implementation.

---

## Shortest path — honest limitation

**SQLite recursive CTEs cannot implement Dijkstra** — the result set is append-only, there is no way to prune branches (confirmed by SQLite forum contributor Keith Medcalf). The workable pattern is **bounded BFS**:

```sql
-- Shortest path by hop count, bounded (the only viable SQLite approach)
WITH RECURSIVE paths(node_id, hops, path_ids, path_names) AS (
    SELECT :start, 0,
           '/' || :start || '/',
           (SELECT qualified_name FROM nodes WHERE id = :start)
    UNION ALL
    SELECT e.dst_id, p.hops + 1,
           p.path_ids || e.dst_id || '/',
           p.path_names || ' -> ' || n2.qualified_name
    FROM paths p
    JOIN edges e ON e.src_id = p.node_id AND e.project = :project
    JOIN nodes n2 ON n2.id = e.dst_id
    WHERE e.edge_type IN ('CALLS','IMPORTS','COMPUTES_FROM')
      AND instr(p.path_ids, '/' || e.dst_id || '/') = 0
      AND p.hops < :max_hops                          -- hard ceiling
      AND instr(p.path_ids, '/' || :end || '/') = 0   -- stop once target reached
)
SELECT path_names, hops
FROM paths
WHERE node_id = :end
ORDER BY hops
LIMIT 1;
```

**Recommendation:** keep `max_hops ≤ 8` for acceptable performance; for deeper paths, pull subgraph to Python + `networkx.shortest_path`.

---

## Fan-in / fan-out (complexity hotspots)

```sql
-- Highest fan-out (calls many things = orchestration hubs)
SELECT n.id, n.qualified_name, n.node_type, COUNT(*) AS fan_out
FROM nodes n
JOIN edges e ON e.src_id = n.id AND e.project = n.project
WHERE e.project = :project AND e.edge_type = 'CALLS'
GROUP BY n.id ORDER BY fan_out DESC LIMIT 20;

-- Highest fan-in (called by many = critical/shared dependency)
SELECT n.id, n.qualified_name, n.node_type, COUNT(*) AS fan_in
FROM nodes n
JOIN edges e ON e.dst_id = n.id AND e.project = n.project
WHERE e.project = :project AND e.edge_type = 'CALLS'
GROUP BY n.id ORDER BY fan_in DESC LIMIT 20;

-- Combined complexity score
SELECT n.qualified_name, n.node_type,
       (SELECT COUNT(*) FROM edges e WHERE e.src_id=n.id AND e.project=:project AND e.edge_type='CALLS') AS fan_out,
       (SELECT COUNT(*) FROM edges e WHERE e.dst_id=n.id AND e.project=:project AND e.edge_type='CALLS') AS fan_in,
       (fan_in + fan_out) AS complexity
FROM nodes n WHERE n.project = :project
ORDER BY complexity DESC LIMIT 20;
```

---

## Vector search (sqlite-vec)

```sql
-- Semantic search: find nodes by embedding similarity
SELECT n.id, n.qualified_name, n.node_type, v.distance
FROM node_vectors v
JOIN nodes n ON n.id = v.node_id
WHERE v.embedding MATCH :query_embedding
  AND n.project = :project
  AND k = :top_k
ORDER BY v.distance;
```

> For MVP without sqlite-vec, brute-force cosine in Python is acceptable for <50k chunks.

---

## Delete by source (incremental rebuild)

```sql
-- Delete all nodes/edges from a given ingest source (for re-ingestion)
DELETE FROM edges WHERE project = :project AND src_id IN
    (SELECT id FROM nodes WHERE project = :project AND source = :source_id);
DELETE FROM edges WHERE project = :project AND dst_id IN
    (SELECT id FROM nodes WHERE project = :project AND source = :source_id);
DELETE FROM nodes WHERE project = :project AND source = :source_id;
```

---

## Performance limits & safe depth

| Concern | Finding |
|---|---|
| **Cycle handling** | `path`-string guard via `instr()`. Becomes slow when paths are long (string search on every step). |
| **Shortest path** | Not natively feasible. Bounded BFS only (≤8 hops). Pull to Python for real pathfinding. |
| **Safe depth** | ≤10 hops on typical graphs (hundreds of nodes). 15–20+ hops on dense graphs (>10k edges) → seconds-to-minutes. |
| **Row explosion** | CTE result sets are append-only. Without the `path` guard, dense graphs explode combinatorially. Always cap with `depth < N`. |
| **When to leave SQLite** | >50k nodes/edges with traversal on hot path → DuckDB (better recursive CTE optimization) or ArcadeDB (ADR-0021 upgrade trigger). |

> **Benchmark before committing.** Test with a synthetic 10k-node graph before relying on SQLite for traversal-heavy workloads. The `go-sqlite-graph` repo includes chain/fanout/dense traversal benchmarks as a reference.
