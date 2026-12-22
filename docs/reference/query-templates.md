# Query Template Library

> Concrete, copyable Cypher query templates for sinan's template-first query strategy (ADR-0012/0014). Structural queries match these templates (0 LLM); unmatched queries fall back to LLM Cypher generation.

Sources: `vitali87/code-graph-rag` (MIT), FalkorDB blog examples, Neo4j community patterns. Adapted to sinan's NodeType/EdgeType vocabulary (ADR-0006).

## Sinan edge vocabulary (shared)

| Edge | Direction | Meaning |
|---|---|---|
| `CALLS` | `(caller)-[:CALLS]->(callee)` | function/method invocation |
| `DEFINES` | `(module)-[:DEFINES]->(sym)` | lexical containment |
| `COMPUTES_FROM` | `(cell)-[:COMPUTES_FROM]->(cell)` | formula references precedent cell |
| `REFERENCES` | `(any)-[:REFERENCES]->(sym)` | non-call reference to a symbol |
| `IMPORTS` | `(module)-[:IMPORTS]->(module)` | structural dependency |
| `INHERITS` | `(class)-[:INHERITS]->(class)` | type hierarchy |
| `RELATED_TO` | `(any)-[:RELATED_TO]->(any)` | LLM-inferred semantic edge |

> **Name-matching convention (from code-graph-rag CYPHER_QUERY_RULES):** `qualified_name` contains full dotted paths (`Project.pkg.Class.method`). For short-name questions use `ENDS WITH` or match on `name`. For paths use `STARTS WITH`. Case-insensitive search via `toLower()`.

---

## Structural query templates (template-first path — 0 LLM)

These are the templates sinan's TemplateRegistry matches against user questions. Each has: ID, intent pattern, parameters, and parameterized Cypher.

### T1: find-callers — "who calls X?"

**Intent:** `who calls {fn}`, `callers of {fn}`, `where is {fn} used`, `references to {fn}`

```cypher
MATCH (target:CodeSymbol)
WHERE target.name = $name
   OR target.qualified_name ENDS WITH ('.' + $name)
MATCH (caller:CodeSymbol)-[r:CALLS]->(target)
RETURN caller.qualified_name AS caller,
       caller.name            AS caller_name,
       r.call_site_line       AS line,
       target.qualified_name  AS callee
ORDER BY caller.qualified_name, r.call_site_line
LIMIT $limit
```

**Params:** `name: str`, `limit: int = 50`

### T2: find-callees — "what does X call?"

**Intent:** `what does {fn} call`, `callees of {fn}`, `{fn} dependencies`

```cypher
MATCH (caller:CodeSymbol)
WHERE caller.name = $name
   OR caller.qualified_name ENDS WITH ('.' + $name)
MATCH (caller)-[r:CALLS]->(callee:CodeSymbol)
RETURN caller.qualified_name AS caller,
       callee.qualified_name AS callee,
       callee.name            AS callee_name,
       r.call_site_line       AS line,
       r.resolved             AS resolved,
       r.confidence           AS confidence
ORDER BY r.call_site_line
LIMIT $limit
```

**Params:** `name: str`, `limit: int = 50`

### T3: impact-analysis — "if I change X, what breaks?"

**Intent:** `impact of changing {fn}`, `blast radius of {X}`, `what breaks if I change {fn}`, `downstream impact`

```cypher
MATCH (root:CodeSymbol)
WHERE root.name = $name
   OR root.qualified_name ENDS WITH ('.' + $name)
MATCH path = (root)-[:CALLS|COMPUTES_FROM*1..10]->(affected:CodeSymbol)
WHERE affected <> root
WITH DISTINCT affected, min(length(path)) AS depth
MATCH (mod:Module)-[:DEFINES*]->(affected)
RETURN affected.qualified_name AS affected,
       labels(affected)[0]     AS kind,
       mod.path                AS file,
       affected.start_line     AS line,
       depth
ORDER BY depth, affected.qualified_name
LIMIT $limit
```

**Params:** `name: str`, `limit: int = 100`

> **APOC variant** (if available — top-rated SO pattern): `CALL apoc.path.subgraphAll(root, {relationshipFilter:"CALLS>", minLevel:1, maxLevel:$max_depth}) YIELD nodes, relationships`

### T4: dependency-trace — "what does X depend on?"

**Intent:** `what does {module} depend on`, `transitive dependencies of {X}`, `dependency tree`

```cypher
MATCH (root:Module)
WHERE root.name = $name OR root.path STARTS WITH $path_prefix
MATCH path = (root)-[:IMPORTS*1..10]->(dep:Module)
WITH dep, min(length(path)) AS depth
RETURN DISTINCT
       dep.qualified_name AS dependency,
       dep.path           AS path,
       depth
ORDER BY depth, dependency
LIMIT $limit
```

**Params:** `name: str | None`, `path_prefix: str | None`, `limit: int = 100`

### T5: provenance-chain — "trace this cell to source"

**Intent:** `where does {cell} get its value`, `trace {cell} to source`, `how is {cell} computed`

```cypher
MATCH (target:Cell)
WHERE target.address = $cell_address
  AND ($sheet IS NULL OR target.sheet = $sheet)
MATCH path = (target)<-[:COMPUTES_FROM*1..50]-(source:Cell)
WHERE NOT (source)-[:COMPUTES_FROM]->()       // leaf = raw input
WITH source, path
ORDER BY length(path)
LIMIT 1
RETURN [n IN nodes(path) | n.address]              AS chain,
       [r IN relationships(path) | r.formula_text] AS formula_steps,
       source.address   AS source_cell,
       source.value     AS source_value,
       source.data_type AS source_type
```

**Params:** `cell_address: str`, `sheet: str | None`, `max_depth: int = 50`

### T6: data-lineage — "what feeds into this report/table?"

**Intent:** `data lineage of {report}`, `what feeds {table}`, `sources of {report}`, `upstream of {cell|range|table}`

```cypher
MATCH (sink)
WHERE labels(sink)[0] = coalesce($node_type, labels(sink)[0])
  AND sink.name = $name
MATCH path = (sink)<-[:COMPUTES_FROM|REFERENCES*1..25]-(source)
WHERE NOT (source)<-[:COMPUTES_FROM|REFERENCES]-()  // true roots
RETURN DISTINCT
       source.name       AS source,
       labels(source)[0] AS source_kind,
       source.path       AS source_path,
       count(DISTINCT path) AS path_count
ORDER BY source_kind, source
LIMIT $limit
```

**Params:** `name: str`, `node_type: str | None`, `limit: int = 100`

### T7: find-dead-code — "unused functions"

**Intent:** `dead code`, `unused functions`, `unreferenced {methods|classes}`, `orphaned code`

```cypher
MATCH (n:CodeSymbol)
WHERE n.qualified_name STARTS WITH $project_prefix
  AND NOT (n)<-[:CALLS|REFERENCES|INHERITS|IMPLEMENTS]-()    // zero inbound
  AND NOT n.is_exported = true
  // exclude known entry points (decorators, language roots)
  AND NOT ANY(d IN coalesce(n.decorators, []) WHERE toLower(d) IN ['app.route','task','flow','test'])
  AND NOT (n.name IN ['main','__main__'])
OPTIONAL MATCH (mod:Module)-[:DEFINES*]->(n)
RETURN n.qualified_name AS symbol,
       labels(n)[0]     AS kind,
       mod.path         AS file,
       n.start_line     AS line
ORDER BY mod.path, n.start_line
LIMIT $limit
```

**Params:** `project_prefix: str`, `limit: int = 100`

### T8: circular-dependencies — SCC detection

**Intent:** `circular dependency`, `cycle between {modules}`, `dependency cycle`, `find cycles`

```cypher
MATCH (m1:Module)-[:IMPORTS]->(m2:Module)
MATCH cyclePath = shortestPath((m2)-[:IMPORTS*1..20]->(m1))
WITH m1, m2, nodes(cyclePath) AS cycle
WHERE id(m1) = min([n IN cycle | id(n)])    // dedup rotations
RETURN [n IN cycle | n.name]          AS cycle,
       [n IN cycle | labels(n)[0]]    AS kinds,
       length(cyclePath)              AS cycle_length
ORDER BY cycle_length
LIMIT $limit
```

**Params:** `limit: int = 50`

> **Note:** For exact SCC, Cypher alone can't compute Tarjan/Kosaraju. If MAGE/GDS available: `CALL apoc.scc() YIELD nodes WHERE size(nodes) > 1 RETURN [n IN nodes | n.name]`

### T9: find-hubs — "most called functions"

**Intent:** `most called function`, `high fan-in`, `hub functions`, `hotspots`, `central functions`

```cypher
MATCH (n:CodeSymbol)<-[r:CALLS]-(caller)
WITH n, count(DISTINCT caller) AS fan_in, count(r) AS call_count
WHERE fan_in >= $min_indegree
OPTIONAL MATCH (mod:Module)-[:DEFINES*]->(n)
RETURN n.qualified_name AS symbol,
       n.name            AS name,
       labels(n)[0]      AS kind,
       mod.path          AS file,
       fan_in,
       call_count
ORDER BY fan_in DESC, call_count DESC
LIMIT $limit
```

**Params:** `min_indegree: int = 5`, `limit: int = 20`

### T10: shortest-path — "path from X to Y"

**Intent:** `path from {X} to {Y}`, `how does {X} reach {Y}`, `connection between {X} and {Y}`

```cypher
MATCH (src), (dst)
WHERE (src.name = $source_name OR src.qualified_name ENDS WITH ('.' + $source_name))
  AND (dst.name = $target_name OR dst.qualified_name ENDS WITH ('.' + $target_name))
MATCH p = shortestPath((src)-[:CALLS|IMPORTS|COMPUTES_FROM*..15]->(dst))
RETURN
  [n IN nodes(p) | coalesce(n.qualified_name, n.name, n.address)] AS path_nodes,
  [n IN nodes(p) | labels(n)[0]]                                   AS path_kinds,
  [r IN relationships(p) | type(r)]                                AS path_edges,
  length(p) AS path_length
LIMIT $limit
```

**Params:** `source_name: str`, `target_name: str`, `limit: int = 5`

---

## Cypher query generation guardrails (LLM fallback path)

When no template matches, the LLM generates Cypher under these rules (from code-graph-rag `CYPHER_QUERY_RULES`). These are injected into the `cypher_generator` system prompt:

1. **ALWAYS return specific properties with aliases** — never `RETURN n`; use `RETURN n.name AS name`.
2. **Use `STARTS WITH` for paths** — `WHERE n.path STARTS WITH 'src/services'`.
3. **Use `ENDS WITH` for qualified_name** — short-name questions match `qualified_name ENDS WITH '.VatManager'`.
4. **Use `toLower()` for case-insensitive search.**
5. **List properties** — check membership with `ANY` or `IN`: `WHERE 'flow' IN n.decorators`.
6. **NEVER use unbounded variable-length paths** — `[:CALLS*]` exhausts memory; always cap: `[:CALLS*1..6]`.
7. **Always `LIMIT`** listing queries (default 50).
8. **Aggregation** — "how many" returns only the count, not items.

---

## Three-layer query safety (for LLM-generated Cypher)

Directly portable from code-graph-rag `services/llm.py`. Applied to every LLM-generated query before execution:

1. **Dangerous-keyword detection** (comment-aware regex): blocks `DELETE`, `DETACH`, `DROP`, `CREATE INDEX`, `SET`, `MERGE`, `CREATE`, `REMOVE`, `LOAD CSV`, `FOREACH`. Tolerates `//` and `/* */` between multi-word keywords.
2. **Unbounded-path detection**: regex `\[[^\]]*?\*([^\]]*)\]` — rejects `[:TYPE*]` (no bound) and `[:TYPE*N..]` (no upper bound).
3. **Procedure allowlist**: `CALL` only permitted with read-only procedure prefixes (`algo.`, `pagerank.`, `path.`, `schema.`, `nxalg.`, etc.).

---

## Query result budget controls

Three independent limits on every query result (from code-graph-rag `tools/codebase_query.py`):

| Control | Purpose | Config |
|---|---|---|
| `QUERY_TIMEOUT_S` | Bounded execution time | kills `fetch_all` if query is slow |
| `QUERY_RESULT_ROW_CAP` | Hard row cutoff | truncates before token counting |
| `QUERY_RESULT_MAX_TOKENS` | Token-budget truncation | `truncate_results_by_tokens()` — iterates rows, counts tokens (tiktoken), stops at budget |

The token-budget truncation algorithm (verbatim pattern):

```python
def truncate_results_by_tokens(results, max_tokens, original_total=None):
    kept = []
    total_tokens = 0
    for row in results:
        row_tokens = count_tokens(json.dumps(row, default=str))
        if total_tokens + row_tokens > max_tokens and kept:
            return kept, total_tokens, True   # truncated=True
        kept.append(row)
        total_tokens += row_tokens
    return kept, total_tokens, False
```

---

## Admin / audit queries (from code-graph-rag)

Utility queries for graph health inspection and project management:

```cypher
-- List projects
MATCH (p:Project) RETURN p.name AS name ORDER BY p.name

-- Node count by label
MATCH (n) RETURN labels(n) AS labels, count(*) AS count ORDER BY count DESC

-- Relationship count by type
MATCH ()-[r]->() RETURN type(r) AS type, count(*) AS count ORDER BY count DESC

-- Orphan nodes (no edges, excluding Project)
MATCH (n) WHERE NOT (n)--() AND NOT n:Project
RETURN labels(n)[0] AS label, count(n) AS orphans

-- Relationship triples (schema audit)
MATCH (a)-[r]->(b)
RETURN DISTINCT labels(a)[0] AS src, type(r) AS rel, labels(b)[0] AS dst

-- Delete a project (cascade)
MATCH (p:Project {name: $project_name})
OPTIONAL MATCH (p)-[:CONTAINS_PACKAGE|CONTAINS_FILE|CONTAINS_MODULE*]->(container)
OPTIONAL MATCH (container)-[:DEFINES|DEFINES_METHOD*]->(defined)
DETACH DELETE p, container, defined

-- Find by qualified_name
MATCH (n) WHERE n.qualified_name = $qn
OPTIONAL MATCH (m:Module)-[*]-(n)
RETURN n.name AS name, n.start_line AS start, n.end_line AS end,
       m.path AS path, n.docstring AS docstring
LIMIT 1
```
